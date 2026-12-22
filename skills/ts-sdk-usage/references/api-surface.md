# SUQO TypeScript SDK — exact API surface

Every exported signature, verbatim, as published in `@suqo/sdk@2.5.0`'s
`dist/index.d.ts` — the SDK's own entry point calls itself "the single,
complete public export surface... Nothing outside this file's exports is part
of the public contract." If something is not here, it does not exist — say so
rather than inventing it.

Package `@suqo/sdk`, ESM + CJS, `strict` TypeScript, Node ≥18. Published on
npm — see `client-setup.md` for install.

## `SuqoClient`

```ts
interface SuqoClientOptions {
  apiKey: string;
  baseUrl?: string;
  timeout?: number;     // ms, default 30_000
  maxRetries?: number;  // default 2 (3 attempts total, reads only)
  dispatcher?: unknown; // undici Dispatcher — forwarded into every fetch() call verbatim
}

class SuqoClient {
  readonly products: ProductsResource;
  readonly subscriptions: SubscriptionsResource;
  readonly customers: CustomersResource;
  readonly checkoutSessions: CheckoutSessionsResource;   // 2.0.0+
  readonly webhooks: WebhooksResource;
  readonly payouts: PayoutsResource;                     // 2.2.0+
  readonly bankAccounts: BankAccountsResource;           // 2.2.0+
  readonly byop: ByopResource;                           // 2.2.0+
  readonly subSellers: SubSellersResource;               // 2.3.0+
  readonly notificationSettings: NotificationSettingsResource;  // 2.3.0+
  readonly feeInvoices: FeeInvoicesResource;             // 2.5.0+

  constructor(options: SuqoClientOptions)   // throws SuqoConfigError

  withAccount(subSellerId: string): SuqoClient;  // 2.3.0+ — throws SuqoConfigError for an empty id or one with whitespace
  get account(): string | null;             // 2.3.0+ — the sub-seller id this client acts as, or null
  get environment(): SuqoEnvironment;       // "sandbox" | "live"
  get baseUrl(): string;
  get timeout(): number;
  get maxRetries(): number;

  toJSON(): Record<string, unknown>;        // redacts apiKey as "[redacted]"
}
```

The eleven resource properties are the only way to reach a resource — no
`*Resource` class is exported, so none can be imported or constructed
directly. All eleven share the one client's HTTP layer (same key, base URL,
timeout and retry settings); `withAccount()` returns a new client sharing
the same key/settings but sending its sub-seller id as the `Suqo-Account`
header on every call — the original client is unchanged.

**Every read** (`list`, `autoPaging`, `retrieve`, `retrieveSecret`,
`listPaymentMethods`, `retrieveMdr`) retries on `NetworkError`/429/5xx up to
`maxRetries` — only `GET`s retry.
**Every write** (`create`, `update`, `replace`, `delete`, `cancel`,
`updateBillingCycle`, `resume`, `renew`, `changePreview`, `change`,
`cancelScheduledChange`, `testDelivery`, `sendOtp`, `replaceCredentials`,
`updateProcessingFee`, `register`, `requestConsent`, `verifyConsent`,
`resubmitKyc`, `updateMdr`) is **never** retried, whatever `maxRetries`
says — no idempotency keys exist yet.

Every method that takes an id **in the path** rejects an empty, `"."` or
`".."` id with `SuqoConfigError` before any request (2.0.0+) —
`subscriptions.renew()` and `updateBillingCycle()` send theirs in the body
and don't check it; the webhook methods also reject `"secret"`. (The
bank-account methods rejected anything but a positive integer through 2.4.x;
since 2.5.0 they take the `bnkac_…` string and get only the common check.)

## `suqo.products`

```ts
list(params?: PageParams): Promise<Page<Product>>       // GET /api/v1/products/
autoPaging(params?: PageParams): AsyncIterableIterator<Product>
```

Read-only. No create/update/delete. Works before KYC clears — as do
`webhooks.*` and `bankAccounts.*`; every other resource throws
`KycRequiredError` until it does (never on the sandbox). The SDK's JSDoc
calls products "the only resource that works pre-KYC"; Swagger shows the
other two have no KYC gate either.

