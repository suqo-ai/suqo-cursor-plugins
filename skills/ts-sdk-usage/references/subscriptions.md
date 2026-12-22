# Subscriptions

```ts
suqo.subscriptions.list(params?: PageParams): Promise<SubscriptionPage<Subscription>>   // GET  /api/v1/subscriptions/
suqo.subscriptions.autoPaging(params?: PageParams): AsyncIterableIterator<Subscription>
suqo.subscriptions.retrieve(id: string): Promise<Subscription>                           // GET  /api/v1/subscriptions/{id}/          — 2.0.0+
suqo.subscriptions.create(params: CreateSubscriptionParams): Promise<CreateSubscriptionResponse>  // POST /api/v1/subscriptions/  — LEGACY
suqo.subscriptions.cancel(id: string): Promise<MessageResponse>                          // POST /api/v1/subscriptions/{id}/cancel/
suqo.subscriptions.updateBillingCycle(params: UpdateBillingCycleParams): Promise<MessageResponse>  // POST /api/v1/subscriptions/update-billing-cycle/
suqo.subscriptions.resume(id: string): Promise<MessageResponse>                          // POST /api/v1/subscriptions/{id}/resume/
suqo.subscriptions.renew(subscriptionId: string): Promise<SubscriptionRenewal>           // POST /api/v1/subscription/renew/ (singular) — 2.0.0+; was Promise<CheckoutSessionResponse> before 2.5.0
suqo.subscriptions.changePreview(id: string, params: PlanChangeParams): Promise<PlanChangeQuote>  // POST /api/v1/subscriptions/{id}/change-preview/ — 2.4.0+
suqo.subscriptions.change(id: string, params: PlanChangeParams): Promise<PlanChangeQuote>         // POST /api/v1/subscriptions/{id}/change/ — 2.4.0+
suqo.subscriptions.cancelScheduledChange(id: string): Promise<void>                      // DELETE /api/v1/subscriptions/{id}/scheduled-change/ — 2.5.0+
```

`retrieve(id)` exists since 2.0.0. It's built from Swagger's schema; the SDK
notes it isn't yet checked against a captured response.

## Create — legacy since 2.0.0

**Prefer `checkoutSessions.create()`** (see `checkout-sessions.md`): one
checkout for up to ten items, and no full customer object needed.
`subscriptions.create()` still works and isn't deprecated — existing
integrations keep working — but new code should use checkout sessions.

```ts
interface CreateSubscriptionParams { pbpId: string; returnUrl: string; customer: CustomerInput; }
interface CreateSubscriptionResponse {
  subscriptionId: string; pbpId: string;
  status: "pending_checkout"; checkoutUrl: string;
  nextBillingCycle: string | null; createdAt: string;
}
```

`create()` returns a `checkoutUrl` to redirect the buyer to.
**`checkoutUrl` is not proof of payment.** The subscription starts
`pending_checkout`; the real outcome arrives later via the
`checkout.succeeded`/`checkout.failed` webhooks (see `webhooks.md`) — the same
session-keyed payload checkout sessions use.

**One live recurring subscription per product.** `customer.email` identifies
the buyer. A buyer may hold only one live recurring subscription per product:
a second one on **any** billing period of the same product throws
`ValidationError` (a bare-list 400, surfaced as `err.message`). To restart an
inactive subscription, use `renew()` — not a new `create()`.

### `customer` — the field that's renamed on the wire, with an extra asymmetry

```ts
interface CustomerInput {
  phone: string; fullName: string; email: string; address: string;
  billing?: { businessName: string; email: string; address: string; panVat?: string };
  shipping?: { phone: string; fullName: string; email: string; address?: string };
}
```

