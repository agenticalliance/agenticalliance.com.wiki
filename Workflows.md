# Agentic Workflows

```mermaid
flowchart LR
  T["A multi-step task"] --> Q{"Who decides the path?"}
  Q -->|"Code, written in advance"| W["Workflows"]
  Q -->|"The model, in a loop"| A["Agents"]
  W --> P1["Pipeline"]
  W --> P2["Fan-out and voting"]
  W --> P3["Router"]
  A --> P4["Orchestrator and workers"]
  A --> P5["Generator and critic"]
  A --> P6["Peer handoff"]
  P1 & P2 & P3 & P4 & P5 & P6 --> H["Human checkpoints"]
```

An **agentic workflow** is a way of arranging LLM calls, tools and agents so that together they complete a multi-step task. Since late 2024 the major vendors have each published a catalogue of such patterns. They mostly use different names for the same few shapes: a fixed pipeline, a parallel fan-out, a router, a central orchestrator, a generator–critic loop and a peer handoff. This page cross-walks those catalogues, shows how practitioners coordinate multi-agent work through files and git, traces the patterns' pre-LLM ancestors, and collects documented failure modes. For definitions of "agent" itself, see [Agent](Agent); for implementations, see [Frameworks](Frameworks).

**Contents:** [Workflows versus agents](#workflows-versus-agents) · [Core patterns](#core-patterns) · [Multi-agent coordination in practice](#multi-agent-coordination-in-practice) · [Classic roots](#classic-roots) · [Failure modes](#failure-modes) · [Choosing a pattern](#choosing-a-pattern) · [Further reading](#further-reading)

## Workflows versus agents

Anthropic's [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (December 2024) draws the line most sources now use:

- **Workflows:** LLMs and tools follow code paths written in advance.
- **Agents:** the LLM decides its own process and tool use, in a loop guided by feedback from the environment, with human checkpoints.

Both are built from the same block, the *augmented LLM*: a model with retrieval, tools and memory. Google's and Microsoft's catalogues draw roughly the same line as *deterministic* versus *model-driven* patterns. OpenAI and LangChain care less about that axis and more about **who holds control**: a central manager that calls other agents as tools, or a handoff that passes the whole conversation to a peer. Many systems combine both: fixed code paths at the edges, a model-driven loop in the middle. See also the [Glossary](Glossary#a).

---

## Core patterns

The same shapes appear under different names in each catalogue. This cross-walk follows the aliases that Microsoft's Azure Architecture Center lists for its own patterns, extended to the other vendors. A blank cell means the source does not name the pattern.

| Pattern | What it is for | Anthropic | OpenAI | Google Cloud | Azure | LangChain | Sources |
|---|---|---|---|---|---|---|---|
| **Single agent** | One model with tools in a loop until an exit condition. The recommended starting point. | Autonomous agent | Single-agent system | Single-agent; ReAct | | | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) |
| **Pipeline** | Known, fixed steps, with programmatic "gates" between them. Trades latency for accuracy. | Prompt chaining | | Sequential | Sequential | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |
| **Fan-out** | Independent subtasks run at once and the results are combined; in effect map-reduce. A variant runs the same task several times and votes. | Parallelization (sectioning, voting) | | Parallel | Concurrent | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |
| **Router** | Classify the input and send it to a specialised handler, for example easy questions to a cheaper model. | Routing | | Coordinator | Handoff ("routing", "triage") | Router | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent) |
| **Central orchestrator** | A lead model splits the task at run time, hands pieces to workers and combines the results. Fits when subtasks cannot be known in advance. | Orchestrator-workers | Manager ("agents as tools") | Coordinator; hierarchical task decomposition | Magentic (task ledger) | Subagents (supervisor) | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |
| **Generator and critic** | One model drafts, another critiques, in a loop. Fits when criteria are clear. Needs an iteration cap. | Evaluator-optimizer | | Review and critique; iterative refinement | Maker-checker | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) |
| **Peer handoff** | Specialist agents pass control, with the conversation state, to each other. No supervisor. | | Decentralized (handoffs) | Swarm | Handoff | Handoffs | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent) |
| **Discussion** | Several agents debate or confer before an answer. | | | | Group chat ("roundtable", "debate") | | [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |
| **Shared state** | Agents read and write a common store instead of messaging each other. | Notes and files between agents | | | | | [Han (blackboard)](https://arxiv.org/html/2507.01701v1) |
| **Human in the loop** | Pause for approval on high-risk actions, or escalate when stuck. | Human checkpoints | Intervention triggers | Human-in-the-loop | Human participant | | [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system); [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) |

Andrew Ng's four patterns (reflection, tool use, planning, multi-agent collaboration) sit on a different level: tool use and planning are abilities of a single agent, while reflection and multi-agent collaboration are topologies ([The Batch](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/)).

### The patterns at a glance

**Pipeline (prompt chaining).** Fixed steps, with a programmatic gate between them.

```mermaid
flowchart LR
  IN([Input]) --> S1[LLM step 1]
  S1 --> G{Gate}
  G -- pass --> S2[LLM step 2]
  G -- fail --> X([Stop or retry])
  S2 --> OUT([Output])
```

**Fan-out (parallelization, sectioning).** Independent parts run at once and are combined.

```mermaid
flowchart LR
  IN([Task]) --> SP[Split]
  SP --> A[Worker A]
  SP --> B[Worker B]
  SP --> C[Worker C]
  A --> M[Combine]
  B --> M
  C --> M
  M --> OUT([Result])
```

**Voting.** The same task runs several times; the answers are compared.

```mermaid
flowchart LR
  IN([Same task]) --> R1[Run 1]
  IN --> R2[Run 2]
  IN --> R3[Run 3]
  R1 --> V{Vote}
  R2 --> V
  R3 --> V
  V --> OUT([Majority answer])
```

**Router.** Classify the input, then send it to one specialised handler.

```mermaid
flowchart LR
  IN([Input]) --> R{Router}
  R -- easy --> A[Small model]
  R -- hard --> B[Large model]
  R -- billing --> C[Billing agent]
  A --> OUT([Answer])
  B --> OUT
  C --> OUT
```

**Orchestrator-workers.** A lead model decides the subtasks at run time and synthesises the results.

```mermaid
flowchart TD
  IN([Task]) --> O[Orchestrator]
  O -- "subtask (chosen at run time)" --> W1[Worker 1]
  O --> W2[Worker 2]
  O --> W3[Worker 3]
  W1 --> S[Orchestrator synthesises]
  W2 --> S
  W3 --> S
  S --> OUT([Result])
```

**Generator and critic (evaluator-optimizer).** Draft, critique, revise, with an iteration cap.

```mermaid
flowchart LR
  IN([Task]) --> G[Generator drafts]
  G --> C{Critic: good enough?}
  C -- "no: feedback" --> G
  C -- yes --> OUT([Output])
  C -- "cap reached" --> H([Stop, flag for review])
```

**Peer handoff.** Control and the conversation pass from one specialist to the next, with no supervisor.

```mermaid
flowchart LR
  U([User]) --> T[Triage agent]
  T -- "handoff + conversation" --> B[Billing agent]
  B -- "handoff + conversation" --> S[Support agent]
  S --> U
```


---

## Multi-agent coordination in practice

The best-documented long-running setups keep their state in files or git rather than in agent memory. The recurring stack is a fixed prompt file, a machine-readable task list, an append-only progress log, a file of standing rules (AGENTS.md or CLAUDE.md), and git commits as checkpoints.

| Technique | How it works | Example and source |
|---|---|---|
| **Lock-file task claiming** | An agent claims a task by writing a lock file into a shared git repo; if two claim the same task, git sync forces the second to pick another. No orchestrator. | Anthropic's C compiler: 16 parallel agents, each in its own container ([Anthropic](https://www.anthropic.com/engineering/building-c-compiler)) |
| **Initializer plus progress files** | A first session writes a JSON feature list (all failing), a progress file and the first commit; every later session reads them, does one feature, commits and updates the log. | `claude-progress.txt` ([Anthropic harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)) |
| **Shared task list** | Tasks with states and dependencies; agents self-claim the next unblocked task, with file locking to prevent races. Mailboxes are JSON files. | Claude Code agent teams (experimental) ([docs](https://code.claude.com/docs/en/agent-teams)) |
| **Ralph loop** | "In its purest form, Ralph is a Bash loop": the same `PROMPT.md` piped to the agent forever, fresh context each time, one item per loop, commit each clean state. | Geoffrey Huntley, July 2025 ([ghuntley.com/ralph](https://ghuntley.com/ralph/)) |
| **Beads** | A git-synced, dependency-graph issue tracker for agents: `bd ready` lists unblocked work, `bd update <id> --claim` claims atomically, hash IDs avoid merge collisions. | Steve Yegge ([beads README](https://raw.githubusercontent.com/steveyegge/beads/main/README.md)) |
| **Worktrees and fresh checkouts** | One git worktree or fresh clone per agent, so parallel sessions don't edit the same files. | [Jesse Vincent](https://blog.fsck.com/2025/10/05/how-im-using-coding-agents-in-september-2025/); [Simon Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/) |
| **AGENTS.md** | A file of standing rules and build instructions that coding agents read on start. Released by OpenAI in August 2025, donated to the Linux Foundation's Agentic AI Foundation in December 2025, which reports (self-reported) 60,000+ projects using it. | [Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) |
| **Planner, worker, judge** | Planners create tasks, workers each do one task and push without coordinating, and a judge decides each cycle whether to continue. | Cursor's browser build, vendor-reported at over 1M lines of code ([Cursor](https://cursor.com/blog/scaling-agents)) |

Taken together, most of these setups share one loop: claim a task, work it in isolation, test it, pass a human gate, and record it as done.

```mermaid
flowchart LR
  Q[(Task queue)] --> CL{"Claim: write lock file"}
  CL -- "already locked" --> Q
  CL -- claimed --> W[Worker agent]
  W --> T{Tests pass?}
  T -- no --> W
  T -- yes --> H{Human gate}
  H -- reject --> Q
  H -- approve --> D[("DONE ledger, progress file, git commit")]
```

### Lessons reported

- **Isolation first.** "Two teammates editing the same file leads to overwrites. Break the work so each teammate owns a different set of files." ([Claude Code docs](https://code.claude.com/docs/en/agent-teams)). Osmani's rule is "one file, one owner" ([source](https://addyosmani.com/blog/code-agent-orchestra/)).
- **Peer locking breaks at scale.** Cursor's first design, peer agents sharing one locked file, ran 20 agents at the throughput of 2–3: agents held locks too long, failed while holding them, or edited without locking ([Cursor](https://cursor.com/blog/scaling-agents)).
- **No orchestrator works until the work stops splitting.** The compiler agents did well while there were many independent failing tests, but "16 agents running didn't help because each was stuck solving the same task" until a GCC oracle split the kernel build ([Anthropic](https://www.anthropic.com/engineering/building-c-compiler)).
- **Fresh context beats long sessions.** Recall degrades as the window fills ("context rot"), so context is a finite attention budget ([Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)). "Compaction alone is not enough"; one feature per session was "critical" ([Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
- **Objective checks are the main quality lever.** "Write extremely high-quality tests", because the agent "will solve whatever problem I give it" ([Anthropic](https://www.anthropic.com/engineering/building-c-compiler)).
- **Human review caps useful parallelism.** Willison can review and land one significant change at a time ([Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/)). Claude Code suggests 3–5 teammates: "Three focused teammates often outperform five scattered ones." ([docs](https://code.claude.com/docs/en/agent-teams)).
- **Re-test the harness after a model upgrade.** With Opus 4.6 Anthropic dropped sprints and kept only the planner ([source](https://www.anthropic.com/engineering/harness-design-long-running-apps)); Yegge reports his Gas Town orchestrator "fell apart at the seams with Opus 4.7" ([Willison](https://simonwillison.net/2026/Aug/4/steve-yegge/)).

---

## Classic roots

Almost every named topology has a 1970s–2000s ancestor. What is new is the component: the worker is now stochastic, driven by natural language, and priced per token. A small bridge literature makes this link explicitly, including [Bădică et al. 2025](https://arxiv.org/abs/2509.02515) and [*A Unified Narrative of the Web of Agents*](https://arxiv.org/abs/2507.10644). The mappings below are interpretations, not settled fact.

```mermaid
timeline
  title From classic multi-agent systems to LLM agents
  1970s : Hearsay-II blackboard : Actor model, 1973
  1980 : Contract Net Protocol
  1985 : Linda tuple spaces
  1995 : BDI agents : KQML and FIPA ACL messages
  2001 : Semantic Web agents
  2003 : Erlang OTP supervisors
  2004 : MapReduce
  2024-26 : LLM workflow patterns : MCP and A2A protocols
```

| Modern pattern | Ancestor | What is new with LLMs |
|---|---|---|
| Shared scratchpad, blackboard agents | Blackboard systems, from [Hearsay-II](https://mas.cs.umass.edu/pub/paper_detail.php/229) (Erman et al., 1980) | Knowledge sources are LLM personas, and the board holds free text rather than typed hypotheses ([LbMAS](https://arxiv.org/html/2507.01701v1)). |
| Shared task lists, lock-file claiming | Tuple spaces, [Linda](https://en.wikipedia.org/wiki/Linda_(coordination_language)) (Gelernter, 1985) | A directory of task files is a tuple space on a filesystem: claiming a task is `in()`, peeking is `rd()`. |
| Agents spawning sub-agents and exchanging messages | [Actor model](https://en.wikipedia.org/wiki/Actor_model) (Hewitt, Bishop and Steiger, 1973) | Messages are natural language, so the receiver can misread them, and nothing type-checks the mailbox. |
| Orchestrator-workers | [Contract Net Protocol](https://www.cs.ucf.edu/~lboloni/Teaching/EEL6788_2008/papers/The_Contract_Net_Protocol_Dec-1980.pdf) (Smith, 1980): announce, bid, award | The manager simply assigns; bidding is rare in LLM systems. |
| Tool and agent protocols (MCP, A2A) | KQML, FIPA ACL and [BDI agents](https://users.cs.utah.edu/~tch/notes/refs/Rao-Georgeff1995.pdf) (Rao and Georgeff, 1995) | Capability descriptions are JSON schemas *interpreted by a model*, not formal speech-act semantics. A2A Agent Cards play the role of FIPA directory entries ([arXiv 2604.02369](https://arxiv.org/html/2604.02369v1)). See [Protocols](Protocols). |
| Agents acting on a user's behalf on the web | [*The Semantic Web*](https://www.w3.org/news/2001/semantic-web-featured-in-scientific-american) (Berners-Lee, Hendler and Lassila, 2001) | The 2001 vision made *data* machine-readable so simple agents could act; LLMs flip this and understand messy human data. Linked data still offers stable identifiers and verifiable facts ([Pitkäranta and Hyvönen](https://arxiv.org/abs/2503.20793)). |
| Supervisor agents, retries | Erlang/OTP supervision trees ([Armstrong, 2003](https://mirror.its.dal.ca/freebsd/distfiles/erlang-doc/r13/armstrong_thesis_2003.pdf)) | A name collision: OTP supervisors restart crashed processes, LLM supervisors judge output. A hallucination raises no exception, and every restart re-runs paid calls. |
| Parallel fan-out and synthesis | [MapReduce](https://research.google/pubs/pub62/) (Dean and Ghemawat, 2004) | The reduce step is itself an LLM call and can drop or invent items. |

The net effect is to move the hard problem from *routing messages correctly*, which classic multi-agent systems solved, to *verifying content*. Patterns respond by reintroducing structure: JSON schemas, templates and fixed report sections.

---

## Failure modes

| Finding | What it shows | Source |
|---|---|---|
| **MAST taxonomy** | 14 failure modes in 3 categories from 1,600+ annotated traces across 7 frameworks. *System design* about 44% (step repetition 15.7%, unaware of termination 12.4%); *inter-agent misalignment* about 32% (reasoning–action mismatch 13.2%); *task verification* about 24% (incorrect verification 9.1%, missing verification 8.2%). Clearer roles gave +9.4% in ChatDev; an objective verification step gave +15.6%. Multi-agent systems "often show minimal performance gains". | [Cemri et al.](https://arxiv.org/abs/2503.13657) |
| **Self-grading** | Agents grading their own work tend to praise it, so a separate, sceptical evaluator is easier to tune. | [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps) |
| **Context loss** | Two parallel sub-agents made conflicting style assumptions: "actions carry implicit decisions". Recommends sharing full traces, or a single-threaded agent. | [Cognition](https://cognition.com/blog/dont-build-multi-agents) |
| **Context files** | LLM-generated context files cut task success by 2–3% and raised cost by over 20%; developer-written ones raised success by about 4%, at up to 19% extra cost. | [arXiv 2602.11988](https://arxiv.org/abs/2602.11988); [Osmani](https://addyosmani.com/blog/agents-md/) |
| **Over-spawning and false "done"** | Spawning 50 sub-agents for simple queries; vague delegation causing duplicated work; declaring the project finished too early; marking features done without end-to-end tests. | [Anthropic research](https://www.anthropic.com/engineering/multi-agent-research-system); [Anthropic harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) |

MAST's three categories, by approximate share of the annotated failures:

```mermaid
pie
  title MAST failure categories, approximate share
  "System design" : 44
  "Inter-agent misalignment" : 32
  "Task verification" : 24
```

### Cost

Figures below are Anthropic's own reports.

- Agents use about 4× the tokens of chat, and multi-agent systems about 15×. On BrowseComp, token usage alone explained about 80% of the variance in performance ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)).
- On one app build, a solo Opus 4.5 run took 20 minutes and cost $9; the full three-agent harness took 6 hours and cost $200 ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)).

---

## Choosing a pattern

**Start simple.** Every catalogue agrees: find the simplest solution and add complexity only when results justify it ([Anthropic](https://www.anthropic.com/engineering/building-effective-agents)); get the most out of a single agent first ([OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)); use the lowest level of complexity that reliably works ([Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)).

**Then match the task shape.** The disagreement between sources (Anthropic reporting gains from multi-agent setups, Cognition advising against them, MAST finding small gains) mostly comes down to the shape of the work.

| Task shape | Fits |
|---|---|
| Known, fixed steps | Pipeline, with gates between steps |
| Distinct input types | Router |
| Independent parts, more reading than one context can hold | Fan-out or orchestrator-workers (Anthropic self-reports its research system beat a single agent by 90.2% on an internal eval) |
| Clear quality criteria | Generator and critic, with an iteration cap |
| Tightly coupled work, such as most coding | One agent in a single thread, with files for state across sessions |
| Many independent coding tasks | Isolated workers claiming from a shared task list, with tests as the gate |
| High-risk or irreversible actions | Human in the loop |

Re-check the design after every model upgrade: harnesses that helped one model can become unnecessary, or break, with the next.

---

## Further reading

- [Anthropic, *Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024): the workflows-versus-agents split and the five workflow patterns.
- [Anthropic, *How we built our multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system) (2025): orchestrator-workers in production, with costs and failures.
- [Anthropic, *Effective harnesses for long-running agents*](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (2025): files, progress logs and commits across sessions.
- [Anthropic, *Building a C compiler*](https://www.anthropic.com/engineering/building-c-compiler): 16 agents, lock files and git, no orchestrator.
- [OpenAI, *A practical guide to building agents*](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) (2025): manager and handoff patterns, guardrails.
- [Microsoft, *AI agent orchestration patterns*](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) (2026): five patterns with aliases and anti-patterns.
- [Cognition, *Don't Build Multi-Agents*](https://cognition.com/blog/dont-build-multi-agents) (2025): the case for a single thread.
- [Cursor, *Scaling long-running autonomous coding*](https://cursor.com/blog/scaling-agents) (2026): from peer locking to planners, workers and a judge.
- [Cemri et al., *Why Do Multi-Agent LLM Systems Fail?*](https://arxiv.org/abs/2503.13657): the MAST taxonomy.

---

**See also:** [Agent](Agent) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Evaluation](Evaluation) · [Agent Applications](Applications) · [Glossary](Glossary)

*Last reviewed: November 2026*
