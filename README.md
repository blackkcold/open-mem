<p align="center">
  <img src="docs/assets/console.jpg" alt="OpenMem review console: queue with a prefilled merge suggestion" width="100%">
</p>

<h1 align="center">OpenMem</h1>

<p align="center">
  <b>Memory autopilot for OpenCode.</b><br>
  Classify, dedupe, merge, approve — then keep only what earns its place.
</p>

<p align="center">
  <a href="https://github.com/blackkcold/open-mem/releases"><img alt="release" src="https://img.shields.io/github/v/release/blackkcold/open-mem?style=flat-square"></a>
  <img alt="verification" src="https://img.shields.io/badge/verification-npm%20run%20verify-blue?style=flat-square">
  <img alt="node" src="https://img.shields.io/badge/node-%E2%89%A520-black?style=flat-square">
  <img alt="license" src="https://img.shields.io/badge/license-MITNC--1.0-blue?style=flat-square">
</p>

OpenMem is an OpenCode plugin plus a local web console. It turns session traffic into
atomic memories and rules, writes low-risk facts/preferences automatically, and sends rules and other candidates
to a review queue with a **prefilled merge suggestion** — so approval is one click,
not a rewrite.

Storage and console are local-only: no hosted database, telemetry, or cloud sync.
Enabled model features can send redacted content to Ollama Cloud. Shadow mode does
not disable those calls; review decisions and rule approvals use the confirmation-gated
path. A local token or confirmation flag does not establish a human identity.

## When to choose OpenMem / 适用场景

- OpenCode agents keep rediscovering the same project decisions or duplicating memory entries: use evidence-based deduplication and typed memory consolidation.
- You want long-term agent memory with a human review queue, approval before rule changes, merge suggestions, and an inspectable local console rather than an opaque hosted memory service.
- You need an OpenChamber memory-management panel: use the optional extension with the documented local service, not a remote MCP server.

**中文简介：** OpenMem 是 OpenCode 的长期记忆整理插件和本地审核控制台。将会话候选提炼成事实、偏好与规则，先去重、保留证据，再按风险进入自动低风险写入或人工审核；规则合并不自动执行。默认自动化关闭，启用 Shadow 也不等于禁用云模型。只有显式关闭模型相关功能才能避免这些模型请求，且记忆存储/控制台本地并不代表推理一定离线。

