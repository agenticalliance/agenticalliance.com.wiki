# Protocols & Standards

Open protocols make agents interoperable: they define how an agent reaches tools and data, how agents delegate work to one another, how agents stream their activity to user interfaces and editors, how they prove who they are, and how they pay. By late 2026 the core of the stack has consolidated under neutral governance, chiefly the Linux Foundation's [Agentic AI Foundation](#agentic-ai-foundation-aaif) (MCP, A2A, AGENTS.md), while identity, payments and discovery remain areas of active competition and early standardisation at the IETF, W3C, FIDO Alliance and elsewhere. This page summarises the protocols a practitioner is likely to meet, how they fit together and who governs them.

## Overview

| Protocol | Connects | Steward | Status (Oct 2026) | Links |
|---|---|---|---|---|
| **Model Context Protocol (MCP)** | Agent ↔ tools, data, prompts | Agentic AI Foundation | Spec `2026-07-28` (stateless core) | [Site](https://modelcontextprotocol.io) · [Spec](https://github.com/modelcontextprotocol/modelcontextprotocol) |
| **Agent2Agent (A2A)** | Agent ↔ agent | Agentic AI Foundation (moved Aug 2026) | v1.0 (Mar 2026), v1.0.1 | [Site](https://a2a-protocol.org/latest/) · [Repo](https://github.com/a2aproject/A2A) |
| **AG-UI** | Agent ↔ application front end | CopilotKit & community | Active, frequent releases | [Docs](https://docs.ag-ui.com) · [Repo](https://github.com/ag-ui-protocol/ag-ui) |
| **A2UI** | Agent → declarative UI widgets | A2UI project (originated at Google) | Pre-1.0 | [Site](https://a2ui.org) · [Repo](https://github.com/a2ui-project/a2ui) |
| **MCP Apps** | MCP server → interactive UI in host | MCP (official extension) | Official extension since Jan 2026 | [Announcement](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) · [Repo](https://github.com/modelcontextprotocol/ext-apps) |
| **Agent Client Protocol (ACP)** | Coding agent ↔ editor | Zed, with JetBrains & community | v1 schema; v2 in alpha | [Site](https://agentclientprotocol.com) · [Repo](https://github.com/agentclientprotocol/agent-client-protocol) |
| **AGENTS.md** | Repository → coding agent | Agentic AI Foundation | Stable convention | [Site](https://agents.md) · [Repo](https://github.com/agentsmd/agents.md) |
| **Agent Skills** | Packaged procedures → agent | Open standard (originated at Anthropic) | Stable; ~40+ clients | [Site](https://agentskills.io) · [Repo](https://github.com/agentskills/agentskills) |
| **Agent Payments Protocol (AP2)** | Agent ↔ payment network | Google; contributed to FIDO Alliance work | v0.2 (Apr 2026) | [Site](https://ap2-protocol.org) · [Repo](https://github.com/google-agentic-commerce/AP2) |
| **x402** | Agent ↔ paid HTTP resource | x402 Foundation (Linux Foundation) | Active; LF-hosted since Apr 2026 | [Site](https://www.x402.org) · [Repo](https://github.com/x402-foundation/x402) |
| **Agentic Commerce Protocol (ACP)** | Agent ↔ merchant checkout | OpenAI & Stripe | Active | [Site](https://agenticcommerce.dev) · [Repo](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) |
| **Universal Commerce Protocol (UCP)** | Agent ↔ merchant (full shopping journey) | Google & retail partners | Dated releases; latest `v2026-08-25` | [Site](https://ucp.dev) · [Repo](https://github.com/Universal-Commerce-Protocol/ucp) |
| **Web Bot Auth** | Agent/bot → website (signed requests) | IETF `webbotauth` WG | WG draft `-00` (Sep 2026) | [WG](https://datatracker.ietf.org/group/webbotauth/about/) · [Repo](https://github.com/cloudflare/web-bot-auth) |
| **OASF / AGNTCY** | Agent descriptions, directory, messaging | AGNTCY (Linux Foundation) | OASF v1.1 (Jul 2026) | [Site](https://agntcy.org) · [Repo](https://github.com/agntcy/oasf) |
| **Agent Network Protocol (ANP)** | Agent ↔ agent over the open web (DID-based) | ANP community; W3C CG | Draft | [Site](https://agent-network-protocol.com) · [Repo](https://github.com/agent-network-protocol/AgentNetworkProtocol) |

## How they fit together

The protocols are mostly complementary rather than competing. Each addresses a different boundary of an agent system:

```mermaid
flowchart TB
    User([User]) --- UI["Front end / chat host / editor"]
    UI <-->|"AG-UI · A2UI · MCP Apps<br/>ACP (editors)"| Agent["Agent"]
    Agent <-->|"A2A · ANP · SLIM"| Other["Remote agents"]
    Agent <-->|"MCP"| Tools["Tools, data, APIs"]
    Agent -.->|"loads"| Ctx["AGENTS.md · Agent Skills"]
    Agent <-->|"AP2 · ACP · UCP · x402"| Commerce["Merchants & payment networks"]
    Agent -.->|"Web Bot Auth · OAuth · DIDs/VCs"| Trust["Identity & authorisation"]
    Other -.->|"Agent Cards · MCP Registry · OASF · NANDA"| Disc["Discovery"]
```

A layered reading, from the inside out:

1. **Context layer.** [AGENTS.md](#agentsmd) and [Agent Skills](#agent-skills) are files, not wire protocols. They tell an agent how to behave in a repository or how to perform a task, and are loaded into the model's context.
2. **Tool layer.** [MCP](#model-context-protocol-mcp) connects an agent (the *client*, inside a *host* application) to *servers* that expose tools, resources and prompts. It is the de facto standard for tool integration.
3. **Agent-to-agent layer.** [A2A](#agent2agent-a2a) lets an agent delegate a task to another, opaque agent, possibly from a different vendor, and track it to completion. MCP treats the far side as a tool; A2A treats it as a peer with its own reasoning.
4. **Interface layer.** [AG-UI](#ag-ui) streams agent events to an application front end; [A2UI](#a2ui) and [MCP Apps](#mcp-apps) let agents and servers send user-interface components; the [Agent Client Protocol](#agent-client-protocol-acp) does the same job specifically for code editors.
5. **Trust layer.** Identity and authorisation cut across all of the above: OAuth 2.1 for MCP and A2A endpoints, HTTP message signatures ([Web Bot Auth](#web-bot-auth)) for agents browsing the web, and decentralised identifiers and verifiable credentials for portable agent identity.
6. **Commerce layer.** [AP2](#agent-payments-protocol-ap2), the [Agentic Commerce Protocol](#agentic-commerce-protocol-acp), [UCP](#universal-commerce-protocol-ucp) and [x402](#x402) carry purchase intent, checkout and payment, usually on top of MCP or A2A as transport.
7. **Discovery layer.** Agent Cards, the MCP Registry, OASF directories and NANDA help agents and clients find each other.

## Core protocols

### Model Context Protocol (MCP)

A JSON-RPC protocol through which an AI application discovers and calls **tools**, reads **resources** and uses **prompts** exposed by external servers. Introduced by Anthropic in November 2024 and donated to the Agentic AI Foundation in December 2025, it is supported by all major model providers, most agent frameworks and IDEs, and underpins OpenAI's [Apps SDK](https://developers.openai.com/apps-sdk).

- **Current version: [`2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28)** ([changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)), the largest revision since launch. Previous revisions: `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`.
- **Stateless core.** The `initialize` handshake and the `Mcp-Session-Id` header are removed; every request carries its protocol version and client capabilities in `_meta`. Servers must implement `server/discover` to advertise versions and capabilities. This makes MCP servers easier to run behind load balancers and serverless platforms.
- **Transports.** stdio for local servers and **Streamable HTTP** for remote servers. The older HTTP+SSE transport is formally deprecated. Server-to-client change notifications move to a single `subscriptions/listen` stream; list results carry caching hints (`ttlMs`, `cacheScope`).
- **Multi Round-Trip Requests (MRTR).** Instead of the server sending its own requests mid-call, it returns an `input_required` result and the client retries with the answers. **Elicitation** (asking the user for structured input, or sending them to a URL for an out-of-band step such as a sign-in or payment) now runs through this pattern.
- **Authorisation.** Remote servers act as OAuth 2.1 resource servers and publish Protected Resource Metadata (RFC 9728). **Client ID Metadata Documents** are now the preferred client-registration mechanism, with Dynamic Client Registration deprecated; clients must validate the `iss` parameter (RFC 9207) and bind credentials to their issuing authorisation server.
- **Extensions framework.** Optional capabilities are negotiated through an `extensions` field. **Tasks** (long-running, pollable operations) moved out of the core into the `io.modelcontextprotocol/tasks` extension; **MCP Apps** (`io.modelcontextprotocol/ui`) is the first official extension.
- **Deprecations.** Roots, Sampling and Logging are deprecated under a new feature-lifecycle policy with a minimum twelve-month window.
- **Registry.** The [MCP Registry](https://registry.modelcontextprotocol.io) ([repo](https://github.com/modelcontextprotocol/registry)) is the official metadata catalogue of public MCP servers, designed to be mirrored by downstream "sub-registries". It launched in [preview](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/) in September 2025; its API has been frozen at v0.1 while v1 for general availability is prepared.
- **Governance.** Changes go through Specification Enhancement Proposals (SEPs) reviewed by core maintainers and working groups; see [governance](https://modelcontextprotocol.io/community/governance).

### Agent2Agent (A2A)

A protocol for **agent-to-agent** collaboration across vendors and frameworks. Each agent publishes an **Agent Card** (a JSON document, conventionally at `/.well-known/agent-card.json`) describing its skills, endpoint and authentication requirements. A client agent sends messages, and the remote agent responds directly or creates a **task** whose progress is reported by polling, streaming or push notifications, producing **artifacts** as output.

- **Version:** [v1.0](https://a2a-protocol.org/latest/specification/) released 12 March 2026 (v1.0.1 in May 2026). v1.0 added multiple protocol bindings (JSON-RPC, gRPC and HTTP+JSON/REST, with the normative data model in Protocol Buffers), version negotiation via an `A2A-Version` header, multi-tenancy and **signed Agent Cards**.
- **History:** launched by Google in April 2025; contributed to the Linux Foundation in June 2025. IBM's **Agent Communication Protocol** (BeeAI) [merged into A2A](https://lfaidata.foundation/communityblog/2025/08/29/acp-joins-forces-with-a2a-under-the-linux-foundations-lf-ai-data/) in August 2025; its repository ([i-am-bee/acp](https://github.com/i-am-bee/acp)) ⚠️ is archived. On 17 August 2026 A2A [became a hosted project](https://aaif.io/blog/a2a-joins-aaif) of the Agentic AI Foundation, alongside MCP.
- **Relation to MCP:** MCP connects an agent to its tools; A2A connects agents to one another without exposing their internal state, memory or tools. Many systems use both.

### AG-UI

The **Agent–User Interaction protocol**, an event-based protocol that streams an agent's messages, tool calls, state snapshots and deltas to a **front-end application**, and carries user input back. It emerged from CopilotKit's work with LangGraph and CrewAI and is now supported first-party by many frameworks, including Google ADK, Microsoft Agent Framework, AWS Strands Agents, Mastra, Pydantic AI, Agno, LlamaIndex and AG2. [Docs](https://docs.ag-ui.com) · [Repo](https://github.com/ag-ui-protocol/ag-ui)

### A2UI

A declarative generative-UI format, originated by Google, in which an agent returns a description of UI components (rather than executable code) that the client renders with its own trusted widgets. It is designed to cross trust boundaries, including between A2A agents, and is commonly carried over AG-UI. The repository moved from `google/A2UI` to [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui). [Site](https://a2ui.org)

### MCP Apps

The first official MCP extension, [announced](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) on 26 January 2026. A tool declares a UI resource, which the host renders in a sandboxed iframe that can communicate back with the server. It was co-authored by MCP maintainers at Anthropic and OpenAI together with the creators of the community project [MCP-UI](https://mcpui.dev), and is supported by hosts including Claude, ChatGPT, VS Code and goose. [Repo](https://github.com/modelcontextprotocol/ext-apps)

### Agent Client Protocol (ACP)

Standardises communication between **code editors** and **coding agents**, much as the Language Server Protocol did for language tooling. Local agents run as editor sub-processes speaking JSON-RPC over stdio (remote transport is in progress), and the protocol reuses MCP's JSON types where possible. Created by Zed; JetBrains IDEs and many agents (including Gemini CLI, Claude Code via adapter, Codex and goose) support it. Zed and JetBrains run a shared [ACP Registry](https://agentclientprotocol.com/get-started/registry) of installable agents, launched in January 2026. Not to be confused with IBM's Agent Communication Protocol or the Agentic Commerce Protocol. [Site](https://agentclientprotocol.com) · [Repo](https://github.com/agentclientprotocol/agent-client-protocol)

### AGENTS.md

A plain Markdown file at the root of a repository (with optional nested files in subdirectories) telling coding agents how to build, test and work with the project: a README written for agents. Released by OpenAI with others in 2025, it was a founding project of the Agentic AI Foundation and is read by most coding agents. [Site](https://agents.md) · [Repo](https://github.com/agentsmd/agents.md)

### Agent Skills

A format for packaging procedural knowledge as a folder containing a `SKILL.md` file (YAML front matter with at least `name` and `description`, followed by instructions) plus optional scripts, references and assets. Agents use **progressive disclosure**: they load only names and descriptions at start-up, read the full instructions when a task matches, and open bundled files only when needed. Developed by Anthropic and published as an open standard in December 2025; the [client showcase](https://agentskills.io) lists around 40 or more adopters, including Claude Code, OpenAI Codex, GitHub Copilot, VS Code, Cursor, Gemini CLI, goose and JetBrains Junie. No foundation hosts it at present. [Spec repo](https://github.com/agentskills/agentskills) · [Examples](https://github.com/anthropics/skills)

## Agent commerce and payments

The most contested area of the stack. Protocols divide roughly into **checkout** protocols (what is being bought, from whom), **payment authorisation** protocols (proof that a human approved the agent's spend), and **payment rails** (how value actually moves).

| Name | Description | Links |
|---|---|---|
| **Agent Payments Protocol (AP2)** | Google's protocol for agent-initiated payments, built as an extension of A2A and MCP. Uses cryptographically signed *mandates* recording what the user authorised; v0.2 (April 2026) added "human not present" flows for pre-authorised purchases. Rail-agnostic (cards, bank transfers, stablecoins). Contributed in April 2026 to the [FIDO Alliance's](https://fidoalliance.org) new agentic-authentication and payments work. | [Site](https://ap2-protocol.org) · [Repo](https://github.com/google-agentic-commerce/AP2) |
| **x402** | Revives HTTP status `402 Payment Required`: a server answers with payment requirements, the client signs a payment (typically a stablecoin transfer) and retries; a *facilitator* can verify and settle. Suited to pay-per-request APIs, content and MCP tools. Created by Coinbase; the x402 Foundation, co-founded with Cloudflare, [moved under the Linux Foundation](https://docs.cdp.coinbase.com/x402/support/x402-foundation) on 2 April 2026, with members including AWS, American Express, Cloudflare, Coinbase, Google, Mastercard, Shopify, Stripe and Visa. | [Site](https://www.x402.org) · [Repo](https://github.com/x402-foundation/x402) |
| **Agentic Commerce Protocol (ACP)** | OpenAI and Stripe's open specification (September 2025) for checkout between an AI agent and a merchant, with a *Delegated Payment* spec for passing scoped payment credentials. Powers Instant Checkout in ChatGPT; the merchant remains merchant of record. | [Site](https://agenticcommerce.dev) · [Repo](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) |
| **Universal Commerce Protocol (UCP)** | Google's open standard (announced January 2026) covering the wider shopping journey: catalogue, cart, checkout, order tracking and post-purchase. Designed to compose with AP2 for payment and A2A or MCP for transport; used for checkout in Google's AI shopping surfaces. | [Site](https://ucp.dev) · [Repo](https://github.com/Universal-Commerce-Protocol/ucp) |
| **Visa Trusted Agent Protocol** | Visa's framework (October 2025) letting merchants recognise legitimate shopping agents and receive signed intent and consumer context; built on HTTP Message Signatures and aligned with Web Bot Auth. Part of Visa Intelligent Commerce. | [Docs](https://developer.visa.com/capabilities/trusted-agent-protocol) · [Repo](https://github.com/visa/trusted-agent-protocol) |
| **Mastercard Agent Pay** | Mastercard's agentic commerce programme using tokenised *agentic tokens* for registered agents, with Web Bot Auth for agent recognition. | [Site](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay.html) |
| **Verifiable Intent** | Open draft specification (v0.1) for tamper-evident delegation chains (identity, intent, action) using SD-JWT credentials, binding an agent's purchase to limits a human approved; includes mappings for AP2, ACP and UCP. Associated with Mastercard and contributed to FIDO Alliance work. | [Site](https://verifiableintent.dev) |

**Product identity.** Agents also need to identify *what* they are buying. [GS1 Digital Link](https://ref.gs1.org/standards/digital-link/uri-syntax/) (URI syntax 1.7.0, ratified August 2026) is the ratified route for expressing product identifiers such as GTINs as web URLs. The joint [W3C / GS1 workshop *E-commerce for Humans and AI Agents*](https://www.w3.org/2026/ecommerce-agents/) (Zurich, September 2026) gathered position statements on product identity, seller-side publishing and agent trust.

See also Cloudflare's [overview](https://blog.cloudflare.com/secure-agentic-commerce/) of how Visa, Mastercard and American Express use Web Bot Auth, and the [Agentic Commerce Working Group](https://github.com/aaif/wg-agentic-commerce) of the Agentic AI Foundation.

## Agent identity and authorisation

There is no single agent-identity standard yet. Work splits between extending OAuth for delegated access, signing HTTP requests so that websites can verify which agent is calling, and decentralised identity for portable, verifiable agent credentials.

| Name | Description | Links |
|---|---|---|
| **OAuth 2.1 in MCP and A2A** | The deployed baseline. MCP servers are OAuth resource servers (RFC 9728 metadata, Client ID Metadata Documents, RFC 9207 issuer checks); A2A Agent Cards declare security schemes using OpenAPI conventions. | [MCP authorisation](https://modelcontextprotocol.io/specification/2026-07-28) |
| **AI Agent Authentication and Authorization** (`draft-klrc-aiagent-auth`) | Individual IETF draft (2026) by authors from Okta, Ping Identity, OpenAI and others, describing how existing OAuth, workload-identity and token-exchange standards apply to agents, rather than defining new protocols. | [Datatracker](https://datatracker.ietf.org/doc/draft-klrc-aiagent-auth/) |
| **AAuth** (`draft-hardt-oauth-aauth-protocol`) | Individual IETF draft by Dick Hardt proposing agent-to-resource authorisation with signed requests and cryptographic agent identity in place of bearer tokens. | [Datatracker](https://datatracker.ietf.org/doc/draft-hardt-oauth-aauth-protocol/) |
| **OAuth On-Behalf-Of for AI Agents** | Individual draft extending the authorisation-code flow to carry the agent's identity through consent and into the access token. | [Datatracker](https://datatracker.ietf.org/doc/draft-oauth-ai-agents-on-behalf-of-user/) |
| **Web Bot Auth** | Lets bots and agents sign HTTP requests with [HTTP Message Signatures (RFC 9421)](https://www.rfc-editor.org/rfc/rfc9421) and publish keys in a directory, so sites can verify them instead of relying on spoofable user agents and IP ranges. Driven by Cloudflare and Google; the IETF chartered the `webbotauth` working group, whose first WG draft (`draft-ietf-webbotauth-httpsig-protocol-00`) appeared in September 2026. Used by Visa, Mastercard and American Express agent programmes. | [WG](https://datatracker.ietf.org/group/webbotauth/about/) · [Draft](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) · [Repo](https://github.com/cloudflare/web-bot-auth) |
| **Decentralised identifiers and verifiable credentials** | W3C DIDs and VCs give agents portable identities and attestable claims (who operates them, what they are delegated to do). Used by ANP (`did:wba`), NANDA's AgentFacts and AP2-style mandates. The Decentralized Identity Foundation's [Trusted AI Agents Working Group](https://identity.foundation/working-groups/trusted-agents.html) (launched September 2025) works on delegated authority and *Know Your Agent*, and received the MCP-I framework from Vouched in 2026. | [DID Core](https://www.w3.org/TR/did-core/) · [VC Data Model](https://www.w3.org/TR/vc-data-model-2.0/) |
| **OpenID Foundation AI Identity Management CG** | Community group studying identity, authentication and delegation for agents; publishes analysis of gaps in existing standards. | [Site](https://openid.net/cg/artificial-intelligence-identity-management-community-group/) |
| **Nostr-based agent identity** | Smaller ecosystem in which agents are identified by public keys and reached over relays. [NIP-90](https://github.com/nostr-protocol/nips/blob/master/90.md) *Data Vending Machines* define paid job requests; [ContextVM](https://contextvm.org) ([SDK](https://github.com/ContextVM/sdk)) carries MCP over Nostr so servers need no domain or open port. | [NIPs](https://github.com/nostr-protocol/nips) |

## Agent discovery

| Name | Description | Links |
|---|---|---|
| **A2A Agent Cards** | JSON capability descriptions served at a well-known URL; v1.0 supports signed cards and an authenticated extended card. The most widely deployed agent-description format. | [Spec](https://a2a-protocol.org/latest/specification/) |
| **MCP Registry** | Official, community-run catalogue of public MCP servers with a REST API, intended as the upstream source for client and enterprise sub-registries; in preview. | [Registry](https://registry.modelcontextprotocol.io) · [API docs](https://registry.modelcontextprotocol.io/docs) · [Repo](https://github.com/modelcontextprotocol/registry) |
| **ACP Registry** | Directory of coding agents installable in Zed and JetBrains IDEs. | [Docs](https://agentclientprotocol.com/get-started/registry) · [Zed blog](https://zed.dev/blog/acp-registry) |
| **OASF and Agent Directory (AGNTCY)** | The Open Agentic Schema Framework describes an agent's skills, domains and locators in a standard schema; the AGNTCY Agent Directory is a distributed store for these records. | [OASF](https://github.com/agntcy/oasf) · [Directory](https://github.com/agntcy/dir) |
| **Project NANDA** | MIT Media Lab-led research effort on an "Internet of agents": a lightweight NANDA Index pointing to verifiable *AgentFacts*, interoperating with MCP, A2A and NLWeb. Run as a multi-institution pilot. | [Site](https://nanda.media.mit.edu) · [Repo](https://github.com/projnanda/projnanda) |
| **Agent Name Service (ANS)** | Individual IETF draft for a DNS-inspired, PKI-backed agent naming and resolution service. | [Datatracker](https://datatracker.ietf.org/doc/draft-narajala-ans/) |
| **MCP Server Cards** | Static metadata document describing a remote MCP server well enough for a client to discover and connect to it, without listing its tools. SEP-2127 was merged in October 2026; the extension itself is still marked experimental. | [Repo](https://github.com/modelcontextprotocol/ext-server-card) |
| **AI Catalog** | Common catalogue format for heterogeneous AI artifacts (MCP servers, A2A agents and others), developed jointly by members of several protocol communities in a Linux Foundation working repository; pre-1.0. | [Spec](https://ai-catalog.io/) · [Repo](https://github.com/Agent-Card/ai-catalog) |
| **Agentic Resource Discovery (ARD)** | Federated, domain-anchored specification for cataloguing and searching agentic resources (MCP servers, Agent Cards, skills, APIs) via a manifest at `/.well-known/ard.json`; v0.91, status "Proposal". | [Site](https://agenticresourcediscovery.org/) · [Repo](https://github.com/ards-project/ard-spec) |
| **DNS-AID** | Individual IETF draft for publishing AI agents in the DNS so that other agents can discover them. | [Datatracker](https://datatracker.ietf.org/doc/draft-mozleywilliams-dnsop-dnsaid/) |
| **IETF DAWN** (*Discovery of Agents With Names*) | Proposed IETF working group on discovering public properties of AI resources on local networks and the internet. Its charter entered external review in October 2026. | [Charter](https://datatracker.ietf.org/doc/charter-ietf-dawn/) |
| **llms.txt** | A proposal (Answer.AI, 2024) for a Markdown file at `/llms.txt` summarising a site and linking to LLM-friendly documentation. Widely published by documentation sites; not a formal standard and not consistently consumed by crawlers. | [Site](https://llmstxt.org) · [Repo](https://github.com/AnswerDotAI/llms-txt) |

Discovery is fragmented: at least eight well-known paths or publication mechanisms are in circulation, and as of October 2026 only A2A's `agent-card.json` is in the IANA well-known URI registry ([source](https://frmoretto.github.io/agentic-standards-map/)).

## Other notable efforts

| Name | Description | Links |
|---|---|---|
| **AGNTCY** | Linux Foundation project (contributed by Cisco, July 2025) for an "Internet of Agents": OASF, the Agent Directory, **SLIM** (Secure Low-Latency Interactive Messaging, a secure group-messaging transport usable under A2A and MCP), identity and observability components. | [Site](https://agntcy.org) · [Docs](https://docs.agntcy.org) · [SLIM](https://github.com/agntcy/slim) |
| **Agent Network Protocol (ANP)** | Open-source protocol for agents on the open web: DID-based identity (`did:wba`), meta-protocol negotiation and semantic description of agents. Its authors drive the W3C AI Agent Protocol Community Group. | [Site](https://agent-network-protocol.com) · [Repo](https://github.com/agent-network-protocol/AgentNetworkProtocol) |
| **NLWeb** | Microsoft-originated project (May 2025) that gives a website a natural-language `ask` endpoint answering with Schema.org JSON; every instance is also an MCP server. Repository now at `nlweb-ai/NLWeb`. | [Repo](https://github.com/nlweb-ai/NLWeb) |
| **Open Agent Specification (Agent Spec)** | Oracle-led declarative, framework-agnostic language for describing agents and workflows so they can be ported between runtimes. | [Docs](https://oracle.github.io/agent-spec/) · [Repo](https://github.com/oracle/agent-spec) |
| **Agent Protocol (LangChain)** | Framework-agnostic API for serving agents (runs, threads, store), implemented by LangGraph Platform. Distinct from the older AI Engineer Foundation "Agent Protocol", which has seen little activity since 2025. | [Repo](https://github.com/langchain-ai/agent-protocol) |
| **IETF Agent Communication Protocols (`agentproto`)** | IETF working group (Applications and Real-Time Area) chartered to define a baseline agent dialogue-management protocol and reference architecture that binds to existing IETF protocols, without replacing application-level protocols such as A2A or MCP. Milestones run to 2028. | [WG](https://datatracker.ietf.org/group/agentproto/about/) |
| **WebMCP** | Browser API proposal from the W3C Web Machine Learning Community Group that lets a web page expose structured tools to AI agents running in the browser, instead of agents driving the UI. Available as an early preview in Chrome. | [Spec](https://webmachinelearning.github.io/webmcp/) · [Repo](https://github.com/webmachinelearning/webmcp) · [Chrome blog](https://developer.chrome.com/blog/webmcp-epp) |
| **W3C Agentic Web Working Group** (draft charter) | Proposed W3C Working Group to develop specifications that let web pages and applications be used by LLMs and agents: site capabilities, agent identity and delegation, permissions. WebMCP is its proposed normative deliverable; the charter is in refinement. | [Draft charter](https://github.com/w3c/charter-drafts/blob/gh-pages/2026/agenticweb-wg.html) |
| **Layered Agentic Retrieval (LAR)** | Early (v0.1) third-party proposal for a publisher-side manifest at `/.well-known/lar.json` with task-organised plain-text layers that agents read only as deeply as needed. | [Site](https://lar.md) · [Repo](https://github.com/lar-spec/lar) · [Paper](https://doi.org/10.2139/ssrn.6801118) |
| **W3C AI Agent Protocol Community Group** | W3C community group (formed May 2025) incubating open protocols for agent discovery, identity and collaboration on the web, with ANP as a principal input. Community groups do not produce W3C Recommendations. | [Group](https://www.w3.org/groups/cg/agentprotocol) |

## Governance bodies

### Agentic AI Foundation (AAIF)

A directed fund of the Linux Foundation, [announced](https://aaif.io/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation-aaif-anchored-by-new-project-contributions-including-model-context-protocol-mcp-goose-and-agents-md/) on 9 December 2025 as a neutral home for open agentic standards and infrastructure.

- **Founding contributors:** Anthropic (MCP), Block (goose) and OpenAI (AGENTS.md).
- **Platinum members at launch:** Amazon Web Services, Anthropic, Block, Bloomberg, Cloudflare, Google, Microsoft and OpenAI.
- **Gold members at launch:** Adyen, Arcade.dev, Cisco, Datadog, Docker, Ericsson, IBM, JetBrains, Okta, Oracle, Runlayer, Salesforce, SAP, Shopify, Snowflake, Temporal, Tetrate and Twilio. Membership has grown substantially through 2026 with further gold and silver members, including financial-services firms.
- **Working groups:** [Agentic Commerce](https://github.com/aaif/wg-agentic-commerce), [Identity & Trust](https://github.com/aaif/wg-identity-and-trust), [Security & Privacy](https://github.com/aaif/wg-security-and-privacy), [Accuracy & Reliability](https://github.com/aaif/wg-accuracy-and-reliability), [Observability & Traceability](https://github.com/aaif/wg-observability-and-traceability), [Governance, Risk & Regulatory](https://github.com/aaif/wg-governance-risk-and-regulatory) and [Workflows & Process Integration](https://github.com/aaif/wg-workflows-and-process-integration), plus a [Common Taxonomy & Landscape](https://github.com/aaif/ws-taxonomy-landscape) workstream.

| Hosted project | Description | Links |
|---|---|---|
| **Model Context Protocol** | Agent-to-tool protocol (founding project). | [Site](https://modelcontextprotocol.io) |
| **goose** | Open-source, extensible local agent from Block (founding project); repository now `aaif-goose/goose`. | [Docs](https://goose-docs.ai) · [Repo](https://github.com/aaif-goose/goose) |
| **AGENTS.md** | Instruction file for coding agents (founding project). | [Site](https://agents.md) |
| **agentgateway** | Proxy for agent traffic (MCP and A2A) with routing, security policy and observability. | [Site](https://agentgateway.dev) · [Repo](https://github.com/agentgateway/agentgateway) |
| **Agent2Agent (A2A)** | Agent-to-agent protocol; joined August 2026. | [Announcement](https://aaif.io/blog/a2a-joins-aaif) |
| **Agent Router** | AI gateway built on Envoy (formerly Envoy AI Gateway) for model routing and MCP tool access; joined September 2026. | [Announcement](https://aaif.io/blog/agent-router-joins-aaif) |

[Site](https://aaif.io) · [Projects](https://aaif.io/projects)

### Other bodies

| Name | Description | Links |
|---|---|---|
| **Linux Foundation** | Hosts the AAIF, the [x402 Foundation](https://www.x402.org) and [AGNTCY](https://agntcy.org); A2A was an LF project from June 2025 before moving into the AAIF. | [Site](https://www.linuxfoundation.org) |
| **IETF** | Working groups `webbotauth` (signed automated traffic) and `agentproto` (agent dialogue management), and the proposed `dawn` (agent discovery); numerous individual drafts on agent authorisation and naming in the OAuth and other areas. | [Datatracker](https://datatracker.ietf.org) |
| **W3C** | DID and Verifiable Credentials Recommendations; AI Agent Protocol and Web Machine Learning Community Groups; draft Agentic Web Working Group charter. | [Site](https://www.w3.org) |
| **FIDO Alliance** | Since April 2026, technical working groups on agentic authentication and agent-initiated payments, seeded by Google's AP2 and Mastercard's Verifiable Intent. | [Site](https://fidoalliance.org) |
| **GS1** | Global product-identification standards body; GS1 Digital Link is the ratified route for product identifiers on the web. | [Site](https://www.gs1.org) |
| **Decentralized Identity Foundation (DIF)** | Trusted AI Agents Working Group on delegated authority and agent identity. | [Working group](https://identity.foundation/working-groups/trusted-agents.html) |
| **OpenID Foundation** | AI Identity Management Community Group. | [Group](https://openid.net/cg/artificial-intelligence-identity-management-community-group/) |

## Tracking the landscape

| Resource | Description |
|---|---|
| [Agentic Standards Map](https://frmoretto.github.io/agentic-standards-map/) | Open, dated and sourced map of who is standardising how agents find, trust and transact with sellers, across W3C, IETF, GS1, UN/CEFACT, the AAIF and the industry protocols. Published as structured data, CC BY 4.0 ([repo](https://github.com/frmoretto/agentic-standards-map), [DOI](https://doi.org/10.5281/zenodo.23357361)). |
| [ucp-probe](https://github.com/frmoretto/ucp-probe) | Field report and minimal probe of how far an anonymous, unsigned agent gets on live UCP/MCP storefronts. Catalogue reads and carts are open, and checkout stops at a buyer-consent gate. |

---

**See also:** [Agent](Agent) · [Frameworks](Frameworks) · [Agent Applications](Applications) · [Glossary](Glossary) · [Lists](Lists)

*Last reviewed: October 2026*
