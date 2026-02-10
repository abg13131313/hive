# Hive Repository Analysis — Product Engineering Deep Dive

## A) Repo Understanding

- **What it is**: Hive is a Python framework for building autonomous AI agents as directed graphs of nodes (LLM loops, functions, routers, human-input) connected by conditional edges, all driven by a declarative Goal object with weighted success criteria and constraints.

- **Who it's for — developer persona**: Backend/fullstack engineers who want to build production-grade AI agents with structured workflows, observability, and guardrails — not "chat wrapper" devs but people building real business process automation.

- **Who it's for — business persona**: Technical founders and ops leads at startups/SMBs who want AI agents that handle repeatable workflows (research, outreach, data processing) with human-in-the-loop checkpoints and cost control.

- **Core primitives**: `Goal` (what the agent should achieve, with `SuccessCriterion` + `Constraint`), `NodeSpec` (event_loop / function / router / human_input), `EdgeSpec` (ALWAYS / ON_SUCCESS / ON_FAILURE / CONDITIONAL / LLM_DECIDE), `SharedMemory` (inter-node state), `GraphExecutor` (runs the graph), `AgentRuntime` (orchestrates multi-entry-point execution).

- **Runtime & orchestration**: `EventBus` for pub/sub events, `ExecutionStream` per entry point, `StreamRuntime` for per-stream execution, `RuntimeLogger` with 3-level logging (L1 summary, L2 per-node, L3 tool-level). State persisted under `~/.hive/agents/{name}/sessions/`.

- **Tools/MCP**: Tools delivered via MCP (Model Context Protocol) servers — file ops, web search/scrape, PDF, CSV, GitHub, Slack, HubSpot, Apollo. Agent-building itself is exposed as MCP tools so Claude Code / Cursor can create agents programmatically.

- **"Self-evolution" — what's real**: The infrastructure for evolution is partially built: `Decision`/`Outcome` schemas capture what happened, `RuntimeLogger` captures structured failure data, `OutcomeAggregator` evaluates goal progress. The diagnosis data flows exist.

- **"Self-evolution" — what's aspirational**: The actual Regenerate step (coding agent receives diagnosis → modifies agent code → redeploys) is not automated. It's a manual loop today where a human uses the diagnosis data with a coding agent. No automated evolution pipeline exists in code.

- **Evaluation system**: `HybridJudge` implements rule-based → LLM → human escalation path. Testing framework exists with `TestCase`, `TestResult`, LLM-based judge evaluation. But the roadmap shows "Failure recording mechanism" and "SDK for failure conditions" are still unchecked.

- **Credential management**: Genuinely mature — multi-backend (`EnvVar`, `EncryptedFile`, `Vault`), OAuth2 with refresh, template resolution (`{{cred.key}}`), and an Aden auth server sync. One of the most production-ready subsystems.

- **Shortest path to value**: Run `./quickstart.sh`, use Claude Code with `/hive` skill to define a Goal + nodes, export the agent, run `hive run exports/your_agent` or `hive tui`. The 3 example templates (deep_research, tech_news, twitter_outreach) provide starting points.

## B) Mental Model Diagram

