# Phase Clock

> Canonical clock: repo
> [PROJECT_STATUS.md](https://github.com/TayDa64/copilot-Liku-cli/blob/main/PROJECT_STATUS.md).
> This page mirrors it. HEAD `8e495e4`, package `0.0.16`, snapshot 8 September 2026.

| Phase | Commit | What landed |
| --- | --- | --- |
| 40 | `2794d012` | PAL / forecast close-out |
| 41 | PR #29 `5754dfac` + `268e2614` | Cerebras + xAI OpenAI-compatible providers |
| 42 | `e0953e6` | `routing.js`, `/route`, `LIKU_INFERENCE_FABRIC` |
| 43 | `dc713aa` | Budget + `~/.liku/inference/inference.jsonl` + `liku analytics inference` |
| 44 | `0d93c14` | TaskContract + compressed worker reports |
| 45 | `22c5388` | Escalation ladder + independent verifier |
| 46 | `03925b6` | In-process Execution Fabric |
| 47 | `3a48f54` | Parallel scheduler (declared independence only) |
| 48 | `ac9d919` | Transport interface: `inprocess` + `https-provider`; reserved kinds fail closed |
| 49 | PR #30 `7c8bc899` | Transport bench (`LIKU_TRANSPORT_BENCH`). Bench kinds ≠ production kinds |
| 50 | PR #31 `0d871af0` | QUIC lab loopback stand-in (`LIKU_QUIC_WORKER_LAB`) |
| 51 | PR #32 `8e495e4e` | Advisory transport policy table (`LIKU_TRANSPORT_POLICY` / `_APPLY`) |

## Residual: Supervisor APPLY pin

A `_maybeRecommendTransport` hook inside `_executePlanViaScheduler` is *designed*
but **not wired on `main`**. The coding-path scheduler still calls
`TransportManager.select({ kind: 'inprocess' })` directly, and
`transport-policy.recommendTransport()` is advisory-only. Treat the pin as
optional future work, not as shipped.

## Human gate

The fabric clock is **stopped** after Phase 51. Any next slice (wiring the APPLY
pin, a real out-of-process execution or QUIC/HTTP-3 plenum, or resuming
PAL/overlay/TradingView backlogs) is human-gated. **There is no Phase 52 by
inertia.**
