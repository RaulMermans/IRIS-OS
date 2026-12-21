<div align="center">

# IRIS OS

**A personal AI operating system for attention, reasoning and governed execution.**

IRIS brings personal and work context into one evidence-aware workspace. It prioritizes attention, answers questions, coordinates specialist agents and prepares governed actions. Local inference, explicit permissions, durable state and independent verification form the system's execution boundary.

![Status: public architecture edition](https://img.shields.io/badge/status-public%20architecture%20edition-555) ![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey) ![Code: MIT](https://img.shields.io/badge/code-MIT-lightgrey) ![Private system: bounded desktop pilot](https://img.shields.io/badge/private%20system-bounded%20desktop%20pilot-2f6f4f)

![Agent Galaxy — IRIS delegating from the research agent to the analyst](screenshots/galaxy-delegation.png)

<sub>The Agent Galaxy: IRIS is the central body, and each specialist agent is a star. Here the research agent hands evidence to the analyst. All data in these screenshots is synthetic.</sub>

</div>

---

> **Public architecture edition — updated 21 December 2026.** This is the public architecture and engineering showcase of IRIS OS. The full system lives in a private monorepo, with personal integrations, production policies and private data. This edition documents how the system is designed and why, through re-authored docs, illustrative TypeScript contracts and fully synthetic examples. [More below](#public-repository-scope).

## Current engineering status

**20 December 2026 — bounded private desktop pilot; overall V0.1 qualification remains partial.**

| Capability | Current evidence |
| --- | --- |
| Conversational workspace | Authenticated local desktop pilot; evidence-linked answers, persistent conversations and scoped context. |
| Personal connectors | Signed-in read-only email and calendar queries exercised against authorized sources. Retrieved evidence is cited; external mutations remain disabled. |
| Connection governance | Searchable connections catalogue, reconnect flows and effective access inspection; provider permissions and agent grants are enforced separately. |
| POLARIS skills | Bounded procedures for email, calendar, briefing and research; skill selection, execution and validation are tracked separately. |
| Local intelligence | Chat and embedding integration with [HALO Control](https://github.com/RaulMermans/AMD-HALO-Control) exercised. Independent live intelligence and full connector-suite qualification remain open. |
| Latest qualification | The latest full live email/calendar test suites did not qualify because local inference admission refused requests. Subsequent source-level retrieval and answer-validation fixes are not yet installed in the recorded pilot. |

These are developer-maintained, scoped observations, not independent evaluation or a claim of general autonomy. The public edition does not expose private source code, actual connector data or operational configuration.

## Why it exists

Knowledge work arrives through too many channels: meetings, threads, commitments, half-finished projects, people waiting on you. Most "AI assistants" answer this by acting more. IRIS takes the opposite position:

- **Attention is the scarce resource.** The system's first job is to decide what matters and explain why, with evidence. Doing things comes second.
- **Autonomy is earned, not assumed.** Agents propose. A deterministic policy decides what may run automatically, what needs a human, and what is never allowed.
- **Every claim and every action is traceable.** No priority without evidence, no "done" without verification, and no agent activity that isn't observable.

The design rule behind all three: *build the deterministic, permissioned, traced substrate first, and let model reasoning operate strictly inside it.*

## Architecture at a glance

```mermaid
flowchart LR
  subgraph Sources["Context sources"]
    CAL[Calendar]
    GM[Gmail]
    TK[Tasks]
    PJ[Projects]
    RL[Relationships]
    MEM[(Memory)]
  end

  subgraph Attention["Attention"]
    COL[Collect & privacy-filter] --> DED[Deduplicate] --> SCO[Evidence-backed scoring] --> SYN[Bounded synthesis] --> VAL[Validate]
  end

  subgraph Exec["Executive layer"]
    EP[Executive Policy<br/>priority · autonomy · risk · notification] --> Q[[Durable P0–P3 queue]] --> SUP[POLARIS Supervisor]
  end

  Sources --> COL
  VAL --> EP
  SUP --> TEAM[Agent team<br/>runtime skills · GPA checks]
  TEAM -->|proposes| GOV{Governed action policy}
  SUP -->|proposes| GOV
  GOV -->|automatic| EXE[Execute]
  GOV -->|needs human| DEC[Decision request<br/>Today · Slack] -->|signed approval| EXE
  GOV -->|never| BLK[Blocked]
  EXE --> VER[Verify] --> REC[Retry · reconcile · roll back · escalate]
  VER --> EPI[(Episodic memory)]

  TEAM -. trace events .-> OBS[Observability & Agent Galaxy]
  EXE -. trace events .-> OBS
  OBS --> EVAL[Evaluation · Shadow Mode]
  EVAL --> LC[Learning candidates<br/>human review]
```

One authoritative router sits in front of every capability. One attention engine feeds both the Today view and the Morning Brief. One executive policy decides priority and autonomy, and one action pipeline governs every consequential side effect. IRIS avoids parallel "second paths" on purpose. → [docs/architecture.md](docs/architecture.md)

## Key engineering concepts

| Concept | What it means in IRIS |
| --- | --- |
| **Evidence-required attention** | An attention item cannot exist without at least one reference to a real source record. Raw email bodies and notes never cross the wire contract. |
| **Deterministic before generative** | Collection, filtering, dedup and baseline scoring are pure and testable. A model only groups, explains and orders a *pre-qualified* set, and its output is validated. |
| **P0–P3 prioritization** | Four bands, from "act now" to "background". A band reflects importance, urgency, confidence, risk, autonomy and notification relevance. The queue is durable and leased, so priority survives restarts. |
| **Executive Policy** | A pure function decides relevance, priority, autonomy and notification from evidence. Autonomy is computed independently of priority, and no model can change it. |
| **Goal / Plan / Action evaluation** | A verifier checks a result is truthful; GPA checks it achieves the task. Verdicts drive bounded retry, reassignment, replanning or escalation. |
| **Shadow Mode** | The real policy, Supervisor, skills and evaluators run counterfactually, fenced from every side effect, to measure decisions before they ship. |
| **Propose ≠ authorize** | Agents can only produce an action *proposal*. Nothing lets an actor authorize itself. |
| **Autonomy ladder** | Each action type is registered once at a fixed autonomy level, from read-only to destructive. Model reasoning can't raise or lower it at runtime. |
| **Execution ≠ verification** | "The API returned 200" is not "it worked". Verification is a separate fact with its own status. |
| **Fail closed** | Unknown action types, stale context, expired approvals and ambiguous writes stop the action. IRIS never guesses. |
| **Durable & resumable** | Work survives crashes and restarts without duplicating consequential effects. |
| **Observable by construction** | Workflows, agents and actions all emit one trace-event shape, so one inspector understands all of them. |

## Attention: P0–P3

![Today view: priority queue, approval request and recent execution/recovery (synthetic recreation)](screenshots/today-attention.png)

<sub>Recreated with synthetic data for this public edition. It shows the attention, approval and recovery concepts in one view.</sub>

| Band | Meaning | Typical surface |
| --- | --- | --- |
| **P0** | Needs action now; cost of delay is high | Interrupts; top of brief |
| **P1** | Should be handled today | Morning Brief top priorities |
| **P2** | Worth doing this week; schedule it | Today list |
| **P3** | Background awareness | Collapsed, never notifies |

A band is a judgment over several factors: **importance, urgency, confidence, risk, autonomy, and notification relevance**. The brief is deliberately capped, so IRIS surfaces a short, defensible list instead of an inbox. → [docs/attention-system.md](docs/attention-system.md)

## Memory

Four kinds of memory, each with its own lifecycle and trust level:

- **Working / task memory**: bounded context for the current run, assembled fresh and discarded afterwards.
- **Episodic memory**: what happened, when, with what outcome, from verified run and action history.
- **Semantic memory**: curated, durable knowledge about people, projects and preferences.
- **Procedural memory**: versioned, verified procedures that agents may select, but that never widen their permissions.

Every record carries **scope, provenance, timestamps and confidence**. Long-term memory is written through *proposals* that a human reviews. Memory alone can never make something urgent, and it never authorizes anything. Run state, checkpoints and artifacts are kept separate from memory. → [docs/memory-system.md](docs/memory-system.md)

## Execution and recovery

```
prepare → execute → verify → retry (if safe) → roll back (if possible) → escalate (when required)
```

Actions are classified along two axes, **reversible vs irreversible** and **automatic vs approval-required**. Irreversible and external actions default to human approval. Destructive actions have no approval path at all in the current phase. Every failure class maps to one explicit strategy (retry, defer, reconcile, fail closed, resume, escalate) instead of a generic "retry everything". → [docs/recovery-model.md](docs/recovery-model.md)

## Human oversight

Connection access is separate from action approval: the private pilot exposes effective access across provider permissions, account policy, specialist grants and gateway enforcement. A connection being present does not imply that every agent may use it.

<img src="screenshots/galaxy-waiting-for-approval.png" alt="Approval request in the Agent Galaxy" width="720">

Approvals are first-class state, not a log line. Each request shows what will happen, to whom, why, and the evidence behind it, with a "Why?" drill-down. Approvals are tied to a single run and to the exact proposal version, and they expire. A stale approval is never revived; the action has to be proposed again.

Requests are transport-neutral records. Slack can render and transport them (approve, reject, request changes), but it is never the system of record: callbacks are signature-checked, replay-protected and mapped to an authenticated principal, duplicate clicks resolve to one response, and a Slack outage leaves a decision pending rather than approved. This runs in controlled mode only.

## Evaluation

The system is judged on behavior, not vibes. Deterministic scenario suites cover grounding (no claim without evidence), prompt-injection resistance (retrieved content is data, never instructions), degraded sources, stale context, approval enforcement and recovery paths. Each specialist agent must pass positive *and* negative competence evals before it moves up a maturity ladder.

Shadow Mode adds runtime evaluation: a 77-case versioned corpus (calibration and holdout) measured with unknown-aware metrics, where unlabelled cases are excluded rather than counted as correct. → [docs/evaluation.md](docs/evaluation.md)

## Governed learning

Runs produce evidence; repeated patterns become append-only *learning candidates*; a human decides whether a candidate becomes a regression case, a skill revision, a routing rule, reviewed memory, a policy change or a runbook. Nothing promotes itself, and no lesson can widen an agent's authority. → [docs/governed-learning.md](docs/governed-learning.md)

## The Agent Galaxy

The primary interface is a living constellation. IRIS is the central body, and eight specialist agents orbit it as persistent stars. Their state (idle, thinking, working, reviewing, waiting for approval) and their hand-offs are rendered straight from the runtime's truthful state projection, not an animation script.

| Thinking | Working | Reviewing |
| --- | --- | --- |
| ![Thinking](screenshots/galaxy-thinking.png) | ![Working](screenshots/galaxy-working.png) | ![Reviewing](screenshots/galaxy-reviewing.png) |

**The team**

| Agent | Role |
| --- | --- |
| **POLARIS** | Manager and executive supervisor: routes work to the right authority, delegates, integrates |
| **VOYAGER** | Research: gathers evidence from approved context |
| **PRISM** | Analyst: interprets evidence |
| **VECTOR** | Action planner: dependency-aware plans |
| **SENTINEL** | Critic: audits requirements, grounding and results |
| **SIGNAL** | Lead scorer |
| **NEXUS** | CRM manager |
| **FORGE** | Code specialist: the only role with real action authority, and still governed |

→ [docs/agent-runtime.md](docs/agent-runtime.md)

## Synthetic walkthrough

```
08:00  calendar conflict detected            (two meetings overlap at 11:00)
08:02  attention engine creates item           evidence: 2 calendar events
08:02  executive policy assesses it            P1 · approval required · decision required
08:02  POLARIS routes it                       governed action: "move 1:1 to 14:00"
08:03  decision request sent                   Today view + Slack (controlled)
08:05  human approves (signed, deduplicated)   bound to this exact proposal version
08:07  approved action executed               calendar update
08:08  result verified, goal check passes     re-read confirms new time
08:09  episodic memory recorded               outcome + provenance
```

The full machine-readable version is in [`examples/`](examples/). Every name, time and event in it is synthetic.

## Technical stack

TypeScript monorepo (pnpm + Turborepo) · React + Vite UI · Fastify control plane · Zod runtime contracts · PostgreSQL (Kysely) durable storage with an in-memory adapter · Model Context Protocol (MCP) as the connector boundary · isolated Python multi-agent worker (CrewAI) · bounded local inference through [HALO Control](https://github.com/RaulMermans/AMD-HALO-Control) for admitted chat and embedding requests · LangGraph behind an experimental runtime seam (not in production) · Vitest and Playwright (including visual regression) · Vercel.

## Historical physical pilot baseline — 28 November 2026

IRIS has progressed from a controlled architecture demonstrator to an authenticated, persistent private desktop pilot with real local model reasoning. Read-only research and governed memory have been exercised through the application; unrestricted external writes and autonomous operation are not enabled.

| Area | Evidence and limitations |
| --- | --- |
| **Ask IRIS** | Natural-language entry point with local reasoning, scoped context, specialist research and explicit clarification or refusal. English and Spanish workflows exercised. |
| **Specialist missions** | Operator-submitted research, authorized document discovery, evidence-grounded synthesis and persistent mission results exercised in the private pilot. Findings distinguish observed evidence from unsupported conclusions. |
| **Adaptive execution** | Restrictive route admission, bounded discovery and shared in-process inference admission evaluated. Independent routing qualification and full recovery coverage remain incomplete. |
| **Governed memory** | Human-approved, scoped memory can inform later conversations and specialist synthesis. Bilingual recall, supersession and service-restart persistence exercised on the installed pilot. Memory remains historical context, not fresh evidence or authority. |
| **Memory quality** | Paired real-model evaluation completed but missed utility and safety targets. Hybrid semantic retrieval remains unqualified and disabled; missing-memory routing needs refinement. |
| **Durability and oversight** | Persistent operational storage, resumable missions, traceable results and approval boundaries. Earlier controlled team and action evaluations remain distinct from live local pilot evidence. |
| **Runtime boundaries** | IRIS owns its agents, policies and execution lifecycle. Local model inference is bounded; complete migration to HALO-mediated inference is not claimed. |
| **Not production-qualified** | General autonomous multi-agent execution, live external mutations, independent operator evaluation, full restart-suite closure and sustained operation at scale. |

### How a request moves through IRIS

```mermaid
flowchart LR
  U[Ask IRIS] --> A[Authorized route admission]
  A --> R[Bounded local reasoning]
  R -. admitted inference .-> HALO[HALO Control]
  A --> M[Specialist research mission]
  A --> C[Clarify or refuse]
  K[(Reviewed scoped memory)] -. historical context .-> R
  K -. historical context .-> M
  M --> D[Authorized document reads]
  D --> V[Evidence validation]
  V --> S[Grounded synthesis]
  R --> H[Persistent conversation history]
  S --> H
```

The system separates model reasoning, evidence retrieval, memory admission and action authorization. HALO provides an admitted local inference boundary; IRIS retains its own agent policy, context authorization and workflow lifecycle. Durable background-job integration is specified but not implemented in the recorded IRIS milestone. A model cannot grant itself access or turn remembered content into verified evidence. The full runtime, rules, prompts, integrations and data remain private.

Maturity by capability and current qualification limits: [docs/PROJECT_PROFILE.md](docs/PROJECT_PROFILE.md).

### Historical engineering update — 11 December 2026

The private implementation has progressed toward a more usable, evidence-aware conversational workspace.

| Capability | Development status |
| --- | --- |
| Context selection | Optional explicit source references and attachment support; authorization remains server-owned and is rechecked. |
| Request integrity | Request identity is bound to the accepted inputs; changed retries are refused rather than silently reinterpreted. |
| Evidence transparency | Partial attachment analysis is disclosed; source provenance and reading experience are clearer. |
| Work continuity | Source-library, work-stage and artifact-continuity refinements implemented. |
| Retrieval evaluation | Bilingual lexical baseline evaluated; semantic and hybrid comparison paths prepared but not yet qualified. |
| Product readiness | Partial qualification only; full installed-product acceptance and broader live evaluation remain incomplete. |

These are sanitized development milestones, not a claim of independent evaluation or unrestricted autonomy. The November desktop pilot is the earlier physical baseline. Personal data, actual integrations, private execution policies and raw qualification records remain outside this public edition.

## Repository layout

```
docs/          architecture, attention, agents, memory, recovery, evaluation, governed learning, principles, project profile
interfaces/    illustrative public TypeScript contracts (type-checked, no implementation)
examples/      fully synthetic day / task / agent-run / executive-decision traces
screenshots/   Agent Galaxy captures rendered from synthetic fixtures
```

## Public repository scope

This repository is the public edition of a larger private system. It is meant to show the architecture, the engineering judgment and the product direction.

**Included:** architecture and design documentation written for this edition, simplified illustrative contracts, synthetic examples, and UI captures rendered from synthetic data.

**Intentionally not included:** source code, production policies (priority formulas, weights, thresholds, autonomy assignments), prompts and system instructions, retrieval and ranking heuristics, connector and credential handling, infrastructure configuration, and any personal data. The contracts in `interfaces/` were written from scratch for this edition and are not the production schemas.

This repository has its own history. It was not forked, mirrored or filtered from the private one.

---

<sub>© Raul Mermans · docs CC BY 4.0, code MIT (see [LICENSE](LICENSE)) · [SECURITY.md](SECURITY.md)</sub>