## `suqo.subscriptions`

```ts
list(params?: PageParams): Promise<SubscriptionPage<Subscription>>            // GET  /api/v1/subscriptions/
autoPaging(params?: PageParams): AsyncIterableIterator<Subscription>
retrieve(id: string): Promise<Subscription>                                    // GET  /api/v1/subscriptions/{id}/           — 2.0.0+
create(params: CreateSubscriptionParams): Promise<CreateSubscriptionResponse>  // POST /api/v1/subscriptions/                — LEGACY
cancel(id: string): Promise<MessageResponse>                                   // POST /api/v1/subscriptions/{id}/cancel/
updateBillingCycle(params: UpdateBillingCycleParams): Promise<MessageResponse> // POST /api/v1/subscriptions/update-billing-cycle/
resume(id: string): Promise<MessageResponse>                                   // POST /api/v1/subscriptions/{id}/resume/
renew(subscriptionId: string): Promise<SubscriptionRenewal>                    // POST /api/v1/subscription/renew/  (singular) — 2.0.0+; Promise<CheckoutSessionResponse> before 2.5.0
changePreview(id: string, params: PlanChangeParams): Promise<PlanChangeQuote>  // POST /api/v1/subscriptions/{id}/change-preview/ — 2.4.0+
change(id: string, params: PlanChangeParams): Promise<PlanChangeQuote>         // POST /api/v1/subscriptions/{id}/change/         — 2.4.0+
cancelScheduledChange(id: string): Promise<void>                               // DELETE /api/v1/subscriptions/{id}/scheduled-change/ — 2.5.0+

type SubscriptionRenewal = CheckoutSessionResponse | RenewalCoveredByCredit;   // 2.5.0+
```

- `create()` is **legacy** since 2.0.0 — prefer `checkoutSessions.create()`.
  Still supported, not deprecated. A buyer may hold one live recurring
  subscription per product; a second on any billing period of the same
  product throws `ValidationError`.
- `retrieve()` is built from Swagger's schema; the SDK notes it isn't yet
  checked against a captured response.
- `renew()` opens a checkout session for the next payment, reusing the
  subscription's customer and billing period — how an inactive subscription
  is restarted. The id travels in the body (`subscription_id`), not the path.
  **Since 2.5.0 it resolves `SubscriptionRenewal`**: `RenewalCoveredByCredit`
  (no session, nothing to pay) when renewal credit covers the whole renewal.
  Narrow with `"checkoutUrl" in result`.
- `updateBillingCycle` is collection-level too: the id is in the body. Since
  2.5.0 it's refused with a 422 (`ServerError`) while a plan change is booked.
- `changePreview()`/`change()` (2.4.0+) move a subscription onto another
  price — `changePreview()` is side-effect-free, `change()` applies it. Not
  auto-retried, even `changePreview()` despite changing nothing. Since 2.5.0
  `PlanChangeParams` takes an optional `prorationMode`
  (`"prorate_immediately"` default, or `"next_billing_date"` to book the
  switch for the current expiry, shown as `Subscription.scheduledChange`);
  `cancelScheduledChange(id)` withdraws a booking. Refusals **and field
  errors** answer 422 → `ServerError` with `status` 422. Detail in
  `subscriptions.md#changing-the-plan-240`.
- One-time purchases (`intervalType: "one_time"`) appear in `list()` but
  can't be cancelled, resumed, rescheduled or renewed — `ValidationError`.

Detail in `subscriptions.md`.

## `suqo.customers`

```ts
list(params?: PageParams): Promise<Page<Customer>>                  // GET   /api/v1/customers/
autoPaging(params?: PageParams): AsyncIterableIterator<Customer>
retrieve(id: string): Promise<Customer>                              // GET   /api/v1/customers/{id}/ — "cus_…" string
create(params: CreateCustomerParams): Promise<Customer>              // POST  /api/v1/customers/  — upsert
update(id: string, params: UpdateCustomerParams): Promise<Customer>  // PATCH /api/v1/customers/{id}/
```

