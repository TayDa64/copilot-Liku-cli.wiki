# Liku — Ambient Intelligence OS

> **Source of Truth map.** This page summarizes what Liku *is* today. The
> canonical, always-current phase clock lives in the repo at
> [PROJECT_STATUS.md](https://github.com/TayDa64/copilot-Liku-cli/blob/main/PROJECT_STATUS.md).

Liku is a CommonJS Node/Electron CLI runtime — an ambient-intelligence layer for
the desktop. You can run it headless (`liku chat`) or as an Electron overlay
(`liku start`).

## Three product pillars

1. **Cognitive Substrate** — `SystemContextManager`, Agentic Memory (A-MEM), the
   semantic skill router, RLVR telemetry/reflection, and the dynamic-tool
   sandbox. Default context fragment size is **262 BPE**.
2. **Multi-Agent Intelligence** — a Supervisor plus worker roles; the peripheral
   monitor → alert → task flow; fairness and self-heal ticks.
3. **Peripheral Abstraction Layer (PAL)** — mock + MQTT + Serial + BLE + Zigbee +
   ROS2 + Matter foundations; pairing; the device-capability profile; power /
   forecast / anomaly signals; cluster leases (Phases 25–40).

The overlay / UIA inspect surface is a **coordinate grid** for targeting and
inspection — not a fourth pillar and not a perception runtime.

## Four engineering fabrics

| Fabric | Phases | What it is |
| --- | --- | --- |
| **Agent** | existing `src/main/agents` | roles, handoff, task contracts, PAL tasks |
| **Inference** | 41–45 | OpenAI-compatible providers, `/route`, budget, telemetry, TaskContract, escalation |
| **Execution** | 46–47 | in-process fabric + declared-independence scheduler |
| **Transport** | 48–51 | interface + bench + loopback lab + advisory policy table |

## Current clock

- HEAD **Phase 51** (`8e495e4`), package **0.0.16**.
- The fabric clock is **stopped** after Phase 51. The next slice is human-gated —
  there is **no Phase 52 by inertia**.
- All Inference / Execution / Transport flags default **OFF**.

## Repo source-of-truth files

- [PROJECT_STATUS.md](https://github.com/TayDa64/copilot-Liku-cli/blob/main/PROJECT_STATUS.md) — the living phase clock.
- [ARCHITECTURE.md](https://github.com/TayDa64/copilot-Liku-cli/blob/main/ARCHITECTURE.md) — long-form architecture (canonical).
- [CONFIGURATION.md](https://github.com/TayDa64/copilot-Liku-cli/blob/main/CONFIGURATION.md) — flags.
- [changelog.md](https://github.com/TayDa64/copilot-Liku-cli/blob/main/changelog.md) — release history.

## Wiki pages

- [[Architecture]] — pillars + fabrics + transport neutrality.
- [[Phase-Clock]] — phase table 40–51 with SHAs.
- [[Configuration-Flags]] — inference / execution / transport flags (all OFF).
- [[Safety-Invariants]] — the rails that never move.
- [[Historical-Docs]] — index of banner-marked historical files.
