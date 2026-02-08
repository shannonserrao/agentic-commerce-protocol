## Add Google Pay and Samsung Pay Delegated Payment Support

Adds `google_pay` and `samsung_pay` as new payment method types in the Delegate Payment API, enabling merchants to accept Google Pay and Samsung Pay encrypted payment tokens via delegated payment providers.

### Changes

- **JSON Schema**: Added `PaymentMethodGooglePay`, `PaymentMethodSamsungPay`, and `GooglePayToken` definitions to `schema.delegate_payment.json`. Updated `DelegatePaymentRequest.payment_method` to use `oneOf` discriminated by `type` field (`card`, `google_pay`, `samsung_pay`). Added `invalid_payment_method` error code.
- **OpenAPI**: Added `PaymentMethodGooglePay`, `PaymentMethodSamsungPay`, and `GooglePayToken` component schemas to `openapi.delegate_payment.yaml`. Updated `DelegatePaymentRequest.payment_method` with `oneOf` and `discriminator`. Added request examples for both wallet types. Added `invalid_payment_method` error code.
- **Examples**: Added Google Pay and Samsung Pay request/response examples to `examples.delegate_payment.json`, including an `invalid_payment_method` error example.
- **RFC**: Updated `rfc.delegate_payment.md` with new payment method sections (§3.4 PaymentMethodGooglePay, §3.5 PaymentMethodSamsungPay), per-type validation rules (§7), wallet payment examples (§8.2, §8.3), updated conformance checklist, and error code guidelines.

### Design Decisions

- **Opaque payload forwarding**: ACP does not decrypt, interpret, or validate wallet token contents. Encrypted payloads are forwarded as-is to the delegated payment provider.
- **No certificate management**: Certificate management and token decryption are the delegated payment provider's responsibility.
- **Processor-agnostic**: Both wallet types work with any delegated payment provider, consistent with ACP's processor-agnostic principles.

### Backward Compatibility

Fully backward-compatible. The existing `card` payment method type is unchanged. New wallet types are additive and optional.

### Files Updated

- `spec/unreleased/json-schema/schema.delegate_payment.json`
- `spec/unreleased/openapi/openapi.delegate_payment.yaml`
- `examples/unreleased/examples.delegate_payment.json`
- `rfcs/rfc.delegate_payment.md`