The SDK calls this field `customer`; the wire calls it `client` (renamed
because `client` would collide with the SDK's own client object). Only the
**root key** is renamed — nested field names are not, with one further
wrinkle that's easy to get backwards:

- **On write**, `billing.*` fields get a `billing_` prefix
  (`businessName` → `billing_business_name`, `email` → `billing_email`,
  `address` → `billing_address`, `panVat` → `billing_pan_vat`) but
  `shipping.*` fields do **not** (`fullName` → `full_name`, not
  `shipping_full_name`).
- **On read** (the `customer` object embedded on a `Subscription`), neither
  nested object is prefixed — `business_name`, not `billing_business_name`.

This is a real backend quirk, not a bug to "fix" in generated code — write
code that matches it exactly rather than assuming symmetry. If `billing` is
omitted entirely on create, billing info is filled in server-side from the
buyer's own profile.

## Renew (2.0.0+)

```ts
const renewal = await suqo.subscriptions.renew("sub_…");   // SubscriptionRenewal (2.5.0+)
if ("checkoutUrl" in renewal) {
  renewal.checkoutUrl;   // send the buyer here
  renewal.publicId;      // "cks_…" — the session_id on the checkout.* webhook
} else {
  // 2.5.0+: renewal credit pays the whole renewal — no session, nothing to pay
  renewal.coveredByCredit.autoRenewsOn;   // "YYYY-MM-DD" — renews by itself that day
  renewal.coveredByCredit.creditLeft;     // decimal string
}
```

Opens a checkout session for the subscription's next payment, reusing its
customer and billing period (or partner-priced item) rather than resubmitting
them — **how an inactive subscription is restarted.** The id travels in the
request body (`subscription_id`) on the singular `/subscription/renew/` path.
A cancelled or archived subscription, or a paid one-time purchase, can't be
renewed: `ValidationError`.

**Since 2.5.0 `renew()` resolves `SubscriptionRenewal = CheckoutSessionResponse
| RenewalCoveredByCredit`.** When the subscription's renewal credit
(`creditBalance`, below) pays the whole renewal, no checkout session is opened
and the API answers 200 with `RenewalCoveredByCredit` — there's nothing to
pay, and the subscription renews by itself on `coveredByCredit.autoRenewsOn`.
Narrow with `"checkoutUrl" in renewal` (or `"coveredByCredit" in renewal`)
before sending the buyer anywhere; code typed against the old
`CheckoutSessionResponse` return no longer compiles.

```ts
interface RenewalCoveredByCredit {
  detail: string;               // a sentence saying the renewal is covered by credit
  code: "covered_by_credit";
  coveredByCredit: {            // CoveredByCredit — dates "YYYY-MM-DD", amounts decimal strings
    today: string; autoRenewsOn: string; coveredUntil: string | null;
    planName: string; intervalLabel: string;   // e.g. "Monthly"
    currency: string; renewalPrice: string;
    youPay: string;             // always "0.00" here
    creditLeft: string;         // credit left after the renewal
  };
}
```

A renewal session opened while the buyer has *some* credit (not enough to
cover it) carries `creditBalance`/`creditApplied`/`payableAmount` on its line
item — see `checkout-sessions.md`.

## Cancel

`cancel(id)` **schedules** cancellation for the end of the current billing
period — it is not immediate. Status moves to `pending_cancellation`, not
straight to `cancelled`; the subscription stays active until the period ends.
Calling it on a subscription already cancelled or pending cancellation
returns it unchanged, so retrying by hand is safe.

## Update billing cycle

```ts
interface UpdateBillingCycleParams { subscriptionId: string; nextBillingCycle: string; }  // "YYYY-MM-DD"
```

This is a **collection-level** call: `subscriptionId` travels in the request
body, not the URL path — unlike `cancel`/`resume`, which are path-templated.
Easy to get backwards if you're pattern-matching off `cancel`/`resume`.
`nextBillingCycle` must be today or later. **Since 2.5.0, refused with a 422
(`ServerError`, `status` 422) while a plan change is booked
(`scheduledChange`)** — cancel it first with `cancelScheduledChange()`.

## Resume

`resume(id)` undoes a scheduled cancellation: `pending_cancellation` →
`active`. An already-active subscription is returned unchanged. A
**`cancelled`** subscription can be neither resumed nor renewed (`renew()`
refuses it: "This subscription was cancelled and cannot be renewed.") —
sell it again with a new checkout session. The SDK's own `resume()` JSDoc
says "use `renew()`" here; that contradicts the API and the SDK's own
`renew()` doc, so don't follow it. `renew()` is for **inactive**
subscriptions (lapsed without payment), not cancelled ones.

## Changing the plan (2.4.0+)

Moves a paid, active subscription onto another price. Preview first —
`changePreview()` changes nothing:

```ts
const quote = await suqo.subscriptions.changePreview(subscriptionId, { pbpId: "pbp_…" });
quote.type;       // "upgrade" | "downgrade" | "lateral"
quote.amountDue;  // whole NPR (not a decimal string — see below), VAT inside; non-zero only on an upgrade, then at least 50
quote.daysAdded;  // a downgrade's extra days (can be negative — see below)

const result = await suqo.subscriptions.change(subscriptionId, { pbpId: "pbp_…" });
if (result.checkoutUrl) {
  // An upgrade: send the buyer here. The plan switches once they pay; the link expires in 30 minutes.
}
```

```ts
type PlanChangeParams = ({
  pbpId: string;                 // one of your own active prices — products.list()'s plan[].billingPeriods[].pbpId
} | {
  name: string;
  amount: string;                 // decimal string, at least 50 — never a number
  intervalType: "day" | "week" | "month" | "year";  // "one_time" isn't in the type — the API refuses it
  intervalCount: number;          // 1–1095 day, 1–156 week, 1–36 month, 1–3 year
}) & {
  prorationMode?: "prorate_immediately" | "next_billing_date";   // 2.5.0+ — omitted: "prorate_immediately"
};
```

The target is either one of your prices (`{ pbpId }`) or a price you set here
(`{ name, amount, intervalType, intervalCount }`), **never both** — same
either/both rule as a checkout item (the other shape's fields are typed
`never`, so mixing is a compile error). Moving onto an inline price detaches
the subscription from its product, and VAT is added to `amount` from your
account's VAT settings.

Both calls return a `PlanChangeQuote`:

```ts
interface PlanChangeQuote {
  currentPlan: PlanSwitchPlan | null;   // 2.5.0+ — null only from an API that predates the field
  newPlan: PlanSwitchPlan | null;       // 2.5.0+ — same
  type: "upgrade" | "downgrade" | "lateral" | string;   // "lateral" — same cost per day, nothing owed, expiry unchanged
  basis: "last_payment" | "current_price" | string | null;   // "current_price" when no payment record was found; null for next_billing_date
  currentDailyRate: string | null; newDailyRate: string | null;   // decimal strings, four places; null for next_billing_date
  remainingDays: number | null;         // null for next_billing_date
  amountDue: number;        // whole NPR, VAT inside — not a decimal string; non-zero only on an upgrade, then at least 50
  daysAdded: number;        // new expiry minus current expiry; can be negative
  creditAdded: string | null;           // 2.5.0+ — renewal credit this change adds, two places ("0.00" when none); null for next_billing_date
  newExpiryDate: string;    // "YYYY-MM-DD"
  effectiveDate: string | null;         // 2.5.0+ — when the new plan starts (see below); kept as sent
  prorationMode: "prorate_immediately" | "next_billing_date" | string;   // 2.5.0+ — the mode it was quoted/made with
  renewalAmount: number | null;         // 2.5.0+ — next_billing_date only: one period of the new plan, whole NPR, indicative
  checkoutSessionId: string | null;
  checkoutUrl: string | null;   // set only by change() on an upgrade; null on every preview and whenever no payment is due
  // 2.5.0+, from CheckoutSessionReasonFields — the checkout session change() opened; all null when it opened none
  reason: "new" | "renewal" | "plan_change" | "billing_fee" | string | null;
  proration: CheckoutSessionProration | null;
  planSwitch: PlanSwitch | null;
}
interface PlanSwitchPlan {   // one side of the switch
  pbpId: string | null;      // null for an inline price
  name: string | null;
  price: number | null;      // one period at today's checkout price, whole NPR, offer applied, VAT included; null if SUQO can't price it
  intervalType: "day" | "week" | "month" | "year" | "one_time" | string;
  intervalCount: number;
}
```

`CheckoutSessionProration` and `PlanSwitch` are in `checkout-sessions.md`.

- A downgrade, or a switch that costs nothing (`lateral`, or an upgrade
  under half a rupee), **applies at once** — `checkoutUrl` is `null`. When the
  unused value is at least the new price, the buyer gets one new period
  (`daysAdded` can then be negative) and the rest goes to the subscription's
  `creditBalance`.
- An upgrade is charged at least NPR 50; the surplus over the real
  difference is kept as renewal credit once the payment settles.
- `effectiveDate` (`prorate_immediately`): midnight today (Asia/Kathmandu)
  when nothing is owed, `null` while a payment is due — the plan switches
  when it's paid.
- If the subscription is cancelled, expires or changes plan again before an
  upgrade is paid, the link stops accepting payment; a payment already taken
  leaves the plan as it is.
- A plan that can't change (same price, expired or expiring within 30
  minutes, unpaid, cancelled or set to cancel, target unavailable, a
  plan-change payment already pending, or — 2.5.0+ — a change already
  booked) answers **422**, surfaced as a `ServerError` whose `status` is
  `422` — the reason is in `message`.
