# URL Field Fact-Check

Checked on 2026-12-09 against the pinned dependency and public specifications.

## Source Model

- `C:\Users\ying\go\pkg\mod\github.com\zelenin\go-tdlib@v0.7.6\client\type.go:26729`
  defines `TextEntityTypeTextUrl` with `Url string` and the comment
  "HTTP or tg:// URL to be opened when the link is clicked". A projection that
  accepts only `http`/`https` would drop a source-valid `tg://` target.
- `C:\Users\ying\go\pkg\mod\github.com\zelenin\go-tdlib@v0.7.6\client\type.go:23742`
  defines `MessageText` with `Text`, `LinkPreview`, and `LinkPreviewOptions`.
  Link preview is present in the source model but deliberately not projected
  by v2.
- Telegram Bot API `MessageEntity` documents `text_link` with a `url` field.

## Webhook Contracts

- Stripe Event: `data.object` is a snapshot of the API resource at event
  creation time; the docs describe using it as a snapshot and allow a later
  API read for the latest version. URL fields such as `hosted_invoice_url` and
  `receipt_url` are ordinary resource fields.
  <https://docs.stripe.com/api/events/object>
- GitHub webhooks: delivery payloads are capped at 25 MB and are not delivered
  when over the limit; `X-Hub-Signature-256` signs the raw body. GitHub does
  not truncate individual fields.
  <https://docs.github.com/en/webhooks/webhook-events-and-payloads>
- Standard Webhooks: the signature covers `webhook-id.timestamp.raw_body`;
  receivers verify the timestamp and the signature. The spec recommends
  keeping payloads small (typically under 20 KB) and using a thin payload with
  a link for large resources; it does not define per-field filtering.
  <https://www.standardwebhooks.com/>
- CloudEvents: the envelope is minimal and `data` is domain-specific and
  intentionally opaque to the spec. Producers choose the data shape.
  <https://github.com/cloudevents/spec/blob/main/cloudevents/spec.md>

## Adversarial Audit

The earlier proposal to "add url but limit length, accept only http/https, and
reject over-limit values" was rejected as delivery-layer content rewriting:

1. It conflicts with the source model, which explicitly allows `tg://`.
2. It treats a single field as a security boundary, while SSRF controls belong
   to the layer that actually makes a request.
3. It would make one long URL fail or alter an otherwise valid event.
4. It has no counterpart in the checked contracts: whole-payload limits exist,
   per-field rewriting does not.

The accepted boundary is:

- schema projection (select and shape fields) at the source-to-v2 boundary;
- source validation at Telegram/product ingress;
- whole-payload limits, signing, and explicit failure at transport;
- URL trust and request policy at the consumer.
