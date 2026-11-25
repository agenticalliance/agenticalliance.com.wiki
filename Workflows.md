# Agentic Workflows

An **agentic workflow** is a way of arranging LLM calls, tools and agents so that together they complete a multi-step task. Since late 2024 the major vendors have each published a catalogue of such patterns. They mostly use different names for the same few shapes: a fixed pipeline, a parallel fan-out, a router, a central orchestrator, a generator–critic loop and a peer handoff. This page puts those catalogues side by side, describes how practitioners coordinate long-running multi-agent work through plain files and git, traces the patterns back to their pre-LLM ancestors, and collects the documented failure modes. For definitions of "agent" itself, see [Agent](Agent); for implementations, see [Frameworks](Frameworks).

**Contents:** [Workflows versus agents](#workflows-versus-agents) · [Core patterns](#core-patterns) · [Who published what](#who-published-what) · [Managing context over long tasks](#managing-context-over-long-tasks) · [Multi-agent coordination in practice](#multi-agent-coordination-in-practice) · [Classic roots](#classic-roots) · [Failure modes and anti-patterns](#failure-modes-and-anti-patterns) · [Choosing a pattern](#choosing-a-pattern) · [Further reading](#further-reading)

## Workflows versus agents

Anthropic's [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (December 2024) draws the line most sources now use:

- **Workflows:** LLMs and tools follow code paths written in advance.
- **Agents:** the LLM decides its own process and tool use, in a loop guided by feedback from the environment, with human checkpoints.

Both are built from the same block, the *augmented LLM*: a model with retrieval, tools and memory. Google's and Microsoft's catalogues draw roughly the same line as *deterministic* versus *model-driven* patterns. OpenAI and LangChain care less about that axis and more about **who holds control**: a central manager that calls other agents as tools, or a handoff that passes the whole conversation to a peer. In practice many systems combine both: fixed code paths at the edges, a model-driven loop in the middle.

The phrase "agentic workflow" is also used loosely for any multi-step LLM process. See the [Glossary](Glossary#a).

---

## Core patterns

The same shapes appear under different names in each catalogue. This cross-walk follows the aliases that Microsoft's Azure Architecture Center lists for its own patterns, extended to the other vendors. A blank cell means the source does not name the pattern.

| Pattern | What it is for | Anthropic | OpenAI | Google Cloud | Azure | LangChain | CrewAI | Sources |
|---|---|---|---|---|---|---|---|---|
| **Single agent** | One model with tools in a loop until an exit condition. The recommended starting point. | Autonomous agent | Single-agent system | Single-agent; ReAct | | | | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) |
| **Pipeline** | A task that splits into known, fixed steps; programmatic "gates" can check output between steps. Trades latency for accuracy. | Prompt chaining | | Sequential | Sequential | | Sequential | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns); [CrewAI](https://docs.crewai.com/en/concepts/processes) |
| **Fan-out** | Independent subtasks run at the same time and the results are combined. In effect map-reduce, though no vendor uses that name. | Parallelization (sectioning) | | Parallel | Concurrent | | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |
| **Repeated sampling** | Run the same task several times and aggregate (self-consistency). | Parallelization (voting) | | | | | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) |
| **Router** | Classify the input and send it to a specialised handler, for example easy questions to a cheaper model. | Routing | | Coordinator | Handoff (aliases "routing", "triage") | Router | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent) |
| **Central orchestrator** | A lead model splits the task at run time, hands pieces to workers and combines the results. Fits when subtasks cannot be known in advance. | Orchestrator-workers | Manager ("agents as tools") | Coordinator; hierarchical task decomposition | Magentic (task ledger) | Subagents (supervisor) | Hierarchical | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns); [LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent); [CrewAI](https://docs.crewai.com/en/concepts/processes) |
| **Generator and critic** | One model drafts, another critiques, in a loop. Fits when criteria are clear and iterating measurably helps. Needs an iteration cap. | Evaluator-optimizer | | Review and critique; iterative refinement | Maker-checker (sub-type of group chat) | | | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |
| **Peer handoff** | Specialist agents pass control, with the conversation state, one way to each other. No supervisor. | | Decentralized (handoffs) | Swarm | Handoff | Handoffs; swarm | | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent) |
| **Discussion** | Several agents debate or confer before an answer. | | | | Group chat ("roundtable", "debate", "council") | | | [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns); [Guo et al.](https://arxiv.org/pdf/2402.01680) |
| **Shared state** | Agents read and write a common store instead of messaging each other. | Notes and files between agents | | | | | | [Han (blackboard)](https://arxiv.org/html/2507.01701v1); [Salemi et al.](https://arxiv.org/abs/2510.01285) |
| **Human in the loop** | Pause for approval on high-risk actions, or escalate when stuck. | Human checkpoints | Intervention triggers | Human-in-the-loop | Human participant | | | [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system); [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) |

LangChain also names **Skills**, where one agent loads specialised prompts on demand rather than handing off to another agent ([docs](https://docs.langchain.com/oss/python/langchain/multi-agent)). Andrew Ng's four patterns (reflection, tool use, planning, multi-agent collaboration) sit on a different level: tool use and planning are abilities of a single agent, while reflection and multi-agent collaboration are topologies ([The Batch](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/)).

---

## Who published what

| Catalogue | Date | Patterns named | Notes |
|---|---|---|---|
| [Anthropic, *Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) | Dec 2024 | Prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer; autonomous agents | Advises starting with LLM APIs directly rather than frameworks, and investing in the agent–computer interface. The page now says much of its tooling advice is outdated. |
| [Andrew Ng, *Agentic Design Patterns*](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/) | 2024 | Reflection, tool use, planning, multi-agent collaboration | Part 1 reported GPT-3.5 inside an agent loop reaching up to 95.1% on HumanEval, against 67.0% for zero-shot GPT-4. Also taught in the [Agentic AI course](https://www.deeplearning.ai/courses/agentic-ai). |
| [OpenAI, *A practical guide to building agents*](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | 2025 | Single-agent; manager (agents as tools); decentralized (handoffs) | Models multi-agent systems as graphs whose edges are tool calls or handoffs. Lists seven guardrail types and two triggers for human intervention (failure thresholds and high-risk actions). |
| [Google Cloud, *Choose a design pattern for your agentic AI system*](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) | Undated | Single-agent, sequential, parallel, loop, review and critique, iterative refinement, coordinator, hierarchical task decomposition, swarm, ReAct, human-in-the-loop | The longest list. Calls swarm the costliest multi-agent option. |
| [Microsoft Azure, *AI agent orchestration patterns*](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) | Feb 2026, updated Sep 2026 | Sequential, concurrent, group chat, handoff, Magentic | Lists aliases for each pattern and a set of anti-patterns. Magentic comes from [Magentic-One](https://arxiv.org/abs/2411.04468) (Microsoft Research, 2024). |
| [LangChain multi-agent docs](https://docs.langchain.com/oss/python/langchain/multi-agent) | Current | Subagents, handoffs, skills, router, custom workflow | Compares model-call and token counts in illustrative scenarios (not benchmarks). Earlier [planning agents](https://blog.langchain.com/planning-agents) post covers plan-and-execute, ReWOO and LLMCompiler. |
| [CrewAI processes](https://docs.crewai.com/en/concepts/processes) | Current | Sequential, hierarchical | Hierarchical needs a manager LLM or a custom manager agent. |

Academic surveys classify the same ground by communication paradigm (cooperative, debate, competitive) and structure (layered, peer-to-peer, centralised, shared message pool): [Guo et al. 2024](https://arxiv.org/pdf/2402.01680), [arXiv 2412.17481](https://arxiv.org/html/2412.17481v2), [*Beyond Self-Talk*](https://arxiv.org/html/2502.14321v2).

---

## Managing context over long tasks

Anthropic's later engineering posts shift from topologies to keeping state across context windows. [*Effective context engineering for AI agents*](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (September 2025) describes *context rot*: recall gets worse as the window fills, so context is a finite "attention budget".

| Technique | What it does | Suits |
|---|---|---|
| **Compaction** | Summarise the conversation and restart from the summary | Long back-and-forth work |
| **Structured note-taking** | Write to memory outside the context, such as a NOTES.md file or a to-do list | Iterative work with milestones |
| **Sub-agents** | Give each sub-agent a clean context and have it return a condensed summary | Complex research |
| **Just-in-time retrieval** | Keep references (file paths, queries) and load the data with tools when needed | Large or changing data |
| **Initializer plus incremental sessions** | A first session writes `init.sh`, a JSON feature list (200+ features, all failing), a progress file and the first commit; every later session reads them, does one feature, commits and updates the log | Multi-session coding ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)) |
| **Planner, generator, evaluator** | Three agents agree a "sprint contract" and communicate through files; a separate evaluator tests the running app | Long application builds ([Anthropic, Mar 2026](https://www.anthropic.com/engineering/harness-design-long-running-apps)) |

Two details from these posts recur elsewhere. JSON was chosen over Markdown for the feature list because the model is "less likely to inappropriately change or overwrite JSON files". And the harness should shrink as models improve: with Opus 4.6 the team dropped sprints and moved the evaluator to a single pass at the end, keeping only the planner ([source](https://www.anthropic.com/engineering/harness-design-long-running-apps)).

---

## Multi-agent coordination in practice

The best-documented long-running setups keep their state in files or git rather than in agent memory. The recurring stack is a fixed prompt file, a machine-readable task list, an append-only progress log, a file of standing rules (AGENTS.md or CLAUDE.md), and git commits as checkpoints.

### Techniques

| Technique | How it works | Example | Source |
|---|---|---|---|
| **Lock-file task claiming** | An agent claims a task by writing a lock file (e.g. `current_tasks/parse_if_statement.txt`) into a shared git repo. If two agents claim the same task, git sync forces the second to pick another. No orchestrator. | Anthropic's C compiler: 16 parallel agents, each in its own container, pulling and pushing to a bare repo | [Anthropic](https://www.anthropic.com/engineering/building-c-compiler) |
| **Progress files** | A log of what each session did, read at the start of the next. Each container or session starts with no context. | `claude-progress.txt`; extensive READMEs in the compiler project | [Anthropic harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents); [Anthropic compiler](https://www.anthropic.com/engineering/building-c-compiler) |
| **Shared task list** | Tasks with states (pending, in progress, completed) and dependencies; agents self-claim the next unblocked task, with file locking to prevent races. Mailboxes are JSON files. | Claude Code agent teams (experimental): `~/.claude/tasks/{team}/`, `~/.claude/teams/{team}/inboxes/{agent}.json` | [Claude Code docs](https://code.claude.com/docs/en/agent-teams) |
| **Ralph loop** | "In its purest form, Ralph is a Bash loop": the same `PROMPT.md` piped to the agent forever, fresh context each time, one item per loop, a prioritised `fix_plan.md`, commit and tag each clean state | Geoffrey Huntley, July 2025; listed as a technique on the [Thoughtworks Radar](https://www.thoughtworks.com/en-us/radar/techniques/ralph-loop) | [ghuntley.com/ralph](https://ghuntley.com/ralph/) |
| **Beads** | A git-synced, dependency-graph issue tracker for agents (`bd`). `bd ready` lists unblocked work, `bd update <id> --claim` claims atomically, hash IDs avoid merge collisions. Stored in Dolt, a versioned SQL database. | Steve Yegge, October 2025 onward | [beads README](https://raw.githubusercontent.com/steveyegge/beads/main/README.md) |
| **Git-backed mail and leases** | Messages stored as Markdown commits; advisory file "reservation leases" with a time-to-live, optionally enforced by a pre-commit hook. Pairs with Beads: Beads holds task state, mail holds discussion. | MCP Agent Mail | [mcp_agent_mail](https://github.com/Dicklesworthstone/mcp_agent_mail) |
| **Worktrees and fresh checkouts** | One git worktree (or a fresh clone) per agent, so parallel sessions don't edit the same files | Jesse Vincent: a worktree per task, separate implementer and architect sessions; Simon Willison: fresh checkouts in `/tmp` | [Vincent](https://blog.fsck.com/2025/10/05/how-im-using-coding-agents-in-september-2025/); [Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/); [Claude Code docs](https://code.claude.com/docs/en/agent-teams) |
| **Report files** | Sub-agents hand off through files (`DATA.md`, `LOGIC.md`) that a later agent reads | Addy Osmani | [Code Agent Orchestra](https://addyosmani.com/blog/code-agent-orchestra/) |
| **AGENTS.md** | A file of standing rules and build instructions that coding agents read on start. Released by OpenAI in August 2025 and donated to the Linux Foundation's Agentic AI Foundation in December 2025, which reports 60,000+ projects using it. | Read by Codex, Cursor, Devin, Copilot, Jules, Gemini CLI and others | [Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation); [OpenAI](https://openai.com/index/agentic-ai-foundation/) |
| **Planner, worker, judge** | Planners (which can recurse) create tasks, workers each do one task and push without coordinating, and a judge decides each cycle whether to continue | Cursor's long-running browser build (vendor-reported: over 1M lines of code, hundreds of concurrent workers) | [Cursor](https://cursor.com/blog/scaling-agents) |

### Lessons reported

- **Isolation first.** "Two teammates editing the same file leads to overwrites. Break the work so each teammate owns a different set of files." ([Claude Code docs](https://code.claude.com/docs/en/agent-teams)). Osmani's rule is "one file, one owner" ([source](https://addyosmani.com/blog/code-agent-orchestra/)).
- **Peer locking breaks at scale.** Cursor's first design, peer agents sharing one locked file, ran 20 agents at the throughput of 2–3: agents held locks too long, failed while holding them, or edited without locking. Flat structures were also risk-averse, and Cursor settled on structure "in the middle" ([Cursor](https://cursor.com/blog/scaling-agents)). Stale locks need a time-to-live or owner check.
- **No orchestrator works until the work stops splitting.** The compiler agents did well while there were many independent failing tests, but "16 agents running didn't help because each was stuck solving the same task" until a GCC oracle split the kernel build ([Anthropic](https://www.anthropic.com/engineering/building-c-compiler)).
- **Fresh context beats long sessions.** "Compaction alone is not enough"; one feature per session was "critical" ([Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). Vincent clears sessions rather than compacting them, after writing state to the plan doc; Armin Ronacher prefers fresh sessions with Markdown notes ([Ronacher](https://lucumr.pocoo.org/2025/7/30/things-that-didnt-work/)).
- **Objective checks are the main quality lever.** "Write extremely high-quality tests", because the agent "will solve whatever problem I give it" ([Anthropic](https://www.anthropic.com/engineering/building-c-compiler)). End-to-end browser testing "dramatically improved performance" ([Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). Claude Code hooks can reject task completion as a gate ([docs](https://code.claude.com/docs/en/agent-teams)).
- **Human review caps useful parallelism.** Willison can review and land one significant change at a time, so he runs in parallel only low-overhead work ([Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/)). Claude Code suggests starting with 3–5 teammates: "Three focused teammates often outperform five scattered ones." ([docs](https://code.claude.com/docs/en/agent-teams)).
- **Turn mistakes into short rules, or better, into tooling.** Huntley adds a "sign" for each recurring mistake ([source](https://ghuntley.com/ralph/)); Every's "compound engineering" turns each bug into a lasting rule ([Every](https://every.to/guides/compound-engineering)). Osmani advises keeping only non-discoverable gotchas, approved line by line, and fixing recurring problems with a lint rule or test first ([source](https://addyosmani.com/blog/agents-md/)).
- **Re-test the harness after a model upgrade.** Yegge reports that his Gas Town orchestrator "fell apart at the seams with Opus 4.7", as the model kept tinkering with Gas Town itself ([Willison](https://simonwillison.net/2026/Aug/4/steve-yegge/), citing [Yegge](https://yegge.ai/essays/the-shape-of-things-to-come/)).
- **Cost scales with agents.** The compiler took about 2,000 sessions over two weeks, about 2B input and 140M output tokens, just under $20,000, for about 100K lines of Rust ([Anthropic](https://www.anthropic.com/engineering/building-c-compiler)). Agent-team token use scales linearly with active teammates ([docs](https://code.claude.com/docs/en/agent-teams)).

---

## Classic roots

Almost every named topology has a 1970s–2000s ancestor. What is new is the component: the worker is now stochastic, driven by natural language, and priced per token. A small bridge literature makes this link explicitly, including [Bădică et al. 2025](https://arxiv.org/abs/2509.02515), [Wang et al. 2026](https://arxiv.org/abs/2604.18133) and [*A Unified Narrative of the Web of Agents*](https://arxiv.org/abs/2507.10644). The mappings below are interpretations, not settled fact.

| Modern pattern | Ancestor | What is new with LLMs |
|---|---|---|
| Shared scratchpad, blackboard agents | Blackboard systems, from [Hearsay-II](https://mas.cs.umass.edu/pub/paper_detail.php/229) (Erman et al., 1980) | Knowledge sources are LLM personas rather than rule modules, and the board holds free text rather than typed hypotheses. Recent systems re-adopt the name: [LbMAS](https://arxiv.org/html/2507.01701v1), [Salemi et al.](https://arxiv.org/abs/2510.01285v2). |
| Shared task lists, lock-file claiming | Tuple spaces, [Linda](https://en.wikipedia.org/wiki/Linda_(coordination_language)) (Gelernter, 1985) | A directory of task files is a tuple space on a filesystem: claiming a task is `in()`, peeking is `rd()`. [CodeCRDT](https://www.arxiv.org/pdf/2510.18893) treats LLM agents as stochastic participants in this pattern. |
| Agents spawning sub-agents and exchanging messages | [Actor model](https://en.wikipedia.org/wiki/Actor_model) (Hewitt, Bishop and Steiger, 1973) | Messages are natural language, so the receiver can misread them, and nothing type-checks the mailbox. |
| Orchestrator-workers | [Contract Net Protocol](https://www.cs.ucf.edu/~lboloni/Teaching/EEL6788_2008/papers/The_Contract_Net_Protocol_Dec-1980.pdf) (Smith, 1980): announce, bid, award | The manager simply assigns; bidding is rare in LLM systems. [arXiv 2506.13590](https://arxiv.org/pdf/2506.13590) cites Contract Net as the foundation for capability negotiation. |
| Tool and agent protocols (MCP, A2A) | KQML, FIPA ACL and [BDI agents](https://users.cs.utah.edu/~tch/notes/refs/Rao-Georgeff1995.pdf) (Rao and Georgeff, 1995) | Capability descriptions are JSON schemas *interpreted by a model* over web transport, instead of formal speech-act semantics. A2A Agent Cards play the role of FIPA directory entries ([arXiv 2604.02369](https://arxiv.org/html/2604.02369v1); [arXiv 2505.02279](https://arxiv.org/pdf/2505.02279)). See [Protocols](Protocols). |
| Agents acting on a user's behalf on the web | [*The Semantic Web*](https://www.w3.org/news/2001/semantic-web-featured-in-scientific-american) (Berners-Lee, Hendler and Lassila, 2001) | The 2001 vision made *data* machine-readable so simple agents could act; LLMs flip this and understand messy human data. Linked data still offers stable identifiers and verifiable facts ([Pitkäranta and Hyvönen](https://arxiv.org/abs/2503.20793)). |
| Supervisor agents, retries | Erlang/OTP supervision trees ([Armstrong, 2003](https://mirror.its.dal.ca/freebsd/distfiles/erlang-doc/r13/armstrong_thesis_2003.pdf)) | A name collision: OTP supervisors restart crashed processes, while LLM supervisors judge output. A hallucination raises no exception, so let-it-crash covers only process failures ([design note](https://kiriketsuki.github.io/agenKic-orKistrator/decisions/process-supervision.html)), and every restart re-runs paid calls. |
| Parallel fan-out and synthesis | [MapReduce](https://research.google/pubs/pub62/) (Dean and Ghemawat, 2004) | The reduce step is itself an LLM call and can drop or invent items. Voting over samples exists only because the worker is nondeterministic; it has no MapReduce counterpart. |
| Idle agents pulling from a queue | Work stealing ([Blumofe and Leiserson, 1999](https://dblp1.uni-trier.de/rec/journals/jacm/BlumofeL99.html)) | Usually work-sharing rather than true stealing. The formal bounds assume cheap, uniform tasks; LLM tasks vary wildly in cost and duration. |
| Lessons files, errata, reflection memory | Blameless postmortems and runbooks ([Google SRE book](https://sre.google/sre-book/postmortem-culture/)) | The lesson is applied by being read into context ([Reflexion](https://arxiv.org/abs/2303.11366)), so it is cheap to add but competes for the context window and can be ignored. |

The genuinely new pressures are natural-language contracts between components, fuzzy tool use, cost per token, finite context windows, nondeterminism and hallucination. Together they move the hard problem from *routing messages correctly*, which classic multi-agent systems solved, to *verifying content*. Patterns respond by reintroducing structure: JSON schemas, templates and fixed report sections, which amounts to a lightweight agent communication language.

---

## Failure modes and anti-patterns

| Finding | What it shows | Source |
|---|---|---|
| **MAST taxonomy** | 14 failure modes in 3 categories from 1,600+ annotated traces across 7 frameworks (MetaGPT, ChatDev, AG2, Magentic-One and others). *System design* about 44% (step repetition 15.7%, unaware of termination 12.4%, disobeying the task spec 11.8%); *inter-agent misalignment* about 32% (reasoning–action mismatch 13.2%, task derailment 7.4%); *task verification* about 24% (incorrect verification 9.1%, missing verification 8.2%). Clearer roles gave +9.4% in ChatDev; an objective verification step gave +15.6%. Multi-agent systems "often show minimal performance gains". | [Cemri et al.](https://arxiv.org/abs/2503.13657) ([project page](https://sky.cs.berkeley.edu/project/mast/)) |
| **Debate versus vote** | Majority voting alone accounts for most of the gains credited to multi-agent debate. More agents help, but more discussion rounds before voting hurt. A counterpoint claims adaptive debate beats voting. | [Choi, Zhu and Li](https://arxiv.org/abs/2508.17536v1); [Kaesberg et al.](https://arxiv.org/html/2502.19130v4); [counterpoint](https://arxiv.org/pdf/2510.12697v1) |
| **Supervisor relay loss** | In LangChain's benchmark, the supervisor lost detail relaying messages ("translation"); forwarding messages directly gave a gain of almost 50%. A single agent's token use grew with each distractor domain. A third-party summary disputes the headline. | [LangChain](https://blog.langchain.com/benchmarking-multi-agent-architectures); [PlushCap](https://www.plushcap.com/content/langchain/blog/langchain-benchmarking-multi-agent-architectures-1) |
| **Context loss** | Two parallel sub-agents made conflicting style assumptions. "Share context, and share full agent traces"; "actions carry implicit decisions". Recommends a single-threaded agent. | [Cognition](https://cognition.com/blog/dont-build-multi-agents) |
| **Context files** | LLM-generated context files cut task success by 2–3% and raised cost by over 20%; developer-written ones raised success by about 4%, at up to 19% extra cost. | [arXiv 2602.11988](https://arxiv.org/abs/2602.11988); [Osmani](https://addyosmani.com/blog/agents-md/) |
| **Self-grading** | Agents grading their own work tend to praise it, so a separate, sceptical evaluator is easier to tune. Models near their perceived context limit wrap up early ("context anxiety"). | [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps) |
| **Research-system failures** | Spawning 50 sub-agents for simple queries; searching without end for sources that don't exist; sub-agents distracting each other; vague delegation causing duplicated work and gaps. | [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system) |
| **Long-running failures** | Building everything at once and running out of context mid-feature; declaring the project finished too early; leaving broken, undocumented state; marking features done without end-to-end tests. | [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) |
| **Unbounded loops** | Loops with badly defined exit conditions run without end and drive up cost; swarms can loop unproductively; handoffs can bounce work back and forth. | [Google](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system); [Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) |

### Cost

- Agents use about 4× the tokens of chat, and multi-agent systems about 15×. On BrowseComp, token usage alone explained about 80% of the variance in performance ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)). A multi-agent setup is partly a way to buy more tokens in parallel, so the task has to be worth it.
- On one app build, a solo Opus 4.5 run took 20 minutes and cost $9; the full three-agent harness took 6 hours and cost $200 ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)).
- The Ralph loop avoids context degradation "at significant token cost" ([Thoughtworks Radar](https://www.thoughtworks.com/en-us/radar/techniques/ralph-loop)).

### Azure's anti-pattern list

From [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns): using a complex pattern when sequential or concurrent would do; adding agents that don't specialise; ignoring the latency of many hops; sharing mutable state between concurrent agents; using deterministic patterns for nondeterministic work, and the reverse; ignoring resource limits when running concurrently; and letting context windows grow as agents accumulate information.

---

## Choosing a pattern

**Start simple.** Every catalogue agrees:

- Anthropic: find the simplest solution and add complexity only when measured results justify it ([source](https://www.anthropic.com/engineering/building-effective-agents)).
- OpenAI: get the most out of a single agent first; split only when instructions get complicated or the agent keeps choosing the wrong tool despite clearer tool descriptions ([source](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)).
- Azure: use the lowest level of complexity that reliably works ([source](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)).

**Then match the task shape.** The disagreement between sources (Anthropic and LangChain reporting gains from multi-agent setups, Cognition advising against them, MAST finding small gains) mostly comes down to the shape of the work.

| Task shape | Fits | Why |
|---|---|---|
| Known, fixed steps | Pipeline, with gates between steps | Predictable and cheap to test |
| Distinct input types | Router | Each handler stays small; easy inputs can go to cheaper models |
| Independent parts, more reading than one context can hold | Fan-out or orchestrator-workers | Each sub-agent gets a clean context; Anthropic's research system beat a single agent by 90.2% on its internal eval |
| Subtasks unknown until run time | Orchestrator-workers | The lead plans at run time; give each worker an objective, an output format and clear boundaries |
| Clear quality criteria | Generator and critic, with an iteration cap | A separate checker beats self-checking (MAST's +15.6%; Anthropic 2026) |
| Tightly coupled work, such as most coding | One agent in a single thread, with files for state across sessions | Parallel parts are few, and split agents make conflicting implicit decisions ([Cognition](https://cognition.com/blog/dont-build-multi-agents); [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)) |
| Many independent coding tasks | Isolated workers (worktrees or containers) claiming from a shared task list, plus tests as the gate | Proven at the scale of a C compiler, while the tasks stay independent |
| Long-running, multi-session work | Fresh context per task, a progress file, a task list and commits | Avoids context rot and premature "done" |
| High-risk or irreversible actions | Human in the loop | Both OpenAI's intervention triggers and Google's pattern call for it |

Re-check the design after every model upgrade: harnesses that helped one model can become unnecessary, or break, with the next.

---

## Further reading

- [Anthropic, *Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024): the workflows-versus-agents split and the five workflow patterns.
- [Anthropic, *How we built our multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system) (2025): orchestrator-workers in production, with costs and failures.
- [Anthropic, *Effective harnesses for long-running agents*](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (2025) and [*Harness design for long-running application development*](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026): files, progress logs and evaluators across sessions.
- [Anthropic, *Building a C compiler*](https://www.anthropic.com/engineering/building-c-compiler): 16 agents, lock files and git, no orchestrator.
- [OpenAI, *A practical guide to building agents*](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) (2025): manager and handoff patterns, guardrails.
- [Google Cloud, *Choose a design pattern for your agentic AI system*](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system): eleven patterns.
- [Microsoft, *AI agent orchestration patterns*](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) (2026): five patterns with aliases and anti-patterns.
- [LangChain, multi-agent docs](https://docs.langchain.com/oss/python/langchain/multi-agent): subagents, handoffs, skills and router compared.
- [Cognition, *Don't Build Multi-Agents*](https://cognition.com/blog/dont-build-multi-agents) (2025): the case for a single thread.
- [Cursor, *Scaling long-running autonomous coding*](https://cursor.com/blog/scaling-agents) (2026): from peer locking to planners, workers and a judge.
- [Geoffrey Huntley, *Ralph*](https://ghuntley.com/ralph/) (2025): the fixed-prompt loop.
- [Claude Code, agent teams](https://code.claude.com/docs/en/agent-teams): shared task lists and mailboxes on plain files.
- [Addy Osmani, *The Code Agent Orchestra*](https://addyosmani.com/blog/code-agent-orchestra/) and [on AGENTS.md](https://addyosmani.com/blog/agents-md/): practical limits on parallel agents and context files.
- [Cemri et al., *Why Do Multi-Agent LLM Systems Fail?*](https://arxiv.org/abs/2503.13657): the MAST taxonomy.
- [Bădică et al., *Contemporary Agent Technology: LLM-Driven Advancements vs Classic Multi-Agent Systems*](https://arxiv.org/abs/2509.02515) (2025): a critical comparison with classic MAS.

---

**See also:** [Agent](Agent) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Evaluation](Evaluation) · [Agent Applications](Applications) · [Glossary](Glossary)

*Last reviewed: November 2026*