- **An invalid field also answers 422 (documented from 2.5.0)** — `amount`
  under 50, an out-of-range interval: a `ServerError` with `status` `422`,
  keyed on the field in `err.rawBody` (e.g. `{ amount: ["…"] }`). It was a
  400 `ValidationError` before the API's December 2026 release; the SDK's
  error mapping didn't change, the API's status code did.
- A `pbpId` that isn't one of your active prices throws `NotFoundError`.
- Neither call is auto-retried, even though `changePreview()` changes
  nothing — same blanket write rule as everywhere else in this SDK.

### Booking a change for the next billing date (2.5.0+)

Pass `prorationMode: "next_billing_date"` to switch at the current expiry
instead. Nothing is charged now: the current plan runs out, then the plan
switches and that renewal is charged at the new price.

```ts
const quote = await suqo.subscriptions.change(subscriptionId, {
  pbpId: "pbp_…",
  prorationMode: "next_billing_date",
});
quote.effectiveDate;   // the current expiry
quote.renewalAmount;   // one period of the new plan, whole NPR — indicative; charged at the live price

const sub = await suqo.subscriptions.retrieve(subscriptionId);
sub.scheduledChange;   // { pbpId, custom, effectiveDate, locked, createdAt }

await suqo.subscriptions.cancelScheduledChange(subscriptionId);   // stays on the current plan
```

