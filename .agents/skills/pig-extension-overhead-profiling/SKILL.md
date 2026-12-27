---
name: "pig-extension-overhead-profiling"
description: "Profile and optimize pig (~/git/pi-in-go) extension-host overhead: state-push hot path, e2e benchmark methodology, and the strict test-suite environment recipe (LC_ALL=C, TMPDIR=/tmp, GOTOOLCHAIN=go1.27.2, API-key stripping)"
version: 1
created: "2026-10-11"
updated: "2026-10-11"
---
## When to Use
Use when working on PiG performance (extension state pushes, event dispatch), running the full test suite locally, benchmarking pig against pi, or adding inproc-runner methods that must pass upstream parity tests.

## Procedure
1. Test suite: /tmp/pigtest-run.sh <log> — env -u NO_COLOR -u <every *_KEY/*_TOKEN/*_SECRET> LC_ALL=C LANG=C TMPDIR=/tmp PATH=$HOME/.local/bin:$PATH GOTOOLCHAIN=go1.27.2 make test. Green = 161 ok / 0 FAIL; single tmp-leak assert under load = flake, rerun package serially.
2. Benchmark: interleaved A/B (base,opt,base,opt) of `pig -p --mode json --no-context-files --model zai-coding/glm-5.3 --thinking medium --session-dir <d> "Read F1..F5 parallel, summarize"`; LLM variance ±30s dominates — never single-run; verify assistant message_end content non-empty (PONG smoke false-positives).
3. Instrument if needed: temporary PIG_PROFILE_DISPATCH env-gated io.Writer in host.go/event_bus.go logging PUSHSTATE/EVENTDISPATCH/BUSDSPATCH dur= lines; strip before final.
4. Hot-path facts (measured 2026-01): per-tool-call pushStateTo → Snapshot (~10ms getter marshals) + marshal + write; AllTools=830KB avg, 90% byte-identical adjacent pushes; fix = tool-registry versioning + ui_bridge marshal cache + connStatePushCache partial/skip push; bus (events.dispatch) never fires on the standard 26-ext stack — #112 §3 batching is conformance, not perf, there.
5. Rebuild after runtime-node .mjs edits: cd coding/extension/host/subprocess && go run ./internal/noderuntimegen; go build -o /tmp/pig-final ./cmd/pig.

## Pitfalls
- German locale (de_DE.UTF-8) breaks TestExample17CodingTools — it asserts English `cat` stderr 'No such file'. Always LC_ALL=C LANG=C for the suite; failure reproduces on pristine baseline too.
- ~1 load flake per full run (varies: tmp-leak assert, coordinator tests). Rerun the failing package serially before judging red.
- runtime-node.zip is go:embed'd — after editing runtime-node/*.mjs, rebuild: cd coding/extension/host/subprocess && go run ./internal/noderuntimegen, then rebuild binary AND regen digest (runtime_node_digest_generated.go), or the archive test fails / old runtime silently runs.
- Inproc runner methods need entries in test/upstream-parity/runner_method_parity_test.go pigOnlyRunnerMethods allowlist or parity test fails.
- RTM key is RTM_API_TOKEN not RTM_API_KEY — use generic $(env | grep -oE '^[A-Z_0-9]*(KEY|TOKEN|SECRET)[A-Z_0-9]*=' | sed 's/=$//') to catch all; hand-typed -u lists leak real providers into model-registry cycle tests.

## Verification
1. grep -rn 'PIG_PROFILE_DISPATCH|profileDispatchOutput|BUSDSPATCH|PUSHDETAIL' --include='*.go' . → 0 hits
2. Full suite via pigtest-run.sh: 161 ok / 0 FAIL
3. A/B benchmark delta reproduced across ≥2 interleaved rounds with valid assistant output