```
┌─────────────────────────────────────────────────────────────┐
│  DEVELOPER / CODING AGENT (Claude Code, Cursor)             │
│                                                             │
│  /hive skill ──► MCP Agent Builder Server                   │
│                  (goal_create, node_add, edge_add, ...)     │
│                        │                                    │
│                        ▼                                    │
│              ┌── Agent Package (exports/my_agent/) ──┐      │
│              │  agent.py  (Goal, Nodes, Edges)       │      │
│              │  nodes/    (node implementations)     │      │
│              │  config.py (model, keys)              │      │
│              │  mcp_servers.json (tool configs)      │      │
│              └───────────────┬───────────────────────┘      │
└──────────────────────────────┼──────────────────────────────┘
                               │
                    hive run / hive tui
                               │
┌──────────────────────────────▼──────────────────────────────┐
│  RUNTIME LAYER                                              │
│                                                             │
│  AgentRunner ──► AgentRuntime ──► ExecutionStream(s)        │
│                       │                │                    │
│                  EventBus ◄────────────┤                    │
│                  (pub/sub)        StreamRuntime              │
│                       │                │                    │
│              OutcomeAggregator    GraphExecutor              │
│              (goal progress)          │                     │
│                                       ▼                     │
│  ┌────────────────────────────────────────────────────┐     │
│  │  GRAPH EXECUTION                                   │     │
│  │                                                    │     │
│  │  [Node A] ──edge──► [Node B] ──edge──► [Node C]   │     │
│  │   (event_loop)   (ON_SUCCESS)  (function)          │     │
│  │       │                            │               │     │
│  │  SharedMemory ◄────────────────────┘               │     │
│  │       │                                            │     │
│  │  NodeContext: goal, llm, tools, runtime, event_bus │     │
│  └────────────────────────────────────────────────────┘     │
│                       │                                     │
│  ┌────────────────────▼────────────────────────────┐        │
│  │  TOOL LAYER (via MCP)                           │        │
│  │  web_search, web_scrape, file_ops, csv, pdf,    │        │
│  │  github, slack, hubspot, email, apollo          │        │
│  │       │                                         │        │
│  │  CredentialStore ──► EnvVar / Encrypted / Vault │        │
│  └─────────────────────────────────────────────────┘        │
│                                                             │
│  ┌─────────────────────────────────────────────────┐        │
│  │  PERSISTENCE (~/.hive/agents/{name}/sessions/)  │        │
│  │  state.json, logs/ (L1/L2/L3), conversations/,  │        │
│  │  artifacts/, data/                              │        │
│  └─────────────────────────────────────────────────┘        │
│                                                             │
│  ┌─────────────────────────────────────────────────┐        │
│  │  EVALUATION                                     │        │
│  │  HybridJudge (rules → LLM → human escalation)  │        │
│  │  TestCase / TestResult (goal-based eval)         │        │
│  └─────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────┘

EVOLUTION LOOP (partially implemented / largely manual):
  Execute ──► Evaluate ──► Diagnose ──► [Human + Coding Agent] ──► Regenerate
  (runtime)   (aggregator)  (decision     (NOT automated)
                             logs, L1-L3)
```

## C) README vs Code Reality Check

| Claim / Feature | Status | Evidence |
|---|---|---|
| Goal-driven development | **Confirmed** | `core/framework/graph/goal.py` — Goal, SuccessCriterion, Constraint fully implemented |
| Node-based architecture | **Confirmed** | `core/framework/graph/node.py`, `event_loop_node.py` |
| 100+ LLM providers via LiteLLM | **Confirmed** | `core/framework/llm/litellm.py` |
| Self-evolving / adaptive agents | **Partially implemented** | Execute + Evaluate + Diagnose exist. Regenerate step is manual. |
| Human-in-the-loop | **Confirmed** | `core/framework/graph/hitl.py` |
| Real-time observability / WebSocket | **Partially implemented** | EventBus exists, TUI is local. No web-based WS server. |
| Cost & budget control | **Partially implemented** | RunMetrics tracks tokens. No budget enforcement. |
| Interactive TUI dashboard | **Confirmed** | `core/framework/tui/app.py` |
| Triangulated verification | **Confirmed** | `core/framework/graph/judge.py` — HybridJudge |
| Credential management (Vault, enterprise) | **Mostly confirmed** | Vault implemented. AWS/Azure not implemented. |
| MCP tools for agent building | **Confirmed** | `core/framework/mcp/agent_builder_server.py` |
| Testing framework | **Confirmed** | `core/framework/testing/`, 37 test files |
| Sample agents | **Partially implemented** | 3 templates. Knowledge, Blog, SDR agents unchecked. |
| Streaming interface | **Not implemented** | Roadmap unchecked |
| Guardrails | **Not implemented** | Phase 2 |
| JS/TS SDK | **Not implemented** | Phase 2 |
| Docker deployment | **Not implemented** | No Dockerfile found |
| Eval system (failure recording) | **Partially implemented** | Basic eval works. Failure recording SDK unchecked. |