No `delete`. `create()` requires `email` (2.0.0+; `phone` is optional) and is
an upsert. Detail in `customers.md`.

## `suqo.checkoutSessions` (2.0.0+)

```ts
create(params: CreateCheckoutSessionParams): Promise<CheckoutSessionResponse>  // POST /api/v1/checkout-sessions/
retrieve(id: string): Promise<CheckoutSession>                                  // GET  /api/v1/checkout-sessions/{id}/
```

The recommended way to collect payment. `create()` is rate-limited (20 a
minute per account). `retrieve()` only serves an **open** session — paid,
expired, unknown or someone else's throws `NotFoundError`. Since 2.5.0 both
`CheckoutSessionResponse` and `CheckoutSession` carry `reason`, `proration`
and `planSwitch`. Detail in `checkout-sessions.md`.

## `suqo.webhooks`

```ts
// Management (2.0.0+) — network calls
list(): Promise<Webhook[]>                                       // GET    /api/v1/webhooks/ — not paginated
create(params: CreateWebhookParams): Promise<Webhook>            // POST   /api/v1/webhooks/
retrieve(id: string): Promise<Webhook>                           // GET    /api/v1/webhooks/{id}/
replace(id: string, params: ReplaceWebhookParams): Promise<Webhook>  // PUT  /api/v1/webhooks/{id}/ — full overwrite
update(id: string, params: UpdateWebhookParams): Promise<Webhook>    // PATCH /api/v1/webhooks/{id}/ — partial
delete(id: string): Promise<void>                                // DELETE /api/v1/webhooks/{id}/
retrieveSecret(): Promise<WebhookSecret>                         // GET    /api/v1/webhooks/secret/
testDelivery(id: string): Promise<WebhookTestDelivery>           // POST   /api/v1/webhooks/{id}/test-delivery/ — 2.3.0+ (was Promise<void>)

// Verification — no network call
interface VerifyWebhookOptions {
  rawBody: string | Buffer;
  signature: string;      // "X-SUQO-Signature" header, e.g. "sha256=<hex>"
  timestamp: string;      // "X-SUQO-Timestamp" header, Unix seconds as a string
  secret: string;         // the signingSecret from retrieveSecret()
  toleranceSec?: number;  // default 300
}
verify(options: VerifyWebhookOptions): boolean   // never throws
```

`verify()` makes no network call and the API key plays no role in it — but
it's still a method on a constructed `SuqoClient`. Every failure mode returns
`false`. The two halves meet at `retrieveSecret()`, whose `signingSecret` is
what `verify()` takes.

Event payload types, for after `verify()` returns `true` and you
`JSON.parse(rawBody)` yourself: `WebhookEvent` (the union),
`WebhookEventType`, `CheckoutSucceededEvent`, `CheckoutFailedEvent`,
`SubscriptionStatusChangedEvent`, `SubscriptionRenewalReminderEvent` plus its
`RenewalReminderType` (2.4.0+), `ApiKeyCreatedEvent`, `ApiKeyDeletedEvent`,
`ApiKeyExpiredEvent`, `ApiKeyExpiringSoonEvent`, `KycStatusChangedEvent`
(2.3.0+), and since 2.5.0 `SubscriptionPlanChangedEvent`,
`SubscriptionScheduledChangeCancelledEvent`, `InvoiceIssuedEvent`,
`InvoicePaidEvent`, `InvoiceReminderEvent`. Every event type gained a
`delivery_id` in 2.4.0 — required on `KycStatusChangedEvent` and the five
2.5.0 events, optional on the rest. Full shapes and the management resource
in `webhooks.md`.

## `suqo.payouts` (2.2.0+)

```ts
list(params?: PageParams): Promise<Page<Payout>>            // GET  /api/v1/payouts/ — newest first
autoPaging(params?: PageParams): AsyncIterableIterator<Payout>
create(): Promise<Payout>                                    // POST /api/v1/payouts/ — no arguments, no body
retrieve(payoutId: string): Promise<Payout>                  // GET  /api/v1/payouts/{payoutId}/ — "PYT-…"
```

