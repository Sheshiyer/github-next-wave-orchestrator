<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,3&height=220&text=GitHub%20Next%20Wave&fontSize=48&fontAlignY=38&desc=Orchestrate%20any%20repo%20from%20current%20state%20to%20next%20shipped%20batch&descAlignY=58&fontColor=ffffff" width="100%" />

</div>

<div align="center">

[![License](https://img.shields.io/github/license/Sheshiyer/github-next-wave-orchestrator?style=flat&color=blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Sheshiyer/github-next-wave-orchestrator?style=flat&logo=github)](https://github.com/Sheshiyer/github-next-wave-orchestrator/stargazers)
[![Issues](https://img.shields.io/github/issues/Sheshiyer/github-next-wave-orchestrator?style=flat)](https://github.com/Sheshiyer/github-next-wave-orchestrator/issues)
[![Last Commit](https://img.shields.io/github/last-commit/Sheshiyer/github-next-wave-orchestrator?style=flat)](https://github.com/Sheshiyer/github-next-wave-orchestrator/commits/main)

**An AI agent skill for GitHub delivery orchestration.**
Drop it in your agent runtime, point it at any repo, and get a grounded status report and an executable next-wave plan — in one command.

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## What it does

Most AI coding agents answer "what should I do?" with a guess. This skill answers with evidence — it scans open issues, blocked PRs, CI health, and commit velocity, then produces a ranked, parallelizable batch of work your agents can actually execute.

Two outputs, always: a **Status Report** (current reality) and a **Next Wave Plan** (highest-impact executable batch).

**Copilot-aware:** each wave item is tagged with a worker lane — `human` or `copilot-swe-agent[bot]`. For eligible items, dispatch is a one-label operation; the target repo's bootstrap workflow does the rest. See [Copilot-aware dispatch](#copilot-aware-dispatch) below.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Evidence-based scan
No hallucinated repo state. Every conclusion is anchored to observable data: issues, PRs, CI runs, commit timestamps.

</td>
<td width="50%" valign="top">

### 🚦 Deterministic readiness score
Green / Yellow / Red with concrete thresholds — not a vague "looks healthy". Agents and humans read it the same way.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ 5-tier priority ranking
Unblocking work first, CI fixes second, high-impact reversible third. No arbitrary ordering.

</td>
<td width="50%" valign="top">

### 🤝 Parallel-dispatch ready
Independent tasks are flagged for concurrent execution. Dependent tasks get explicit ordering and checkpoints.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ Safe by default
Never closes issues or merges PRs without explicit approval. Incomplete evidence is surfaced, not hidden.

</td>
<td width="50%" valign="top">

### 🔁 Empty-repo aware
Zero issues and zero PRs? The skill skips to proposing seed work derived from the codebase itself.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Copilot-aware dispatch
Eligible wave items route to `copilot-swe-agent[bot]` via a single `agent-ready` label. Target-repo bootstrap files ship in [`templates/.github/`](templates/.github/).

</td>
<td width="50%" valign="top">

### 🔒 Secrets-aware
The bot-assignment PAT is referenced only by name (`COPILOT_ASSIGN_PAT`), never by value. `agent-blocked` opts any issue out of automated dispatch.

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Quick Start

**Requirements:** An AI agent runtime that supports skill files (Claude Code, Codex, OpenClaw, or compatible).

```bash
# Clone into your skills directory
git clone https://github.com/Sheshiyer/github-next-wave-orchestrator.git ~/.your-agent/skills/github-next-wave-orchestrator
```

Then invoke from your agent session:

```
Use the github-next-wave-orchestrator skill on Sheshiyer/my-repo
```

Or with explicit inputs:

```
Run the next wave on owner/repo for the last 14 days, focused on reliability.
```

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `repo` | ✅ | — | `owner/repo` on GitHub |
| `branch` | ❌ | `main` | Branch strategy context |
| `horizon` | ❌ | 14 days | Lookback window for activity |
| `focus` | ❌ | balanced | `bugfixes`, `roadmap`, `reliability`, `debt`, `launch` |

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## How it works

The skill runs a five-phase protocol on every invocation:

```mermaid
graph TD
    A["🔍 Phase 1\nRepo Reality Scan"] --> B["📊 Phase 2\nStatus Synthesis"]
    B --> C["🗺️ Phase 3\nNext Wave Design"]
    C --> D{"Execute?"}
    D -->|"yes"| E["⚡ Phase 4\nParallel Dispatch"]
    D -->|"plan only"| F["📋 Output Plan"]
    E --> G["✅ Phase 5\nReview Checkpoint"]
    G --> F

    style A fill:#1e3a5f,color:#fff
    style B fill:#1e3a5f,color:#fff
    style C fill:#1e3a5f,color:#fff
    style D fill:#2c5282,color:#fff
    style E fill:#1e3a5f,color:#fff
    style G fill:#1e3a5f,color:#fff
    style F fill:#276749,color:#fff
```

### Phase 1 — Repo Reality Scan

Collects ground-truth signals without guessing:

- Open/closed issues with label and age distribution
- PRs by state: open, blocked, stale, mergeable
- CI / check-run health on every active PR
- Commit velocity and last-activity timestamps
- Dependency and risk signals from issue text

> If the repo has zero open issues and zero open PRs, the scan skips straight to Phase 3 and proposes seed work from the codebase (missing tests, stale deps, undocumented APIs).

### Phase 2 — Status Synthesis

Produces a **Status Report** with four sections:

| Section | What it contains |
|---|---|
| Repo Pulse | Throughput and momentum — commits/week, PR cycle time |
| Issue Landscape | Issues grouped by severity, theme, owner, and staleness |
| Delivery Risks | Blockers, missing ownership, CI instability |
| Readiness Score | Green / Yellow / Red — see criteria below |

**Readiness Score thresholds:**

| Score | Criteria |
|---|---|
| 🟢 Green | No blocking PRs, CI passing, <3 P0 issues, commits in last 7 days |
| 🟡 Yellow | Any one of: CI flaky, 1–2 blocking PRs, 3–6 P0 issues, stale >14 days |
| 🔴 Red | CI broken, merge queue blocked, >6 P0 issues, or no commits in >14 days |

### Phase 3 — Next Wave Design

Selects 3–7 tasks using a fixed priority ranking:

1. Unblocks other work (dependency chains)
2. Fixes broken CI or a P0 bug
3. High impact, reversible — safe to ship fast
4. High impact, irreversible — needs review gate
5. Low impact — defer unless trivial

Each task in the plan specifies: priority, rationale, agent lane, execution type (parallel or sequential), done criteria, and verification steps.

### Phase 4 — Parallel Dispatch *(execution mode only)*

Independent tasks are dispatched concurrently. Dependent tasks run sequentially with explicit checkpoints. Every agent receives a focused prompt — one domain, full context, specific output contract.

### Phase 5 — Review Checkpoint

After each batch:
- Completed items with verification evidence (including worker lane)
- Copilot PR numbers and their state (draft / ready / merged) if any
- Remaining risks
- Recommended next batch
- Ends with: **"Ready for feedback."**

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Copilot-aware dispatch

Each task in the Next Wave is assigned to one of two **worker lanes**:

| Lane | When it's picked |
|---|---|
| `human` | Touches secrets or infra, needs architectural judgment, or the target repo is not Copilot-bootstrapped |
| `copilot-swe-agent[bot]` | Well-scoped issue (Goal + Acceptance criteria + Files of interest), scope fits one branch / one PR, and target repo passes preflight |

**Dispatch is label-based.** Applying `agent-ready` to an eligible issue in a bootstrapped repo triggers a workflow that assigns `copilot-swe-agent[bot]`. The orchestrator never assigns the bot directly — the default `GITHUB_TOKEN` cannot; only a PAT stored in the target repo as `COPILOT_ASSIGN_PAT` can.

### One-time per-repo bootstrap

Copy the six files under [`templates/.github/`](templates/.github/) into the target repo and follow [`templates/README.md`](templates/README.md). The bundle includes:

- `copilot-instructions.md` — repo-wide agent guidance
- `instructions/tests.instructions.md` — no-skip / no-only rule for tests
- `workflows/copilot-setup-steps.yml` — preinstall deps in the agent VM
- `workflows/copilot-agent-dispatch.yml` — label → assign workflow
- `actions/assign-copilot/action.yml` — composite action wrapping the GraphQL calls
- `ISSUE_TEMPLATE/agent-ready-task.md` — issue body contract

### Pinned constants

| Constant | Value |
|---|---|
| Bot login | `copilot-swe-agent[bot]` |
| Opt-in label | `agent-ready` |
| Opt-out label | `agent-blocked` |
| PAT secret name | `COPILOT_ASSIGN_PAT` |
| Setup-workflow job name | `copilot-setup-steps` |

> For org-owned repos, admin must first enable **Settings → Copilot → Policies → Copilot coding agent** and opt in the target repo. Full preflight steps in [`templates/README.md`](templates/README.md).

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Output format

Every invocation produces three sections:

```
### 1) Status Report
  - Scope and assumptions
  - Repo Pulse
  - Issue Landscape
  - Active PR & CI Health
  - Top Risks / Blockers
  - Readiness Score

### 2) Next Wave
  For each task:
  - Priority tier
  - Why now
  - Worker lane: human or copilot-swe-agent[bot]
  - Owner / agent lane (sub-role within the worker lane)
  - Execution type: Parallel or Sequential
  - Done criteria
  - Verification steps
  - Dispatch action

  Followed by a Dispatch Readiness line:
  Dispatch: X human · Y copilot · Z blocked

### 3) Execution Log (if executed)
  - What ran (per lane)
  - What passed / failed
  - Copilot draft-PR numbers (if any)
  - Follow-ups
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Skill health

| Category | Status | Score |
|:---------|:------:|------:|
| Protocol coverage | ████████████████████ | 100% |
| Edge case handling | ████████████████████ | 100% |
| Guardrail completeness | ████████████████████ | 100% |
| Output determinism | ████████████████░░░░ | 80% |
| Sub-skill fallbacks | ████████████████████ | 100% |

> **Overall: 96%** — Production ready

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Sub-skill dependencies

This skill activates three supporting skills in order. Each has a documented fallback if unavailable:

| Skill | Role | Fallback |
|---|---|---|
| `using-superpowers` | Meta-skill gating | Proceed, log it |
| `executing-plans` | Batch and checkpoint discipline | Required — no fallback |
| `dispatching-parallel-agents` | Concurrent task execution | Execute sequentially, note ordering |

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Guardrails

- Never fabricate repository state
- Never close issues or merge PRs without explicit user approval
- Surface incomplete evidence — never hide it
- Prefer minimal-blast-radius solutions
- Never mark done without verification evidence

**Copilot-specific:**

- Never attempt direct bot assignment from the skill's session — `GITHUB_TOKEN` returns 422. Dispatch by label only.
- Never auto-approve a Copilot PR — issue creator cannot be the final approver.
- Refuse the `copilot` lane when body lacks Acceptance criteria, scope exceeds one PR, or `agent-blocked` is present.
- Never paste PATs into issues, comments, or logs. Reference `COPILOT_ASSIGN_PAT` only by name.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3&height=2" width="100%" />

## Contributing

Issues and PRs welcome. The skill was hardened through an autoresearch keep-or-discard loop — contributions should follow the same principle: one targeted change, clear rationale, measurable improvement.

See [SKILL.md](SKILL.md) for the full protocol spec.

## License

MIT — see [LICENSE](LICENSE).

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,3&height=100&section=footer" width="100%" />

**Built with [autoresearch](https://github.com/karpathy/autoresearch) methodology — iterated, not templated.**

[GitHub](https://github.com/Sheshiyer/github-next-wave-orchestrator) · [Issues](https://github.com/Sheshiyer/github-next-wave-orchestrator/issues)

</div>