## D) 10 High-Signal Issues

### ⭐ Issue 1: Add end-to-end "Getting Started" tutorial with a working agent
**Why**: No standalone tutorial for building an agent without Claude Code. #1 adoption blocker.
**Where**: `docs/getting-started.md`, `examples/templates/`
**Acceptance criteria**: Markdown tutorial: quickstart → create 2-node agent manually → run → read logs → iterate. Works in <15 minutes.

### ⭐ Issue 2: Budget enforcement — stop execution when token/cost budget exceeded
**Why**: README advertises "cost & budget control" but no enforcement exists. Production trust issue.
**Where**: `core/framework/schemas/run.py`, `core/framework/graph/executor.py`, `core/framework/graph/event_loop_node.py`
**Acceptance criteria**: Budget field on Goal/GraphSpec, executor checks after each node, EventLoopNode checks after each LLM call, graceful stop with BUDGET_EXCEEDED event.

### Issue 3: Credential store missing unit tests
**Why**: Security-critical subsystem with no dedicated tests. Roadmap explicitly marks this unchecked.
**Where**: `core/framework/credentials/`
**Acceptance criteria**: Tests for encrypt/decrypt, multi-backend resolution, template resolution, OAuth refresh, error handling.

### Issue 4: Document the agent package contract
**Why**: No documented contract for valid agent packages. Contributors reverse-engineer the structure.
**Where**: `core/framework/runner/runner.py`, `examples/templates/`
**Acceptance criteria**: `docs/agent-package-spec.md` documenting required/optional files, schemas, validation.

### ⭐ Issue 5: Evolution loop has no automated pipeline — document manual workflow
**Why**: Headline differentiator has no CLI tooling. Users can't experience "self-evolving" concretely.
**Where**: `docs/key_concepts/evolution.md`, `core/framework/runtime/outcome_aggregator.py`
**Acceptance criteria**: Document manual workflow, add `hive diagnose` CLI command, update evolution.md honesty.

### Issue 6: Add `hive init` scaffolding command
**Why**: Creating agents requires manual directory/file creation. Poor first-run DX.
**Where**: `core/framework/cli.py`
**Acceptance criteria**: `hive init <name>` scaffolds agent package with skeleton files and optional --template flag.

### Issue 7: EventLoopNode needs configurable wall-clock timeout
**Why**: Only max_iterations exists. Slow API calls can hang indefinitely.
**Where**: `core/framework/graph/event_loop_node.py`
**Acceptance criteria**: timeout_seconds field, asyncio.wait_for() wrapping, NODE_TIMEOUT event.

### Issue 8: No integration tests for MCP tool servers
**Why**: Agent tools are the primary external interaction but untested end-to-end.
**Where**: `tools/tests/`, `tools/src/aden_tools/tools/`
**Acceptance criteria**: Test suite that starts each MCP server, sends sample request, verifies response.

### Issue 9: SharedMemory lacks size limits
**Why**: Plain dict with no eviction. Long-running agents risk unbounded memory growth.
**Where**: `core/framework/graph/node.py`, `core/framework/runtime/shared_state.py`
**Acceptance criteria**: Configurable max_size_bytes, warning events, optional LRU eviction.

### Issue 10: README overstates "production-ready"
**Why**: v0.1.0 with unchecked guardrails, deployment, streaming. Transparency builds trust.
**Where**: `README.md`
**Acceptance criteria**: Stability badge, status section, clarify evolution vision vs current state.

## E) 3 PR Proposals

### PR #1: Quick Win — Standalone getting-started tutorial
- **Files**: `docs/tutorials/build-your-first-agent.md` (new), `examples/templates/minimal_agent/` (new), `README.md`
- **Steps**: Create minimal 2-node template, write tutorial, link from README
- **Risk**: Tutorial staleness. Keep minimal.
- **Test**: Follow tutorial on clean install.