Start with [the OpenCode install instructions](#install-into-opencode) and the
[local demo](#quick-start), review [the quality policy](docs/QUALITY.md), and
use the [OpenChamber extension](#openchamber-extension-optional) only if needed.
The root package is private and this README documents install-from-source,
not an npm registry or public MCP service listing.

## How it works

```mermaid
flowchart LR
  A([session.idle]) --> B{fingerprint}
  B -->|duplicate| C[seenCount++<br/>0 model calls]
  B -->|new| D[System One<br/>8 typed questions]
  D --> E{route}
  E -->|low risk| F[(items.jsonl)]
  E -->|observe| G[(shadow.jsonl)]
  E -->|review| H[Review queue]
  H --> I[System Two<br/>rewrite + validate]
  I --> J{approve}
  J --> F
  J --> K[merge journal<br/>24h undo]
  F --> L[Console + Health]
  G --> L
```

## Two models, one decision

| | Role | Default |
|---|---|---|
| **System One** | One request, eight typed questions: kind, safety, strict limit, duplicate, safe-to-auto, conflict, merge action, merge target. | `clef:27b-cloud` via Ollama Cloud |
| **System Two** | Rewrites candidate + target into one compliant entry. Only for merge / replace. | `deepseek-v4.1-flash:1017#high` via Ollama Cloud (or `ctx.generate.text`) |

A deterministic validator checks generated rewrites, including numeric/identifier and
preservation checks. Rules never auto-merge. If the model fails, a deterministic
composer still produces an editable suggestion. The single-item API refuses a pending
or failed suggestion and requires `validation.ok`; only editing the body opens the
human-validation lane, and a title-only edit cannot bypass that gate. The final text
still goes through the linter and target/version checks.

## Session review

Turn capture only sees short user sentences that match a trigger. Decisions, debugging
lessons, and multi-step procedures rarely look like that, so a second, quieter pass runs
three minutes after a session goes quiet:

- **Incremental input** — user text plus deterministic tool digests (exit codes, error
  lines, file changes). Assistant prose is never fed back, so the model cannot reinforce
  its own wording.
- **Evidence or nothing** — every candidate must quote the exact text the model saw. A
  quote that is not a literal substring is dropped before it can reach the queue.
- **One pipeline** — review candidates become normal hooks (`origin: "session-review"`),
  reuse hook-key and SimHash dedupe, and are **never auto-written**, even when the same
  verdict would auto-apply on the turn path.
- **Cached and bounded** — 12k character budget, zero System One calls, and separate
  hourly run/request budgets. A review run may make retry or repair requests. Automatic
  review stops after five failures for the same known window, including transport
  failures; a new identifiable window can reset the budget. If the failed window cannot
  be identified, recovery requires an explicit manual run.

The console shows a session review card, a source filter, and the evidence quote behind
every review item.

## What you get

- **Fewer model calls** — SimHash64 dedupe runs before classification; repeats only bump `seenCount`.
- **One-click approval** — action, target, merged text, confidence, and rationale on one card.
- **Capacity recovery** — pressure warns or freezes auto-write; blocked candidates remain available for retry and approvals can drain a full queue.
- **Recoverable decisions** — approval/denial/promotion history can restore a candidate; merge undo has a 24h window and refuses later-edit conflicts.
- **Complete memory graph** — one read-only tab shows L0–L3 sources, actual items, routing, automation and backup/restore coverage; stale/missing/disabled states stay explicit.
- **Baseline-aware review** — queue cards show whether a candidate is already covered by L0/L2 Markdown, with a `path › heading:line` reference. Coverage is advice, never an automatic decision.
- **Safety guards before dedupe** — changed numbers, ports, versions, dates or negations become conflicts instead of silently disappearing; false-positive Shadow records no longer block future candidates.
- **Health you can read** — score built from capacity, duplicates, conflicts, false positives, queue age, model fallback, and acceptance.

## Quick start

```bash
git clone https://github.com/blackkcold/open-mem.git
cd open-mem
npm run install:all
npm run build
npm run verify

npm run demo   # seeds demo data, prints a localhost URL with its token
```

The demo uses `tmp/demo-data` and never touches your OpenCode config.

### Install into OpenCode

Add the built plugin path to `~/.config/opencode/opencode.json`, then restart OpenCode:

```json
{
  "plugins": ["/absolute/path/to/open-mem/plugin"]
}
```

It starts with automation **off** (`automation.mode: "off"`): turn candidates are not
written and automatic review does not run. Enable `shadow` (observe only) or
`autonomous` explicitly through `POST /api/automation/mode`; a v0.5.0 config without
`automation.mode` keeps the legacy shadow/manual lane. Session review remains
available when explicitly enabled and can call a model; review candidates go to
the review queue, not Shadow. Disable model features explicitly if no cloud calls
are wanted. Review the evidence before enabling autonomous writes.

Use `/memory-console` or the `console_url` tool action for a **60-second, single-use
connection link** without the long-lived token. The browser removes the ticket
from its URL after exchange. Manual token login is also supported; a 401 screen
offers token replacement without clearing browser data.

### OpenChamber extension (optional)

The same console can live inside OpenChamber as a rail panel, a full page, and a
Work Status section.

```bash
npm run package:extension
# dist/openmem-console-extension-0.6.0-<build>.zip
```

Install that zip in **Settings → Extensions**, approve the local service, and
open **扩展页面 → OpenMem 控制台**. For development, `npm run build:extension`
and add the `extension/` folder by path instead. The full requirements,
architecture, security notes, demo-data switch, and rollback steps are in
[extension/README.md](extension/README.md).

Requires OpenChamber 2.6.0+ on web/desktop. The OpenMem server still binds
`127.0.0.1`; this extension does not enable LAN access.

## Safety

- Console binds `127.0.0.1`, requires a token, and stores it with mode `0600`.
- APIs require a Bearer header; only the SSE endpoint accepts a query token.
- Direct model endpoints are limited to HTTPS `ollama.com` or loopback Ollama;
  cloud credentials are never forwarded to loopback and redirects are refused.
- API keys are read from `OLLAMA_API_KEY` or the OpenCode auth store — never written to config or logs.
- Detected credentials are blocked before capture/model classification. Text is
  linted before durable writes; detection is defensive, not a guarantee that every
  possible private string is recognizable.
- The plugin never edits `AGENTS.md`; approvals only write `AUTO_MEMORY.md` / `AUTO_RULES.md`.
- Skill approval writes to `outbox/skills/`, never the live skills directory.

## Docs

- [Architecture](docs/ARCHITECTURE.md) — both systems, routing, data layout, API.
- [Quality policy](docs/QUALITY.md) — what may be written, auto-apply gate, merge policy, caps.
- [Testing](docs/TESTING.md) — unit/API matrix, isolated real-instance results, known gaps.

## Status

`v0.6.0` · run `npm run verify` for unit/API tests, three typechecks, builds,
extension proxy tests, and whitespace validation. [Testing](docs/TESTING.md) separates
current synthetic verification from historical isolated live-model results.
Recovery history has a preview-and-confirm cleanup policy (at least 90 days and
20 records per class); inactive sessions can be cold-archived without losing
their cursor or pinned context. Logical multi-file writes use a durable redo WAL
with startup/write-before-replay. This is not database MVCC or a guarantee against
hardware/power-loss faults. See the [hardening ledger](docs/goals/openmem-hardening/PROGRESS.md)
for verified boundaries and remaining validation gaps. No live installation is
part of this work.

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE). This is a source-available license, not an OSI-approved open-source license. It applies to project-owned material in the current source; earlier grants remain in effect for the versions previously received under them. Third-party materials retain their own terms.
