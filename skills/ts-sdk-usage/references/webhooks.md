# Webhooks

`suqo.webhooks` does two unrelated jobs: **verifying** an inbound delivery
(`verify()`, no network call) and, since 2.0.0, **managing** the
registrations that decide which endpoint receives which event (eight network
calls — see "Managing registrations" below). They meet at
`retrieveSecret()`, whose `signingSecret` is the `secret` `verify()` takes.

## Verifying a delivery

```ts
suqo.webhooks.verify(options: VerifyWebhookOptions): boolean

interface VerifyWebhookOptions {
  rawBody: string | Buffer;
  signature: string;      // "X-SUQO-Signature" header, e.g. "sha256=<hex>"
  timestamp: string;      // "X-SUQO-Timestamp" header, Unix seconds as a string
  secret: string;         // signingSecret from retrieveSecret(), "whsec_…"
  toleranceSec?: number;  // default 300 (5 minutes)
}
```

`verify()` itself makes no network call, and the API key plays no role in the
verification logic. **But it's still a method on an already-constructed
`SuqoClient`** — no `*Resource` class is exported for standalone construction
(see `api-surface.md`), so reaching `suqo.webhooks.verify(...)` means building
a `SuqoClient` first, which still requires a validly-shaped `apiKey` (throws
`SuqoConfigError` otherwise) even though that key is never used by
verification itself.

**Never throws** — the source guards `signature`/`timestamp`/`secret`/
`rawBody` all the same way and returns `false` for any of them being missing
or the wrong type, malformed signature, expired timestamp, or an actual
mismatch. Never treat a thrown error as the verification signal; there isn't
one — this includes an absent `secret`, not just a bad signature.