`create()` needs a verified bank account. A refusal is a `ValidationError`
with the reason in `err.rawBody.code`. Detail in `payouts.md`.

## `suqo.bankAccounts` (2.2.0+)

```ts
list(): Promise<BankAccount[]>                                          // GET    /api/v1/bank-accounts/ — not paginated
create(params: CreateBankAccountParams): Promise<BankAccount>          // POST   /api/v1/bank-accounts/ — starts unverified
retrieve(id: BankAccountId): Promise<BankAccount>                       // GET    /api/v1/bank-accounts/{id}/
update(id: BankAccountId, params: UpdateBankAccountParams): Promise<BankAccount>  // PATCH /api/v1/bank-accounts/{id}/ — verifies with the OTP
delete(id: BankAccountId): Promise<void>                                // DELETE /api/v1/bank-accounts/{id}/
sendOtp(id: BankAccountId): Promise<void>                               // POST   /api/v1/bank-accounts/{id}/send-otp/

type BankAccountId = string | number;   // not exported; number is deprecated
```

Since 2.5.0 `BankAccount.id` is a **string** (`"bnkac_…"`) — it was the one
integer id in the SDK through 2.4.x. The methods still accept a `number`
(deprecated, kept so 2.x code compiles). `update()` always needs the emailed
`code` (a string). `update()` and `sendOtp()` are rate-limited. Detail in
`bank-accounts.md`.

## `suqo.byop` (2.2.0+)

```ts
listPaymentMethods(): Promise<PaymentMethod[]>                                          // GET   /api/v1/byop/payment-methods/ — not paginated
replaceCredentials(paymentMethodId: string, credentials: ByopCredentials): Promise<void>  // PATCH /api/v1/byop/credentials/{id}/ — full replace
updateProcessingFee(paymentMethodId: string, params: UpdateByopFeeParams): Promise<ByopFee> // PATCH /api/v1/byop/fees/{id}/
```

The two writes throw `PermissionDeniedError` until SUQO switches the account
to BYOP, and both are rate-limited. **The four BYOP types (`PaymentMethod`,
`ByopCredentials`, `UpdateByopFeeParams`, `ByopFee`) are importable from
`@suqo/sdk` only from 2.2.1** — 2.2.0 shipped the methods without exporting
them. **`esewa_intent` was deprecated in 2.3.0 and removed outright in
2.4.0** — it is no longer a member of `ByopCredentials`/`PaymentType` at
all, so code assigning `paymentType: "esewa_intent"` directly no longer
type-checks; use `paymentType: "esewa"` with the optional
`intentMerchantSecret` field instead. Detail in `byop.md`.

## `suqo.subSellers` (2.3.0+)

```ts
list(params?: PageParams): Promise<Page<SubSeller>>                         // GET   /api/v1/sub-sellers/
autoPaging(params?: PageParams): AsyncIterableIterator<SubSeller>
register(params: RegisterSubSellerParams): Promise<SubSellerRegistration>    // POST  /api/v1/sub-sellers/registration/ — multipart/form-data
requestConsent(email: string): Promise<SubSellerConsent>                     // POST  /api/v1/sub-sellers/registration/
verifyConsent(consentId: string, params: VerifySubSellerConsentParams): Promise<SubSeller>  // POST /api/v1/sub-sellers/consent/{id}/verify/
resubmitKyc(subSellerId: string, params: ResubmitSubSellerKycParams): Promise<SubSeller>     // PATCH /api/v1/sub-sellers/{id}/kyc/ — multipart/form-data
retrieveMdr(subSellerId: string): Promise<SubSellerMdr>                                      // GET   /api/v1/sub-sellers/{id}/mdr/ — 2.5.0+
updateMdr(subSellerId: string, params: UpdateSubSellerMdrParams): Promise<SubSellerMdr>      // PATCH /api/v1/sub-sellers/{id}/mdr/ — 2.5.0+, partial
```

