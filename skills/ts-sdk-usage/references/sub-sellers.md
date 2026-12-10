# Sub-sellers (`@suqo/sdk` 2.3.0+)

`suqo.subSellers` — `list`, `autoPaging`, `register`, `requestConsent`,
`verifyConsent`, `resubmitKyc`. `suqo.withAccount()` and
`suqo.notificationSettings` are documented here too since all three exist
only to support acting as a sub-seller. Signatures in `api-surface.md`.

A sub-seller is a business your account acts for. You add it, by
registering it or by getting its consent if it's already on SUQO. Then you
act as it: a `withAccount()` client sends its id as the `Suqo-Account`
header, so every call runs as that business. Your own account must be
KYC-verified to manage sub-sellers (`KycRequiredError` otherwise).

## Acting as a sub-seller

```ts
const shop = suqo.withAccount("usr_Ab12Cd34Ef56Gh78"); // a new client; suqo is unchanged
shop.account; // "usr_Ab12Cd34Ef56Gh78"

await shop.products.list();                  // that business's catalog
await shop.checkoutSessions.create({ ... }); // a session that pays that business
```

Every resource works through `shop` the same way it does on `suqo`. The
only exception is `shop.subSellers`, which still throws `SuqoConfigError` —
sub-seller management is never done "as" a sub-seller, only from your own
account.

- **Customers, webhooks, payouts and bank accounts stay separate for each
  parent.** The customers and webhooks you create while acting for a
  business are yours alone. Another parent of the same business doesn't see
  them, and neither does the business.
- **Billing calls need the sub-seller's KYC.** Until SUQO approves it
  (`kyc.status === "KYC_VERIFIED"`), they throw `KycRequiredError`.
- **The id must be one of your active sub-sellers.** Otherwise every call
  throws `PermissionDeniedError` ("No access to this account."). Unknown,
  not-yours and deactivated ids all get this same answer.
- `withAccount("")`, or an id with whitespace, throws `SuqoConfigError`
  before any request. You can also pass `account` directly to the
  constructor: `new SuqoClient({ apiKey, account })`.
- `suqo.account` (a getter, not a method) is `null` on a client with no
  account, and the sub-seller id on one returned by `withAccount()`.

## Managing your sub-sellers

`suqo.subSellers` manages *your own* sub-sellers. The API refuses these
calls with a `Suqo-Account` header, so on a `withAccount()` client they
throw `SuqoConfigError` before any request is sent.

| Method | HTTP | Notes |
| --- | --- | --- |
| `list(params?)` / `.autoPaging(params?)` | `GET /sub-sellers/` | Active ones, newest first. Paginated. |
| `register(params)` | `POST /sub-sellers/registration/` | Creates the account and submits its KYC in one `multipart/form-data` call. See "Registering" below. |
| `requestConsent(email)` | `POST /sub-sellers/registration/` | For a business already on SUQO. See "Adding a business already on SUQO" below. |
| `verifyConsent(consentId, { code })` | `POST /sub-sellers/consent/{id}/verify/` | Adds the business; resolves the `SubSeller`. |
| `resubmitKyc(subSellerId, params)` | `PATCH /sub-sellers/{id}/kyc/` | Only the fields you pass. See "KYC" below. |

A `SubSeller` is `{ id, email, legalBusinessName, kyc: { status,
rejectionReason, resubmittedAt, verifiedAt }, createdAt }`. Pass its `id` to
`withAccount()`.

## Registering

```ts
import { readFile } from "node:fs/promises";

const res = await suqo.subSellers.register({
  email: "shop@example.com",
  phone: "9812345678", // optional
  legalBusinessName: "Example Traders Pvt. Ltd.",
  contactPersonName: "Sita Sharma",
  businessAddress: "Kathmandu",
  taxDocumentType: "pan", // or "vat"; optional, but see "Tax document" below
  number: "123456789", // at least 9 characters; required when taxDocumentType is set
  registrationDocument: { filename: "pan.pdf", content: await readFile("pan.pdf") },
  businessLogo: { filename: "logo.png", content: await readFile("logo.png") }, // optional
});

if (res.result === "created") {
  res.subSeller.kyc.status; // "KYC_VERIFICATION_PENDING"
} else {
  // "consent_requested": the email is already on SUQO, so nothing was created and the KYC was ignored
  res.consentId; // finish with verifyConsent()
}
```

- **Files.** Pass a file as a `File` (its `name` is used), or as `{
  filename, content }` where `content` is a `Blob`, `ArrayBuffer` or
  `Uint8Array` (a Node `Buffer` works). The extension must match the
  content — the API checks the file's leading bytes. `registrationDocument`
  can be a PDF, PNG, JPEG or WebP. Each file is capped at 20 MB. A `Blob`
  with no filename throws `SuqoConfigError`.
