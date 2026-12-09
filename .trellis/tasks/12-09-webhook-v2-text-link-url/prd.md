# Preserve text_link URL in webhook v2

## Goal

Make the opt-in v2 webhook Message fact preserve the source
`textEntityTypeTextUrl` target URL verbatim, keep v1 unchanged, and forbid
delivery-layer scheme filtering or per-field truncation. Document the remaining
lossy boundaries (link preview and media file data) and lock the behavior with
contract tests.

## Background And Decision

The v2 Message-only schema projects TDLib facts into canonical JSON. Today
`formatted_text.entities` keeps only `offset`, `length`, and `type`. A visible
URL (`textEntityTypeUrl`) survives because its address is a substring of
`text`; a hidden anchor (`textEntityTypeTextUrl`) loses the address that lives
only in the entity.

The source model does supply that address: go-tdlib v0.7.6 defines
`TextEntityTypeTextUrl.Url` with the comment "HTTP or tg:// URL to be opened
when the link is clicked". The same upstream `MessageText` also carries
`LinkPreview` and `LinkPreviewOptions`; those remain deliberately out of the
v2 contract.

Fact-check against mature contracts (Stripe, GitHub, CloudEvents, Standard
Webhooks) does not support field-level rewriting in the delivery layer:
providers either publish a resource snapshot or a thin notification, sign the
raw body, and apply limits to the whole payload. None of them re-validate,
truncate, or scheme-filter an individual string field while claiming a
canonical snapshot. See `research/url-facts.md`.

Decision: preserve the `textEntityTypeTextUrl` URL as a source fact in v2.
Do not add scheme allowlists, per-field length caps, truncation, URL
resolution, or link-preview projection.

## Requirements

- For a `textEntityTypeTextUrl` entity, serialize the source URL verbatim as
  `url`.
- For every other entity type, omit `url`. A URL on a non-text-url entity is
  invalid.
- Preserve the distinction between "not applicable" and "present but empty":
  a `textEntityTypeTextUrl` with an empty source URL still serializes
  `"url": ""`.
- The serializer must remain deterministic and must not synthesize, normalize,
  resolve, or validate URL scheme/host.
- A `textEntityTypeTextUrl` without a URL is invalid at the v2 validation
  boundary.
- Keep v1 unchanged: it remains the default text-only envelope.
- Keep `schema_version: 2`; this is an additive field inside the existing
  opt-in schema.
- Document that link previews, media file data, and URL fetching remain out of
  scope, and that consumers must treat the URL as untrusted input.
- Do not change queue, retry, timeout, HMAC, or endpoint-selection behavior.

## Acceptance Criteria

- [ ] A v2 notification for a message with a hidden anchor contains the exact
  source URL in the corresponding entity, including a `tg://` URL.
- [ ] A v2 notification for a visible URL still contains only `offset`,
  `length`, and `type`; no duplicate `url` field is added.
- [ ] A v2 notification for a `textEntityTypeTextUrl` with an empty source URL
  serializes `"url": ""`.
- [ ] Validation rejects `url` on a non-text-url entity and rejects a
  `textEntityTypeTextUrl` without `url`.
- [ ] The v1 envelope and its rendered JSON are byte-for-byte unchanged for the
  same source event.
- [ ] No production or test code adds scheme filtering, per-field length
  limits, truncation, URL fetching, or link-preview projection.
- [ ] `internal/service/push/README.md` documents v2 opt-in, the preserved
  field, the remaining lossy boundaries, and the trust boundary.
- [ ] Targeted tests are proven red before green; `go vet ./...` and
  `go test ./internal/...` pass in Linux CI.

## Constraints

- The URL is data, not an instruction: preserving it never authorizes a
  network request.
- `tg://` and other source-accepted schemes must not be filtered out.
- An over-limit URL must not be truncated. If a whole-payload limit is added
  later, it is a transport decision with an explicit failure, not a field
  rewrite.
- `messagev2` stays free of TDLib imports; TDLib-specific mapping stays in the
  handler projection.

## Non-Goals

- Projecting link previews, thumbnails, media bytes, or file identifiers.
- Resolving, expanding, canonicalizing, or fetching URLs.
- SSRF defenses, consumer-side rendering policy, or scheme allowlists.
- A v3 schema, thin-notification mode, or endpoint-level redaction policy.

## Notes

- Fact-check sources and the adversarial-audit conclusion are recorded in
  `research/url-facts.md`.
- Keep `prd.md` focused on requirements, constraints, and acceptance criteria.