- Nothing is worked out now, so `basis`, the daily rates, `remainingDays`
  and `creditAdded` are `null`; `renewalAmount` is set instead.
- Only one change can be booked at a time: "a change already scheduled" is
  among `changePreview()`/`change()`'s 422 refusals. While one is booked,
  `updateBillingCycle()` is refused with a 422 too.
- `cancelScheduledChange(id)` withdraws it and expires any open renewal
  checkout; the subscription renews at its current price. No booked change
  (or not your subscription) throws `NotFoundError`. Once a renewal was paid
  at the new price (`scheduledChange.locked`), it answers 422
  (`ServerError`). It's a write (`DELETE`) and never auto-retried.
- You get `subscription.plan_changed` when the plan actually switches (on
  every switch, immediate or booked) and
  `subscription.scheduled_change_cancelled` when a booking is dropped — see
  `webhooks.md`.

## One-time purchases

A billing period whose `intervalType` is `"one_time"` creates a subscription
that appears in `list()` but **can't be cancelled, resumed, rescheduled or
renewed** — each throws `ValidationError` (e.g. "This is a one-time purchase,
so there is nothing to cancel."). One-time subscriptions are also left out of
`list()`'s status counts. Nothing on `Subscription` itself says whether it
recurs: match `subscription.product?.pbpId` against `products.list()` and read
that billing period's `intervalType`.

## Status

```ts
SubscriptionStatus.PendingCheckout     // "pending_checkout"
SubscriptionStatus.Active              // "active"
SubscriptionStatus.Due                 // "due"
SubscriptionStatus.Cancelled           // "cancelled"
SubscriptionStatus.PendingCancellation // "pending_cancellation"
SubscriptionStatus.Inactive            // "inactive"
```

`subscription.isActive` is `true` iff `status === "active"` — a convenience
flag, not independent state. The type stays open (`| (string & {})`, see
`api-surface.md`) so an unrecognized future status still type-checks; narrow
with `===` against a known constant and keep a fallback branch.

## Retries

None of `create`/`cancel`/`updateBillingCycle`/`resume`/`renew`/
`changePreview`/`change`/`cancelScheduledChange` (2.5.0+) retry
automatically — no idempotency-key support exists yet (see `errors.md`). A
`NetworkError` from any of these means the write may or may not have landed;
reconcile by re-reading rather than blindly resending.

`list`/`autoPaging`/`retrieve` do retry (`NetworkError`/429/5xx, with
backoff).

## Shape

```ts
interface SubscriptionProduct {        // every field string | null since 2.0.0
  productId: string | null; name: string | null; planName: string | null;
  pbpId: string | null; label: string | null; price: string | null; currency: string | null;
}
interface Subscription {
  subscriptionId: string; status: SubscriptionStatus; isActive: boolean;
  customer: SubscriptionCustomer;      // read shape — see models.md
  product: SubscriptionProduct | null;
  currentPeriodStart: string | null; currentPeriodEnd: string | null;
  nextBillingCycle: string | null;
  scheduledChange: ScheduledPlanChange | null;   // 2.5.0+ — a change booked with prorationMode "next_billing_date"
  creditBalance: string;                          // 2.5.0+ — renewal credit, decimal string, "0.00" when none
  createdAt: string;
}
interface ScheduledPlanChange {   // 2.5.0+
  pbpId: string | null;                     // the price it moves onto; null for an inline price
  custom: ScheduledPlanChangeCustom | null; // the inline price; null when pbpId is set
  effectiveDate: string;                    // the current expiry — when it switches; kept as sent
  locked: boolean;                          // true once a renewal was paid at the new price — can't be cancelled any more
  createdAt: string;
}
interface ScheduledPlanChangeCustom { name: string; amount: string; intervalType: string; intervalCount: number; }   // amount: decimal string
```

**`creditBalance` (2.5.0+)** is renewal credit: a downgrade whose unused
value is more than the new price keeps the rest here, and renewals spend it
automatically (a fully covered `renew()` resolves `RenewalCoveredByCredit`,
above). It survives cancel and resume, is lost when the subscription expires
or is finally cancelled, and is never refunded.

**Null-check `product` and every field on it** — the API may omit or null
any of them, and since 2.0.0 the types say so. `currentPeriodEnd` and
`nextBillingCycle` are documented as always equal — don't treat a difference
between them as meaningful. `product.price` stays a string, same decimal rule
as `products.md`.

`SubscriptionPage<T>` extends the common `Page<T>` with
`totalSubscriptions`/`activeSubscriptions`/`dueSubscriptions`/
`inactiveSubscriptions` counts — see `models.md`.

See `templates/create-subscription.ts` for a full (legacy) `create()` call
with the error ladder, and `templates/manage-subscription.ts` for
`cancel`/`updateBillingCycle`/`resume`/`renew`.