- **Tax document.** `taxDocumentType` and `number` are optional, and
  `number` is required once `taxDocumentType` is set. Without them the
  registration still succeeds, but the KYC starts at `KYC_INCOMPLETE`
  rather than `KYC_VERIFICATION_PENDING`, and the business can't be billed
  until you send both through `resubmitKyc()`.
- **What happens next.** The new account starts at
  `KYC_VERIFICATION_PENDING` (or `KYC_INCOMPLETE` without the tax
  document, see above), and the business is emailed an invitation to set a
  password.
- **Errors.** A rejected field throws `ValidationError`, and its
  `fieldErrors` keys are the snake_case wire names, e.g.
  `err.fieldErrors.legal_business_name`. If you already act for the
  business, the error is on `fieldErrors.email`.
- **Rate limit and retries.** Registration is rate-limited to 10 an hour per
  account by default, shared with `requestConsent()` and `resubmitKyc()`,
  and throws `RateLimitError` over the limit. It is never retried.

## Adding a business already on SUQO

```ts
const { consentId } = await suqo.subSellers.requestConsent("owner@business.example");
// The business receives a one-time code by email and gives it to you.
const subSeller = await suqo.subSellers.verifyConsent(consentId, { code: "123456" });
const shop = suqo.withAccount(subSeller.id);
```

- **The answer to `requestConsent()` never says whether a code went out.**
  You get the same answer either way.
- **If the email isn't on SUQO,** `requestConsent()` throws
  `ValidationError` for the missing KYC fields, because the API treats the
  call as a registration. Use `register()` instead.
- **Each consent allows 5 wrong tries and lasts 10 minutes.** Any failure (a
  wrong, expired or reused code, or an unknown `consentId`) throws the same
  `ValidationError`, on `fieldErrors.code`.
- **Rate limit.** `verifyConsent()` is limited per account: 20 an hour by
  default (be-suqo's `THROTTLE_RATE_SUB_SELLER_CONSENT`; Swagger doesn't
  publish the figure). Never retried.

## KYC

`kyc.status` is one of (an open union — a value the API adds later still
decodes, see `api-surface.md`):

- `KYC_VERIFICATION_PENDING`: under review.
- `KYC_VERIFIED`: approved — required before billing calls work through a
  `withAccount()` client for this business.
- `KYC_RE_VERIFICATION`: rejected. `kyc.rejectionReason` says why, in plain
  text.
- `KYC_INCOMPLETE`: details are missing.

To hear about a change instead of polling `list()`, register a webhook for
`kyc.status_changed`. It fires each time the KYC of your account or of a
sub-seller you act for is submitted, approved or rejected. `account_id`
says which business it is:

```ts
await suqo.webhooks.create({ event: "kyc.status_changed", endpointUrl: "https://example.com/suqo/webhooks" });

// In your handler, after webhooks.verify():
const event = JSON.parse(rawBody) as WebhookEvent;
if (event.event === "kyc.status_changed" && event.current_status === "KYC_RE_VERIFICATION") {
  // event.account_id is the sub-seller's id; event.rejection_reason says why
}
```

Full event payload shape in `webhooks.md`.

To resubmit after a rejection:

```ts
await suqo.subSellers.resubmitKyc(subSeller.id, {
  registrationDocument: { filename: "pan.pdf", content: await readFile("pan-clear.pdf") },
});
```

- **When it works.** Resubmitting only works while the status is
  `KYC_RE_VERIFICATION` or `KYC_INCOMPLETE`. Otherwise it throws
  `ValidationError`. On success the status moves back to
  `KYC_VERIFICATION_PENDING` for every parent.
- **At least one field.** An empty `params` throws `SuqoConfigError` before
  any request.
- **Not your sub-seller.** An id that isn't one of your active sub-sellers
  throws `NotFoundError`.

## Buyer notifications for a sub-seller

By default SUQO emails and texts buyers about the sales you make for a
sub-seller. You can turn either channel off, per sub-seller, through a
`withAccount()` client:

```ts
const shop = suqo.withAccount(subSeller.id);
await shop.notificationSettings.retrieve();
// { buyerEmailNotificationsEnabled: true, buyerSmsNotificationsEnabled: true }
await shop.notificationSettings.update({ buyerSmsNotificationsEnabled: false });
```

- **Only your own sales.** The setting covers only the sales you make for
  that business. The business's own dashboard switches still cover its
  direct sales.
- **Both channels start on.** They stay on until you turn one off.
- **Needs an account.** On a client without one, both methods throw
  `SuqoConfigError` before any request.
- **Needs the sub-seller's KYC.** If the sub-seller isn't KYC-verified,
  both methods throw `KycRequiredError`. Neither is retried.