Manages *your own* sub-sellers — the businesses your account acts for. The
API refuses these calls with a `Suqo-Account` header, so called on a
`withAccount()` client every method throws `SuqoConfigError` before any
request. Your own account must be KYC-verified (`KycRequiredError`
otherwise). `register`/`requestConsent`/`resubmitKyc` share one rate limit
(10/hour by default); `verifyConsent` has its own (20/hour by default,
undocumented in Swagger). None of the five is retried. `retrieveMdr`/
`updateMdr` (2.5.0+) read and set your MDR on that sub-seller's BYOP
payments; `updateMdr` with neither field throws `SuqoConfigError`, and isn't
retried. Detail in `sub-sellers.md`.

## `suqo.feeInvoices` (2.5.0+)

```ts
list(params?: PageParams): Promise<Page<FeeInvoice>>         // GET /api/v1/fee-invoices/ — newest period first
autoPaging(params?: PageParams): AsyncIterableIterator<FeeInvoice>
```

The monthly BYOP fee invoices on your sub-seller links — the ones you issued
for your MDR, and SUQO's own. Like `subSellers`, throws `SuqoConfigError` on
a `withAccount()` client and needs your own KYC (`KycRequiredError`). Detail
in `sub-sellers.md#your-mdr-and-fee-invoices-250`.

## `suqo.withAccount()` and `suqo.notificationSettings` (2.3.0+)

```ts
withAccount(subSellerId: string): SuqoClient   // throws SuqoConfigError for an empty id or one with whitespace
get account(): string | null                   // the sub-seller id this client acts as, or null

// suqo.notificationSettings — only meaningful on a client returned by withAccount()
retrieve(): Promise<NotificationSettings>                           // GET   /api/v1/configurations/notifications/
update(params: UpdateNotificationSettingsParams): Promise<NotificationSettings>  // PATCH /api/v1/configurations/notifications/
```

`withAccount(id)` returns a new client that sends `id` as the `Suqo-Account`
header on every call — every resource works through it the same way it does
on the original client, with two exceptions: `shop.subSellers` and (2.5.0+)
`shop.feeInvoices` throw `SuqoConfigError`, since sub-seller management is
never done "as" a sub-seller. `notificationSettings` is your buyer email/SMS override for the
sub-seller a `withAccount()` client acts for — it governs only the sales
*you* make for that business, not the business's own direct sales. Both
methods throw `SuqoConfigError` on a client with no `account`, and
`KycRequiredError` until the sub-seller's own KYC is verified. Neither is
retried. Detail in `sub-sellers.md`.

## Rate limits

Ten calls are rate-limited and throw `RateLimitError` (with `retryAfter` in
ms) past the limit: `checkoutSessions.create()` (20 a minute per account),
`bankAccounts.update()`, `bankAccounts.sendOtp()`, `byop.replaceCredentials()`
and `byop.updateProcessingFee()` (limits not published),
`webhooks.testDelivery()` (10 a minute per account by default), plus, since 2.3.0,
`subSellers.register()`/`.requestConsent()`/`.resubmitKyc()` (10 an hour by
default, shared) and `subSellers.verifyConsent()` (20 an hour by default, per
account). All ten are writes, so none is retried for you. The SDK's own
JSDoc still calls checkout-session create "the API's one rate-limited
endpoint" — that line predates 2.2.0.

## `mapHttpError`

```ts
interface HttpErrorInput {
  status: number;
  statusText?: string;
  body?: unknown;
  requestId?: string;
  retryAfter?: number;
}

function mapHttpError(input: HttpErrorInput): SuqoError
```

The single status→error-class mapper every resource call routes through
internally. Exported for anyone building a custom transport around the same
rules. Full hierarchy in `errors.md`.

## Pagination helpers

