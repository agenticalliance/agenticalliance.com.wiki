# Protocols & Standards

Open protocols are emerging to make agents interoperable. They let agents connect to tools and data, talk to each other, and integrate with user interfaces and developer tools.

## Overview

| Protocol | Connects | Steward | Links |
|---|---|---|---|
| **Model Context Protocol (MCP)** | Agent ↔ tools & data | Agentic AI Foundation (Linux Foundation) | [Site](https://modelcontextprotocol.io) · [Spec](https://github.com/modelcontextprotocol/modelcontextprotocol) |
| **Agent2Agent (A2A)** | Agent ↔ agent | Linux Foundation | [Site](https://a2a-protocol.org/) · [Repo](https://github.com/a2aproject/A2A) |
| **AG-UI** | Agent ↔ user interface | CopilotKit & community | [Docs](https://docs.ag-ui.com) · [Repo](https://github.com/ag-ui-protocol/ag-ui) |
| **Agent Client Protocol (ACP)** | Agent ↔ code editor | Zed & community | [Site](https://agentclientprotocol.com) · [Repo](https://github.com/agentclientprotocol/agent-client-protocol) |
| **AGENTS.md** | Repository ↔ coding agent | Agentic AI Foundation | [Site](https://agents.md) · [Repo](https://github.com/agentsmd/agents.md) |
| **Agent Skills** | Packaged capabilities ↔ agent | Open standard (originated at Anthropic) | [Site](https://agentskills.io) · [Examples](https://github.com/anthropics/skills) |

## Descriptions

### Model Context Protocol (MCP)
A client–server protocol through which an AI application discovers and calls **tools**, reads **resources** and uses **prompts** exposed by external servers. It has become the de facto standard for tool integration and is supported by most major model providers and agent frameworks.

### Agent2Agent (A2A)
A protocol for **agent-to-agent** communication across vendors and frameworks. Agents publish an *Agent Card* describing their capabilities, and exchange tasks and messages over HTTP. It complements MCP: MCP connects an agent to its tools, while A2A connects agents to one another.

### AG-UI
An event-based protocol that streams an agent's state, messages and tool calls to a **front-end application**, so agents can be embedded in interactive user interfaces.

### Agent Client Protocol (ACP)
Standardises communication between **code editors** and **coding agents**, much as the Language Server Protocol did for language tooling. Any compliant agent can then work inside any compliant editor.

### AGENTS.md
A plain Markdown file at the root of a repository that tells coding agents how to build, test and work with the project. Think of it as a README written for agents.

### Agent Skills
A format for packaging instructions, scripts and resources into folders that agents load on demand, so they gain specialised capabilities without carrying them in context permanently.

## Governance

The [Agentic AI Foundation (AAIF)](https://aaif.io), under the Linux Foundation, provides neutral governance for several of these standards.

---

**See also:** [[Frameworks]] · [[What Is an Agent?|Agent]]

*Last reviewed: October 2026*
