# Implement: Preserve text_link URL in webhook v2

Status: planning. Do not start until the user reviews this plan and the PRD.

## Preconditions

- User approves the additive v2 field and the no-field-rewriting boundary.
- No v1 schema change, no link-preview projection, no URL fetching.

## Ordered Work

- [ ] 1. Add `EntityTypeTextURL` and `Entity.URL *string` to
  `internal/service/push/messagev2/model.go`; document nil vs empty semantics.
- [ ] 2. Write the RED serializer tests first:
  - `url` is emitted for a text-url entity;
  - `url` is omitted for other entities;
  - `"url": ""` is emitted for an empty text-url target;
  - URL on a non-text-url entity is rejected;
  - text-url without URL is rejected.
- [ ] 3. Extend `Entity.marshal` and entity validation in
  `internal/service/push/messagev2/serializer.go` until the RED tests pass.
- [ ] 4. Write the RED projection tests in
  `internal/app/handler/projection_v2_test.go`:
  - hidden anchor with `https://` URL;
  - hidden anchor with `tg://` URL;
  - hidden anchor with an empty URL;
  - visible `textEntityTypeUrl` has nil URL;
  - `link_preview` remains absent from serialized bytes.
- [ ] 5. Map `*client.TextEntityTypeTextUrl.Url` verbatim in
  `v2FormattedTextFor`; keep every other entity type nil.
- [ ] 6. Add a delivery/endpoint regression test proving the v2 body contains
  `url` while the v1 body stays byte-identical for the same event.
- [ ] 7. Update `internal/service/push/README.md` with:
  - `schemaVersion: 2` opt-in;
  - the preserved `textEntityTypeTextUrl.url`;
  - no link preview, media file data, URL fetching, scheme filtering, or
    field truncation;
  - the consumer trust boundary.
- [ ] 8. Run validation and record the red/green evidence in `progress.md`.

## RED/GREEN Evidence

Before implementation, record one failing assertion per behavior in
`progress.md` (command, failure message, and why it proves the behavior).
After implementation, record the same commands passing. Do not claim a test is
meaningful without a known red path.

## Validation Commands

Local (pure-Go packages):

```bash
gofmt -l internal/service/push/messagev2 internal/service/push
go test ./internal/service/push/messagev2 ./internal/service/push
```

Linux/CI (go-tdlib is unavailable on Windows):

```bash
go vet ./...
go test ./internal/...
```

Focused handler check when a Linux environment is available:

```bash
go test ./internal/app/handler/... -run 'TestV2Projection|TestPush_MixedEndpoints'
```

## Review Gates

- The diff contains no `http`/`https` allowlist, no per-field length limit, no
  truncation, and no URL fetch/resolve call.
- `tg://` and empty URLs survive projection and serialization.
- v1 payload bytes are unchanged.
- `schema_version` remains `2`.
- `messagev2` has no TDLib import.
- Documentation states that the URL is untrusted data.

## Rollback

Revert the task commit. The change is additive; no migration or data rewrite is
involved.