That said, every template here still checks `process.env.SUQO_WEBHOOK_SECRET`
explicitly and fails closed *before* calling `verify()` at all — not because
`verify()` would misbehave on a missing secret (it wouldn't), but because a
missing-secret `false` and a genuine bad-signature `false` are otherwise
indistinguishable, and a misconfigured deployment deserves a loud, distinct
signal (log + 500) rather than blending into ordinary bad-signature noise.

## The raw-body rule — the single most-broken-handler cause

Verification needs the **exact bytes** the request arrived with, not a
round-tripped re-serialization of the parsed body. A body that's been through
`JSON.parse` then `JSON.stringify` changes whitespace, key order, and number
formatting — enough to break the signature even when every field value
matches.

```ts
// Wrong — passes for a trivial fixture, fails on a real event with nested objects.
suqo.webhooks.verify({ rawBody: JSON.stringify(req.body), /* ... */ });
```

**Express**: if `express.json()` (or any JSON body-parser) already ran on
this route, the raw bytes are gone — the signature will never match. Mount
`express.raw({ type: "application/json" })` on this specific route only, not
globally, so every other route keeps its normal JSON parsing:

```ts
app.post(
  "/webhooks/suqo",
  express.raw({ type: "application/json" }),
  (req, res) => { /* req.body is a Buffer here */ },
);
```

**Next.js (App Router)**: read the raw text yourself in the route handler
before parsing anything —

```ts
export async function POST(req: Request) {
  const rawBody = await req.text();
  // ...
}
```

**Fastify**: there's no drop-in equivalent of `express.raw()` — Fastify's
built-in JSON parser already consumes the body before any handler runs, and
overriding it with `addContentTypeParser()` applies to the whole Fastify
*instance* it's called on. Register the webhook route inside its own plugin
scope so the override only applies there, not app-wide — Fastify's
encapsulation model keeps every other route's normal JSON parsing untouched:

```ts
const webhookRoutes: FastifyPluginAsync = async (instance) => {
  instance.addContentTypeParser(
    "application/json",
    { parseAs: "buffer" },              // scoped to this plugin instance only
    (_req, body, done) => done(null, body),
  );
  instance.post("/webhooks/suqo", async (request, reply) => { /* request.body is a Buffer here */ });
};

fastify.register(webhookRoutes); // NOT fastify.post(...) directly on the root instance
```

## Signed payload format

```
HMAC-SHA256(key = secret, message = "<timestamp>." + <raw body bytes>)
```

Hex-encoded, sent as `X-SUQO-Signature: sha256=<hex>` alongside
`X-SUQO-Timestamp: <unix seconds>`. The check is `|now - timestamp| >
toleranceSec` — symmetric, so it rejects a timestamp too far in the future
too, not just one that's stale — regardless of whether the signature itself
is valid. Replay protection, not just tamper detection.

## Event payloads stay snake_case — on purpose

Unlike every other model in this SDK, event payload types are **not**
camelCased, because `verify()` never parses the body at all — you call
`JSON.parse(rawBody)` yourself after verifying, and that produces the real
wire keys:

```ts
type WebhookEventType =
  | "checkout.succeeded" | "checkout.failed"
  | "subscription.status_changed"
  | "subscription.renewal_reminder"   // 2.4.0+
  | "api_key.created" | "api_key.deleted" | "api_key.expired" | "api_key.expiring_soon"
  | "kyc.status_changed"   // 2.3.0+
  | "subscription.plan_changed" | "subscription.scheduled_change_cancelled"   // 2.5.0+
  | "invoice.issued" | "invoice.paid" | "invoice.reminder";                     // 2.5.0+
```

`webhooks.create()`/`replace()`/`update()` accept any of these as `event`
(plus any other string, for an event the SDK doesn't know yet).

### Checkout events — reshaped in 2.0.0

**One delivery per checkout session**, keyed by `session_id` and carrying
`line_items` — **there is no top-level `subscription_id`** any more. Code
reading `event.subscription_id` off a checkout event doesn't compile against
2.0.0+. Payments taken through the legacy `subscriptions.create()` and
`subscriptions.renew()` report through this same payload.

```ts
interface CheckoutSucceededEvent {
  event: "checkout.succeeded"; status: "succeeded";
  session_id: string;   // "cks_…" — the publicId checkoutSessions.create()/subscriptions.renew() returned
  amount: string;       // the session total, a decimal string
  line_items: CheckoutEventLineItem[];
  delivery_id?: string; // 2.4.0+ — see "delivery_id" below
}
interface CheckoutFailedEvent {
  event: "checkout.failed"; status: "failed";   // final, after SUQO's own retries; no failure reason is sent
  session_id: string; amount: string; line_items: CheckoutEventLineItem[];
  delivery_id?: string; // 2.4.0+ — see "delivery_id" below
}

// Not exported by name — reach it as CheckoutSucceededEvent["line_items"][number].
interface CheckoutEventLineItem {
  name: string; amount: string; currency: string;
  pbp_id: string | null;                // null for a partner-priced item
  vat_type: "inclusive" | "exclusive" | string | null;
  vat_percentage: string | null;
  discount_amount: string | null;
  interval_type: "day" | "week" | "month" | "year" | "one_time" | string;
  interval_count: number;
  image_urls?: string[];                // catalogue items only
  plan_name?: string | null;            // partner-priced items only
  subscription_id?: string;             // the subscription THIS item pays for
}
```

**Grant access per line item, by its `subscription_id`**, and match the
delivery back to your order by `session_id`. Every item carries its own
`subscription_id` — catalogue or partner-priced, new purchase or renewal
(the 2.0.0 types documented it for renewals only; 2.1.0 corrected that). It
is optional only because deliveries for payments made before the API added
it lack it. On `checkout.failed` it is a placeholder subscription that never
activates — don't grant anything on it.

### The other events

```ts
interface SubscriptionStatusChangedEvent {
  event: "subscription.status_changed"; subscription_id: string;
  previous_status: SubscriptionStatus; current_status: SubscriptionStatus; changed_at: string;
  delivery_id?: string; // 2.4.0+ — see "delivery_id" below
}

// 2.4.0+ — SUQO is sending one of its renewal reminders for a subscription,
// so you can run your own reminder flow or log when each one went out. Sent
// once per reminder, whether or not SUQO's own SMS/email to the buyer
// succeeds. At-least-once: dedupe on (subscription_id, reminder_type).
// Unlike the other confirmed shapes above, this one has no captured delivery
// sample yet — typed from the SDK's own source, since Swagger lists the
// event name but documents no payload for it.
interface SubscriptionRenewalReminderEvent {
  event: "subscription.renewal_reminder";
  subscription_id: string;
  reminder_type: "before_early" | "before_two_days" | "expiry" | "after_three_days" | "after_seven_days" | string;
  scheduled_at: string;  // "YYYY-MM-DD", date-only — the calendar day the reminder was scheduled for
  delivery_id?: string;  // see "delivery_id" below — note this is optional, see the caveat there
}

// Every api_key.* event shares these fields plus its own event name and timestamp field.
// api_key_id is a string on the wire (e.g. "305") — never coerce it, same rule as every other id.
interface ApiKeyCreatedEvent {
  event: "api_key.created"; api_key_id: string; name: string; masked_key: string;
  expires_at: string | null;  // "YYYY-MM-DD", date-only; null for a key with no expiry (2.0.0+)
  created_at: string;         // ISO 8601
  delivery_id?: string;       // 2.4.0+ — see "delivery_id" below
}
interface ApiKeyDeletedEvent {
  event: "api_key.deleted"; api_key_id: string; name: string; masked_key: string;
  expires_at: string | null; created_at: string; deleted_at: string;  // ISO 8601
  delivery_id?: string; // 2.4.0+ — see "delivery_id" below
}
interface ApiKeyExpiredEvent {
  event: "api_key.expired"; api_key_id: string; name: string; masked_key: string;
  expires_at: string | null; created_at: string;
  delivery_id?: string; // 2.4.0+ — see "delivery_id" below
}
interface ApiKeyExpiringSoonEvent {
  event: "api_key.expiring_soon"; api_key_id: string; name: string; masked_key: string;
  expires_at: string | null; created_at: string;
  delivery_id?: string; // 2.4.0+ — see "delivery_id" below
}

// 2.3.0+ — the KYC of your own account, or of a sub-seller whose KYC you
// submitted (register()/resubmitKyc()), was submitted, approved or rejected;
// other parents of that business don't get it. account_id says which business
// (a SubSeller.id, or your own account's id). See sub-sellers.md#kyc.
interface KycStatusChangedEvent {
  event: "kyc.status_changed";
  account_id: string;
  previous_status: "KYC_INCOMPLETE" | "KYC_VERIFICATION_PENDING" | "KYC_VERIFIED" | "KYC_RE_VERIFICATION" | string;
  current_status: "KYC_INCOMPLETE" | "KYC_VERIFICATION_PENDING" | "KYC_VERIFIED" | "KYC_RE_VERIFICATION" | string;
  rejection_reason: string | null;   // plain text, set only while current_status is KYC_RE_VERIFICATION
  changed_at: string;   // ISO 8601
  delivery_id: string;  // required — see "delivery_id" below
}
```

### Plan-change and fee-invoice events (2.5.0+)

Typed from the API's documentation, source and sample deliveries; no live
delivery has been captured yet. All five carry a **required** `delivery_id`.

```ts
// A subscription switched plan — immediately, or at a booked next_billing_date
// change. Sent on every switch. At-least-once: key on (subscription_id,
// effective_date), or dedupe on delivery_id.
interface SubscriptionPlanChangedEvent {
  event: "subscription.plan_changed";
  subscription_id: string;
  previous_plan: PlanChangedEventPlan; new_plan: PlanChangedEventPlan;
  source: "prorate_immediately" | "next_billing_date" | string;   // the proration_mode the change was requested with
  effective_date: string;    // ISO 8601 — when it actually switched; a paid upgrade's payment time
  credit_added: string;      // decimal string, two places
  credit_balance: string;    // the buyer's total renewal credit after the switch, decimal string
  new_expiry_date: string | null;   // "YYYY-MM-DD"
  delivery_id: string;
}
// Not exported by name — reach it as SubscriptionPlanChangedEvent["new_plan"].
interface PlanChangedEventPlan {
  pbp_id: string | null;     // null for an inline price
  name: string | null;
  price: number | null;      // whole NPR, offer applied, VAT included; null if SUQO couldn't price it
  interval_type: "day" | "week" | "month" | "year" | "one_time" | string;
  interval_count: number;
}

// A change booked with next_billing_date was dropped before it applied.
interface SubscriptionScheduledChangeCancelledEvent {
  event: "subscription.scheduled_change_cancelled";
  subscription_id: string;
  reason: "seller_cancelled"             // you called subscriptions.cancelScheduledChange()
        | "invalid_target"               // the target plan was no longer available
        | "subscription_ended"           // cancelled, or set to cancel, first
        | "replaced_by_immediate_change" | string;
  pbp_id: string | null;                 // the price it would have moved onto; null for an inline price
  custom: { name: string; amount: string; interval_type: string; interval_count: number } | null;   // null when pbp_id is set
  effective_date: string;                // ISO 8601 — when it would have applied
  delivery_id: string;
}

// A monthly BYOP fee invoice was issued / paid. Sent to the account that owes
// it, and for an invoice on a sub-seller link also to that link's parent.
interface InvoiceIssuedEvent {   // InvoicePaidEvent is identical with event: "invoice.paid"
  event: "invoice.issued";
  invoice_id: string;   // "SQ-FI-…" — FeeInvoice.number from feeInvoices.list()
  issuer: string;       // "suqo", or the parent's usr_… id for a parent's MDR
  account_id: string;   // the account that owes it (usr_…)
  period: string;       // "YYYY-MM" — no day, unlike FeeInvoice.period ("YYYY-MM-DD")
  mode: "test" | "live" | string;
  amount: string; paid_amount: string;   // decimal strings
  status: "open" | "paid" | string;
  paid_at: string | null;   // ISO 8601 in UTC (FeeInvoice.paidAt is +05:45); null while open
  delivery_id: string;
}

// BYOP fees are due — sent with SUQO's reminder email (two days before the
// month ends, on the day, and three and seven days after), to the account
// that owes them only. Live-mode invoices only: never fires on the sandbox.
interface InvoiceReminderEvent {
  event: "invoice.reminder";
  account_id: string;
  period: string;                 // "YYYY-MM"
  days_from_month_end: number;    // negative before the month ends, positive after
  overdue: boolean;               // true once days_from_month_end is past 0
  amount_due: string;             // everything owed now, decimal string
  invoice_ids: string[];          // the open invoices' numbers ("SQ-FI-…")
  delivery_id: string;
}
```

See `subscriptions.md#booking-a-change-for-the-next-billing-date-250` and
`sub-sellers.md#your-mdr-and-fee-invoices-250`.

### `delivery_id` (2.4.0+)

**Every** event in the union above now carries `delivery_id` — the id this
delivery was sent with, also in the `X-SUQO-Delivery-Id` header, the same on
every retry of one event, so dedupe on it. It isn't in Swagger's payload at
all. As shipped in 2.5.0's `.d.ts`:

- **Required** (`delivery_id: string`): `kyc.status_changed`, and the five
  2.5.0 events — `subscription.plan_changed`,
  `subscription.scheduled_change_cancelled`, `invoice.issued`,
  `invoice.paid`, `invoice.reminder`.
- **Optional** (`delivery_id?: string`): `checkout.*`,
  `subscription.status_changed`, `subscription.renewal_reminder`, and every
  `api_key.*` — deliveries sent before the API added the field (2026-12-07)
  lack it.

**A discrepancy worth knowing about, not just the field itself**: the SDK's
own `docs/user/webhooks.md` prose (still, at 2.5.0) says `delivery_id` is
"required on `kyc.status_changed` and `subscription.renewal_reminder`,
optional on the rest" — wrong both ways: the shipped `.d.ts` types
`SubscriptionRenewalReminderEvent.delivery_id` as **optional**, and the five
2.5.0 events as **required**. Trust the `.d.ts` — it's what `tsc` actually
enforces — and still code defensively (treat it as possibly absent) on
`subscription.renewal_reminder`, since deliveries sent before 2026-12-07
won't have it either way.

`amount` stays a string, same decimal rule as everywhere else. `event` is
the discriminant — narrow on it, not on which fields happen to be present.
There is no field literally named `id` on any of these — the identifier is
`session_id` (checkout events), `subscription_id`
(`subscription.status_changed`, `subscription.renewal_reminder` 2.4.0+,
`subscription.plan_changed`/`.scheduled_change_cancelled` 2.5.0+),
`api_key_id` (`api_key.*`), `account_id` (`kyc.status_changed`, 2.3.0+;
`invoice.reminder`, 2.5.0+) or `invoice_id` (`invoice.issued`/`.paid`,
2.5.0+).
The union is not exhaustive of everything SUQO might ever send: always keep a
`default` branch.

**Test deliveries — from the dashboard or `webhooks.testDelivery()` — nest
fields under a `data` key**, unlike the real shapes above. Use them to confirm
your route is wired up (verification passes, your handler gets called) — not
to validate payload parsing.

## Handler checklist

1. Read the raw body **first** — before any parsing or other middleware
   touches it.
2. Verify. On `false`, return `400` and stop — don't parse, don't log the
   body as trusted, don't process.
3. Parse (`JSON.parse(rawBody)`) only after verifying — in its own
   try/catch. **A verified signature proves the bytes came from SUQO, not
   that they're valid JSON.** If parsing happens after a 2xx has already
   been sent (plain Node, Express, Fastify all send the 2xx before
   parsing — see their templates), a parse failure can only be logged, not
   turned into an error response; on plain `http.ServerResponse` in
   particular, letting it propagate uncaught into a handler that then
   tries to send a second response throws `ERR_HTTP_HEADERS_SENT`, which
   crashes the process on Node's default unhandled-rejection behavior —
   confirmed, not hypothetical. Express/Fastify happen to swallow this
   silently instead of crashing, but silently is still worse than logging
   it. `templates/webhook-nextjs-route.ts` parses *before* responding, so
   it can return a real `400` instead.
4. Return `2xx` fast, then process out of band. A slow handler gets retried
   and duplicated. **On a serverless/edge runtime** (Vercel, Lambda, ...)
   fire-and-forget is unsafe — the function can be frozen the instant the
   response is sent, silently dropping work that wasn't awaited or handed to
   the platform's own keep-alive (`after()`, `waitUntil`). A long-running
   Node/Express process doesn't have this problem. See
   `templates/webhook-nextjs-route.ts` vs `templates/webhook-express.ts`.
5. Be idempotent — key `checkout.*` on `session_id` + `event` (a
   `checkout.failed` and a later `checkout.succeeded` can share one
   `session_id`; keying on the id alone would drop the success),
   `subscription.status_changed` on `subscription_id` + `changed_at`,
   `subscription.renewal_reminder` (2.4.0+) on `subscription_id` +
   `reminder_type`, `api_key.*` on `api_key_id` + `event`,
   `kyc.status_changed` (2.3.0+) on `account_id` + `changed_at`,
   `subscription.plan_changed` (2.5.0+) on `subscription_id` +
   `effective_date`, and the other 2.5.0 events on their required
   `delivery_id`; treat a repeat as a no-op. Redelivery is normal; the SDK
   keeps no replay store of its own.
6. Never echo the body back, and never treat a field inside it as an
   authorization decision on its own — verification confirms it came from
   SUQO, not that its contents are safe to act on blindly.

See `templates/webhook-express.ts` and `templates/webhook-nextjs-route.ts`
for full runnable handlers, and `templates/webhook-plain-node.ts` for the
no-framework version.

## Managing registrations (2.0.0+)

```ts
suqo.webhooks.list(): Promise<Webhook[]>                                           // not paginated
suqo.webhooks.create(params: CreateWebhookParams): Promise<Webhook>
suqo.webhooks.retrieve(id: string): Promise<Webhook>                               // "whk_…"
suqo.webhooks.replace(id: string, params: ReplaceWebhookParams): Promise<Webhook>  // PUT — full overwrite
suqo.webhooks.update(id: string, params: UpdateWebhookParams): Promise<Webhook>    // PATCH — partial
suqo.webhooks.delete(id: string): Promise<void>
suqo.webhooks.retrieveSecret(): Promise<WebhookSecret>
suqo.webhooks.testDelivery(id: string): Promise<WebhookTestDelivery>   // 2.3.0+ — was Promise<void>

interface Webhook              { id: string; event: WebhookEventType | string; endpointUrl: string; isActive: boolean; createdAt: string; }
interface CreateWebhookParams  { event: WebhookEventType | string; endpointUrl: string; isActive?: boolean; }
interface ReplaceWebhookParams { event: WebhookEventType | string; endpointUrl: string; isActive?: boolean; }
interface UpdateWebhookParams  { event?: WebhookEventType | string; endpointUrl?: string; isActive?: boolean; }
interface WebhookSecret        { signingSecret: string; }   // "whsec_…"
interface WebhookTestDelivery  { deliveryId: string | null; }   // the X-SUQO-Delivery-Id/delivery_id the test arrives with; null only if the API didn't send one
```

- **One webhook per event per account.** A second registration for the same
  event throws `ValidationError`. `endpointUrl` must be `https` and resolve
  only to public addresses, or that's a `ValidationError` too.
- `replace()` overwrites everything — `event` and `endpointUrl` are both
  required and anything left off isn't kept. To change one field (e.g. pause
  deliveries with `{ isActive: false }`), use `update()`.
- `delete()` removes the registration; past delivery records are kept.
- `retrieveSecret()` returns the account's signing secret, created on the
  first call. It **can't be rotated through the API**. Treat it as a
  password: never log it. Store it as `SUQO_WEBHOOK_SECRET` and pass it to
  `verify()`.
- `testDelivery()` only **queues** a signed test delivery and resolves once
  it's queued — it says nothing about whether your endpoint accepted it.
  Since 2.3.0 it resolves `{ deliveryId }`, the id the test arrives with
  (the `X-SUQO-Delivery-Id` header / `delivery_id` body field), so you can
  match the call to the request your endpoint receives; `deliveryId` is
  `null` only if the API didn't send one (it has since 2026-12-07). Before
  2.3.0 it resolved `void`.
- `Webhook.event` is typed as the known event names **or** any string, so an
  event the API adds later still decodes and can be written back as-is.
- Reads (`list`, `retrieve`, `retrieveSecret`) retry; the five writes don't.
  The id-taking methods reject `"secret"` as an id with `SuqoConfigError`,
  since it would hit the secret route.