```ts
interface Page<T> { count: number; next: string | null; previous: string | null; results: T[]; }
interface PageParams { page?: number; pageSize?: number; }   // pageSize -> wire page_size
type SubscriptionPage<T> = Page<T> & {
  totalSubscriptions: number; activeSubscriptions: number;
  dueSubscriptions: number; inactiveSubscriptions: number;
};

function toPageQuery(params?: PageParams): QueryParams
function deserializePage<TWireItem, T>(wire: Page<TWireItem>, deserializeItem: (item: TWireItem) => T): Page<T>
function listAll<T>(firstPage: Page<T>, fetchNext: (nextUrl: string) => Promise<Page<T>>, maxPages?: number): AsyncIterableIterator<T>
function bridgeAutoPaging<T>(fetchFirstPage: () => Promise<Page<T>>, fetchNext: (nextUrl: string) => Promise<Page<T>>, maxPages?: number): AsyncIterableIterator<T>
```

Paginated: products, subscriptions, customers, payouts, subSellers (2.3.0+),
feeInvoices (2.5.0+).
**Not** paginated (a bare array): `webhooks.list()`, `bankAccounts.list()`,
`byop.listPaymentMethods()`. Full detail in `pagination.md`.

## `VERSION`

```ts
const VERSION: string;   // the installed package version, e.g. "2.5.0"
```

## Enums / unions

```ts
const SubscriptionStatus = {
  PendingCheckout: "pending_checkout", Active: "active", Due: "due",
  Cancelled: "cancelled", PendingCancellation: "pending_cancellation", Inactive: "inactive",
} as const;
type SubscriptionStatus = (typeof SubscriptionStatus)[keyof typeof SubscriptionStatus] | (string & {});
```

The trailing `| (string & {})` is deliberate — it keeps the union open so a
status added server-side still type-checks, while autocomplete still suggests
the six known literals. Narrow with strict `===` against
`SubscriptionStatus.Active` etc., and always keep a fallback branch.

The same "known values or any string" pattern types `Product.type`,
`BillingPeriod.intervalType`, `ProductVat.vatType`,
`CheckoutSession.sessionType`, `Webhook.event`, `Payout.status`
(`"PENDING" | "COMPLETED"`), `PaymentMethod.paymentType`,
`SubSellerKyc.status` (2.3.0+), `SubSellerKycFields.taxDocumentType`
(2.3.0+, `"pan" | "vat"` known), `PlanChangeQuote.type`/`.basis` (2.4.0+,
`"upgrade" | "downgrade" | "lateral"` / `"last_payment" | "current_price"`
known), and since 2.5.0 `PlanChangeQuote.prorationMode`
(`"prorate_immediately" | "next_billing_date"`), the `reason` on checkout
sessions and plan-change quotes (`"new" | "renewal" | "plan_change" |
"billing_fee"`), `SubSellerMdr.mdrType` (`"percent" | "fixed"`) and
`FeeInvoice.mode`/`.status` (`"test" | "live"` / `"open" | "paid"`) — but
their alias names (`IntervalType`, `PayoutStatus`, `PaymentType`,
`KycStatus`, `TaxDocumentType`, `ProrationMode`, `CheckoutSessionReason`,
`FeeType`, `GatewayMode`, …) are **not exported**. Write the literals; don't
import the alias. (`PlanChangeParams.prorationMode`, the input, is a closed
`"prorate_immediately" | "next_billing_date"`.)

**One exception: `RenewalReminderType` (2.4.0+) is exported by name** —
`SubscriptionRenewalReminderEvent.reminder_type`'s known values
(`"before_early" | "before_two_days" | "expiry" | "after_three_days" |
"after_seven_days"`, plus any other string) can be imported directly, unlike
every alias in the paragraph above.

Full model property lists are in `models.md`; the full error hierarchy is in
`errors.md`; webhook event payload types are in `webhooks.md`.

## Not public — don't reach for these

Never exported from the package entry point. None of this is part of the
contract; don't import it into generated code and don't document behavior
based on it.

- `src/client/index.ts` and `src/auth/index.ts` — dead stubs (`export {}`).
  The real client is the sibling file `src/client.ts`. Authentication is one
  inline `Authorization: Bearer <apiKey>` header inside the internal HTTP
  layer; there's no auth module, no token refresh.
- `HttpClient`, `SdkConfig` and everything under `src/http/` and
  `src/config/` — internal.
- Every `serialize*`/`deserialize*` helper in a resource file — exported
  there only for the SDK's own unit tests.
- Every `*Resource` class.
