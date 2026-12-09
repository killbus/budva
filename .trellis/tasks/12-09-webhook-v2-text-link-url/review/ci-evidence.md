# CI Evidence: webhook v2 text_link URL

## Run

- Workflow: `ci-test` (`.github/workflows/ci-test.yml`)
- Run: https://github.com/killbus/budva/actions/runs/48294330913
- Trigger: `workflow_dispatch` on `feat/webhook-v2-text-link-url`
  (the workflow only auto-runs on `main` pushes and PRs targeting `main`)
- Head commit: `209cbf6` — `feat(push): preserve text_link URL in webhook v2 (12-09)`
- Started 2026-12-09 19:44 CST, finished 20:12 CST (~28 min, cold TDLib build)
- Result: **completed / success** (`test` job: success)

## What this unblocks

The Windows checkout cannot compile `go-tdlib` (cgo-only), so the local gate
could only cover `internal/service/push/...`. This Linux run is the oracle for
the spec-mandated full validation:

- `go vet ./...`
- `go test ./internal/...` (includes `internal/app/handler` projection tests
  added by this task: `TestV2Projection*`, `TestPush_MixedEndpoints`)
- the progressive download red-green proof script

## Local gate already green (Windows)

- `gofmt -l internal/service/push/messagev2 internal/service/push internal/app/handler` — clean
- `go test ./internal/service/push/messagev2 ./internal/service/push -count=1` — 78 passed
- `go vet ./internal/service/push/...` — clean

## Follow-up

Nothing outstanding on the code. Remaining decisions are release-process
ones: whether to open a PR against `main` and whether to run the Trellis
finish-work/closeout flow. Nothing was merged or published.
