# Design: Preserve text_link URL in webhook v2

Status: planning. No production change is approved until the user reviews this
design and the task is started.

## Scope

This change adds one source fact to the existing opt-in v2 Message contract:
the target URL of a `textEntityTypeTextUrl` entity. It does not change the v1
envelope, the delivery queue, the endpoint schema selection, or the set of
projected content types.

## Current Code Paths

- `internal/service/push/messagev2/model.go` — `Entity` currently holds
  `Offset`, `Length`, and `Type`.
- `internal/service/push/messagev2/serializer.go` — `Entity.marshal` emits
  those three keys; `validateNotification` checks entity discriminators and
  offsets.
- `internal/app/handler/projection_v2.go` — `v2FormattedTextFor` maps each
  `*client.TextEntity` to `messagev2.Entity`, keeping only the type
  discriminator.
- `internal/service/push/delivery.go` — `RenderPayload` selects v1 or v2 per
  endpoint; no field rewriting happens here.
- `internal/service/push/README.md` — currently documents v1 only.

## Contract

Additive v2 entity shape:

```json
{
  "text": "看这里",
  "entities": [
    {
      "offset": 0,
      "length": 3,
      "type": "textEntityTypeTextUrl",
      "url": "tg://resolve?domain=example"
    }
  ]
}
```

Rules:

- `url` appears only when `type` is `textEntityTypeTextUrl`.
- The value is copied verbatim from `client.TextEntityTypeTextUrl.Url`.
- An empty source URL is preserved as `"url": ""`; it is a present fact, not an
  absent one.
- No scheme, host, length, or path validation is performed.
- `link_preview` and media file data remain absent.
- `schema_version` stays `2`. The field is additive within the opt-in v2
  contract.

## Model

`messagev2.Entity` gains:

```go
// URL is the source target for textEntityTypeTextUrl. Nil means the entity
// type does not carry a URL; a non-nil pointer may point at an empty string.
URL *string
```

The pointer distinguishes "not applicable" from "present but empty". A plain
`string` plus `omitempty` cannot express that distinction.

Add a package-level discriminator constant:

```go
const EntityTypeTextURL = "textEntityTypeTextUrl"
```

This keeps `messagev2` free of a TDLib import while allowing validation.

## Projection

In `v2FormattedTextFor`, after the existing discriminator check:

```go
entity := messagev2.Entity{Offset: e.Offset, Length: e.Length, Type: t}
if textURL, ok := e.Type.(*client.TextEntityTypeTextUrl); ok {
    url := textURL.Url
    entity.URL = &url
}
```

All other entity types leave `URL` nil. The projection does not trim, escape,
resolve, or filter the value.

## Serialization

`Entity.marshal` adds `url` only when `URL != nil`:

```go
out := map[string]any{
    "offset": e.Offset,
    "length": e.Length,
    "type":   e.Type,
}
if e.URL != nil {
    out["url"] = *e.URL
}
```

`encoding/json` continues to sort map keys, so equal facts still produce equal
bytes.

## Validation

Extend entity validation with two symmetric rules:

- `URL != nil` and `Type != EntityTypeTextURL` → invalid.
- `Type == EntityTypeTextURL` and `URL == nil` → invalid.

The second rule makes the contract self-describing: a text-link entity without
its target is not a valid v2 fact. An empty URL passes, because the source
carried a present-but-empty value.

No URL content validation is added.

## Compatibility

- v1 is untouched and remains the default.
- v2 remains opt-in per endpoint via `schemaVersion: 2`.
- Existing v2 consumers that ignore unknown keys are unaffected.
- Consumers that reject unknown keys must opt into the updated schema; this is
  an additive contract change, not a silent v1 change.
- No fallback to v1, raw TDLib, or text-only JSON is introduced.

## Security And Trust

- The URL is untrusted data. Preserving it does not authorize a request.
- No server-side fetching, HEAD checks, preview generation, or redirect
  following is added.
- No scheme allowlist, host allowlist, or per-field truncation is added.
- If a whole-payload size limit is needed later, it belongs to the transport
  layer and must fail explicitly rather than truncate a field.

## Failure Modes

| Condition | Behavior |
|---|---|
| `textEntityTypeTextUrl` with a URL | Serialize `url` verbatim |
| `textEntityTypeTextUrl` with empty URL | Serialize `"url": ""` |
| Any other entity with a non-nil URL | Validation rejects the notification |
| `textEntityTypeTextUrl` with nil URL | Validation rejects the notification |
| URL longer than any consumer limit | Still serialized; consumer/transport decides |
| Endpoint selected v1 | Existing v1 text-only envelope; no `url` |

## Test Strategy

- Projection: hidden anchor preserves URL; visible URL has nil URL; `tg://`
  survives; empty URL remains a non-nil pointer to `""`.
- Serializer: `url` key appears only when non-nil; empty string is emitted.
- Validation: URL on a non-text-url entity is rejected; text-url without URL is
  rejected.
- Delivery: v2 body contains the URL; v1 body remains unchanged.
- Regression: the existing `link_preview` absence assertion still holds.

## Rejected Alternatives

- **Field-level length cap / scheme allowlist / reject over limit** — rewrites
  the source value, drops valid `tg://` links, and has no precedent in the
  checked contracts.
- **Omit empty URL** — loses the difference between "not applicable" and
  "present but empty".
- **Add link preview** — derived, potentially large, and out of scope.
- **Switch to thin notifications** — a separate product decision, not needed
  to fix the lost source fact.

## Rollout And Rollback

The change is one additive field plus projection, validation, tests, and
documentation. Revert the task commit to restore the previous v2 shape; v1 and
delivery behavior are unaffected either way.
