# Progress: Preserve text_link URL in webhook v2

Base commit: 25a23c812f7a15fd04407ae34a9769d16107d270.

## Environment note

Windows checkout: go-tdlib is cgo-only and does not compile here
(.trellis/spec/backend/telegram-tdlib-guidelines.md). The handler package
(`internal/app/handler`) compiles and runs only on Linux/CI. Serializer and
delivery tests ran locally; handler tests are pending CI.

## RED evidence (before implementation)

Command:

```bash
go test ./internal/service/push/messagev2
```

Model/serializer not yet changed; new tests only. Output (rtk-condensed):
`26 passed, 6 failed in 1 packages` — the two new URL tests and their
relevant subtests, all existing tests still green.

Per behavior (verbatim failures):

- **`url` emitted for a text-url entity** —
  `TestMarshalNotification_EntityURLFact/text-url_emits_url_verbatim`:
  `"…entities\":[{\"length\":3,\"offset\":0,\"type\":\"textEntityTypeTextUrl\"}]…\" does not contain \"\"url\":\"https://example.com/a\"\"`
  → the renderer omitted the `url` key; proves the test binds to emission.
- **`"url": ""` emitted for an empty text-url target** —
  `TestMarshalNotification_EntityURLFact/empty_text-url_target_stays_present`:
  same rendered object `does not contain "\"url\":\"\""`
  → empty target was dropped; proves the present-but-empty fact binds.
- **URL on a non-text-url entity rejected** —
  `TestMarshalNotification_EntityURLValidation/url_on_non-text-url_entity`:
  `Expected error with "messagev2: invalid notification" in chain but got nil.`
  → pre-fact validation accepted the malformed shape; proves the rejection
  rule binds.
- **text-url without URL rejected** —
  `TestMarshalNotification_EntityURLValidation/text-url_without_url`:
  `Expected error with "messagev2: invalid notification" in chain but got nil.`
  → proves the symmetric rule binds.
- (`other_entity_omits_url` and `empty_url_on_text-url_passes` were green
  pre-change: omission is the old default and empty passed vacuously. Their
  regression value is the post-change pin, re-proven by mutation below.)

Handler projection tests (`internal/app/handler/projection_v2_test.go`) could
not be run red locally — the package does not compile on Windows. Their red
path is structural: the pre-fact `v2FormattedTextFor` constructed
`messagev2.Entity{Offset, Length, Type}` only, so every
`require.NotNil(t, ents[0].URL)` / `require.Equal(t, url, *ents[0].URL)`
assertion fails on the nil zero value. CI is the oracle for these.

## GREEN evidence (after implementation)

Commands (implement.md validation set, local subset):

```bash
gofmt -l internal/service/push/messagev2 internal/service/push internal/app/handler
# (no output)
go test ./internal/service/push/messagev2 ./internal/service/push
# Go test: 78 passed in 2 packages
go test ./internal/service/push/... -count=1
# Go test: 78 passed in 3 packages
go vet ./internal/service/push/...
# (no output)
```

All subtests pass:
`TestMarshalNotification_EntityURLFact/{text-url_emits_url_verbatim, empty_text-url_target_stays_present, other_entity_omits_url}`,
`TestMarshalNotification_EntityURLValidation/{url_on_non-text-url_entity, text-url_without_url, empty_url_on_text-url_passes}`,
`TestWebhookSink_TextLinkURLV2OnlyV1Unchanged`.

## Mutation proof for the delivery regression (F2)

Temporarily changed `Entity.marshal` to skip the `url` branch
(`if false && e.URL != nil`) with the delivery test in place:

```
--- FAIL: TestWebhookSink_TextLinkURLV2OnlyV1Unchanged (0.00s)
Error: …does not contain "\"url\":\"https://example.com/a\""
```

Restored the branch; suite green again (78 passed). This proves the v2 body
assertion watches the serializer, and the frozen v1 byte assertion
(`wantV1Body`) watches the v1 envelope simultaneously.

## Pending CI (cannot run on Windows)

```bash
go vet ./...
go test ./internal/...
go test ./internal/app/handler/... -run 'TestV2Projection|TestPush_MixedEndpoints'
```

Handler code and tests were self-reviewed statically: field names
(`client.TextEntityTypeTextUrl{Url}`, `client.TextEntityTypeUrl{}`,
`client.TextEntity{Offset, Length, Type}`), interface methods
(`TextEntityTypeType()` returns `TypeTextEntityTypeTextUrl` /
`TypeTextEntityTypeUrl`), and imports verified against the go-tdlib v0.7.6
module cache (`client/type.go:26729`, `:26377`, `:3598`, `:26751`, `:26397`).

## Closeout (2026-12-09)

- Pushed branch `feat/webhook-v2-text-link-url` (feature commit `209cbf6`,
  then `42738d3` CI evidence and `371ed71` PR record).
- `ci-test` run 48294330913 (workflow_dispatch): **success**, cold TDLib build.
- PR #17 opened against `main`; PR-triggered `ci-test` run 48318543132 on
  `371ed71`: **success** (`go vet ./...`, `go test ./internal/...`,
  progressive download proof).
- PR #17 squash-merged as `39329a3`; post-merge `main` run 48338920552 on
  `39329a3`: **success**.
- Task closed as completed and archived. v1 behavior remains byte-identical;
  no other delivery-layer or media behavior changed.