### PR #2: Medium — `hive diagnose` CLI command ⭐ RECOMMENDED
- **Files**: `core/framework/runner/cli.py`, `core/framework/cli.py`, `core/framework/runtime/diagnoser.py` (new), `core/tests/test_diagnoser.py` (new), `docs/key_concepts/evolution.md`
- **Steps**: Create Diagnoser class reading session L1/L2/L3 logs, cross-reference with Goal criteria, output structured JSON + human-readable summary, register as CLI command
- **Risk**: Session storage format changes. Use SessionStore API.
- **Test**: Run partially-failing agent, verify diagnosis accuracy.

### PR #3: Ambitious — Budget enforcement with token/cost limits
- **Files**: `core/framework/graph/goal.py`, `core/framework/graph/executor.py`, `core/framework/graph/event_loop_node.py`, `core/framework/runtime/event_bus.py`, `core/framework/schemas/run.py`, `core/tests/test_budget_enforcement.py` (new)
- **Steps**: Add Budget dataclass, add to Goal/GraphSpec, check in executor after each node, check in EventLoopNode after each LLM call, graceful stop with event
- **Risk**: Token counting accuracy varies by provider.
- **Test**: Unit tests with MockLLMProvider, integration test hitting budget.

## F) Insight Memo

**What's strong**: The graph execution engine is genuinely well-architected — nodes, edges, goals, and the HybridJudge form a coherent system. Credential management is surprisingly mature for v0.1.0. The 3-level logging (L1/L2/L3) is thoughtful infrastructure that most agent frameworks skip entirely. The MCP integration for both tool usage and agent building is a clever design choice that makes Hive coding-agent-native.

**What's missing to win developers**: The first-run experience has too many steps and too much implicit knowledge. There's no `hive init`, no standalone tutorial, and the quickstart assumes Claude Code. The evolution loop — the headline feature — has no CLI tooling to make it tangible. A `hive diagnose` + `hive evolve` CLI flow would make the value proposition concrete in 5 minutes.

**What's missing to win commercial adoption**: No budget enforcement, no remote observability (TUI is local-only), no Docker deployment story, and "production-ready" claim undermines credibility at v0.1.0. Enterprise buyers need: cost controls, audit trails, remote monitoring, and deployment guides.

**Strategic suggestion**: Position Hive as "the agent framework that gets better from its own failures" — but make that claim demonstrable in the first 10 minutes. Ship a `hive evolve` command that takes the last failed session, generates a structured diagnosis, and opens it in the user's coding agent with context. This turns a conceptual differentiator into a tangible workflow that no competitor (LangGraph, CrewAI, AutoGen) offers.

## G) Draft Reply to Vincent

> Vincent — thanks for the intro. I've spent some time going through the repo in depth, not just the README but the actual execution engine, session storage, and evolution docs.
>
> A few things stood out: the 3-level logging architecture (L1/L2/L3) and the HybridJudge (rules → LLM → escalation) are unusually thoughtful for a framework at this stage. Most agent frameworks treat observability as an afterthought — Hive clearly doesn't. The evolution loop concept is the real differentiator, but the gap between the vision (self-improving agents) and the current tooling (manual log reading) is the biggest opportunity.
>
> I plan to join the Discord and coordinate with Richard. Here are issues I'm planning to open:
>
> - "Add `hive diagnose` CLI command for structured failure analysis" — makes the evolution loop tangible
> - "Budget enforcement for token/cost limits" — the production-readiness gap most likely to block adoption
> - "End-to-end getting-started tutorial without Claude Code dependency"
>
> I'd like to start with a PR implementing `hive diagnose` — it touches the core framework, fills a gap in the evolution story, and is scoped enough to ship quickly.
>
> Two questions: (1) Is there an internal design doc for how you envision the automated Regenerate step working, or is that still open design space? (2) Are you seeing more pull from developers building internal tools or from teams trying to ship customer-facing agent products?
>
> Happy to contribute seriously here.
