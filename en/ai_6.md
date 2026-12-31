# 6. Agent extensibility

_This article was updated as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

Although modern agents include the most needed tools, more specialized tools are usually not available “out of the box.” For developers these can be integrations with ALM systems (Application Lifecycle Management - Jira, Azure DevOps), design prototyping (Figma), API contract schemas, or databases. Since these integrations are often complex and vendors offer different capabilities, baking all of them directly into an agent is not practical. So even early generations of popular agents provided extension mechanisms that allowed adding separate modules with extra functionality.

A typical and very useful example from practice is the PostgreSQL extension for VS Code with Copilot. It lets the agent run queries against PostgreSQL, quickly create seed or test data, check current data state, and draw useful conclusions. The advantage is that the extension is “perfectly fitted” to a specific client (editor/agent). The drawback is duplicated effort: maintaining separate extensions for each agent and each tool is very costly.

This is a classic case for a "bridge" - a shared protocol understood by both agents and tools. In 2024, Anthropic proposed the Model Context Protocol (MCP) - a standard for exchanging commands, data, and context between an agent and external services. MCP defines roles and transport so that integrations can be reusable and portable across agents. At the end of 2025 the protocol was handed over to the Linux Foundation, and all the major agent tools support it.

MCP servers already exist for almost everything that can be practically useful in development: ALM systems, repositories, documentation, design, databases, search, browser automation, and local tools. At the same time, the situation should not be idealized: the quality, support, and security of these servers are very uneven. The mere existence of an MCP server does not mean it is safe and convenient for real work.

## Roles in MCP: agent as client, tool as server

- The agent acts as an MCP client. It calls the server, discovers its capabilities, requests resources, calls tools, subscribes to events, and passes the context needed for the call.
- The tool/service implements an MCP server. It describes available resources (documents, datasets, endpoints), commands (tools/actions), parameters, access rights, and response formats. The server can also offer streaming events or notifications for reactive scenarios.

The key idea: the agent does not embed support for a specific system. Instead, it calls MCP servers in a unified way. As a result, the same MCP server (for example, for Jira) can work with different agents, and any agent that supports MCP can use any compatible server.

## Connection transports: stdio and HTTP

MCP supports two ways to connect:

- stdio: local connection in which the agent starts the server as a child process and talks to it via standard input/output streams. Minimal latency; simpler to run locally next to the agent/IDE.
- HTTP(S): network connection to a remote MCP server (the Streamable HTTP transport). Suitable for cloud services, team work, and scaling. Allows TLS, proxies, and network‑level access control.

“Remote MCP” - deploying servers outside the local dev environment (in the cloud or internal infrastructure) that agents connect to over HTTP(S) - has become common practice. This simplifies centralized access control, updates, and shared use of integrations by the whole team. The July 2026 revision of the specification made the protocol stateless: protocol-level sessions and the initial "handshake" are gone, so remote servers have become easier to scale and to route through gateways.

## Skills

In parallel with MCP, another important layer has become standardized: extending agents with so-called "skills." If MCP describes unified access to external tools, a skill packages ready behavior: a set of instructions, templates, rules for working with tools, sometimes together with scripts and bundled MCP integrations. The skill format has become open, and the major agent tools support it. In practice this means agent extensibility is no longer only about calling an external API - more and more often it comes as reusable behavior modules.

Skills also have a practical advantage: only a short description of the skill stays in the context all the time, and the full instructions are loaded when it is needed. Descriptions of MCP server tools take up context too, so modern agents can load them on demand, and it is better not to connect unnecessary servers.

## Useful examples of MCP servers

- Atlassian Rovo MCP Server (Jira, Confluence; formerly Atlassian Remote MCP): practical value - quick enrichment of task context. If the description is spread across several Jira tickets and Confluence pages, the agent follows the links, gathers relevant fragments, builds a concise context, and uses it for planning or implementation. After finishing, the agent can update the ticket: set status, fill fields (for example, affected area), add links to MR/PR - the things developers often postpone.
- GitHub MCP: useful for microservice architectures with separate repositories. The agent can automatically fetch the expected service contract (OpenAPI/Protobuf/GraphQL schema), compare versions, find breaking changes, and create a PR with client updates or compatibility tests.
- Figma MCP: for frontend developers - a strong accelerator. The agent extracts specs from designs (sizes, styles, tokens), generates component/page skeletons, forms a checklist for layout, and compares implementation with the design.
- Browser MCP (for example, Chrome DevTools MCP or Playwright MCP): especially useful for web development. Such a server lets the agent not only read code or designs, but also actually open application pages, check the result of its work in the browser, walk through user scenarios, inspect the DOM, console errors, and network requests, and use that for better iterations. This matters a lot when the goal is not only to write code, but to confirm that the UI really works as expected. In effect, it is a means of verification available to the agent itself.

The advantage for vendors like Atlassian is that they do not need a plugin for each agent or IDE. One MCP server is enough. In turn, agent authors do not need separate integrations with each ALM - they only need a stable MCP client.

## MCP security: risks and mitigations

Standardizing integrations raises the risk of wrong or excessive access. The fundamental reason is that a model cannot reliably tell an instruction from data: everything an MCP server returns into the context (a ticket's text, a Confluence page, a repository README) may contain instructions that the agent will carry out. There is no reliable protection from prompt injection at the level of the model itself, so security is built in layers, and these layers differ in strength.

Deterministic measures work regardless of how the model behaves:

- Least privilege: use separate technical accounts with the minimum rights; split read and write; disable dangerous actions by default.
- Narrow, short-lived access: OAuth/OIDC, short-lived tokens, key rotation, binding to specific workspaces. What the agent has no access to will not leak.
- A limited set of tools: an allowlist of servers, tools, and domains.
- Network controls: segmentation, egress filtering for HTTP transport, rate limits, SSRF protection, and restrictions on external domains.
- Sandbox for write operations: for repos - work in forks/branches with protection; for DBs - separate test schemas or read‑replicas for reads; for ALM - sandbox projects.
- Data‑leak protection: filter PII/secrets in server responses, encryption in transit (TLS) and at rest when needed. Limit the amount of content returned into the LLM context.
- Audit: access logs, call tracing, and storing artifacts for investigations.

Probabilistic measures reduce the frequency of incidents but give no guarantee:

- Automatic assessment of the risk of actions by a separate model.
- The model's own resistance to instructions embedded in data, which the providers keep working on.

User confirmation of destructive operations (status changes, mass updates, DB writes) stands apart. For rare irreversible actions it is a reliable barrier. But with a large number of requests, a person starts approving them without reading, and then confirmation becomes just another probabilistic measure.

A practical rule: if an agent in one session has access to private data, reads untrusted content, and has a channel to the outside, all at the same time, a data leak through prompt injection becomes a matter of time. Remove at least one of the three properties with deterministic measures, and keep the probabilistic ones as an additional layer.

## Implementation practice

### Connect a ready MCP server to a ready agent

- This is really simple: usually a few lines in configuration that the agent itself suggests or generates, or picking a server from the tool's catalog.
- Typical scenario: choose a server (for example, GitHub/Brave/Figma), confirm the launch command, and add needed environment variables (token/key) or go through OAuth authorization for a remote server. The agent shows status (running/failed) and available tools.
- Connection time is 1–2 minutes without deep technical details.

### Practices for developing MCP servers and clients in agents

- Servers: clear contract (capabilities/tools/resources), stable response schemas, versioning. Pagination/limits for context control, transparent error model, idempotence for write operations. Authentication (OAuth/OIDC), observability (logs/tracing), filtering of secrets/PII.
- Clients (agents): discovery flow and feature gating, parameter validation before calls, timeouts/retries. Context budgeting, explicit confirmations for destructive actions, allowlists of tools/domains. Graceful degradation on outages, usage telemetry.
- Important: in many modern products, you should plan and offer an MCP server to the customer at the design stage. This lets not only people but also LLM agents use the service - without separate plugins for each tool/IDE. This is already a practical norm: if a tool or service may become part of an agent workflow, then having an MCP server or a compatible "skill" is no longer a nice bonus but an expected property of a mature product.

## Summary

MCP removes the barrier “one tool - one extension - one agent” and moves integrations to a shared bus. The agent as a client opens tools in a unified way, and tools as servers publish reusable capabilities.

stdio is a good fit for local scenarios with minimal latency, and HTTP(S) works for remote and team scenarios; remote MCP makes integrations a shared team resource.

Practical wins include fast task‑context building (Jira/Confluence), automatic access to contracts (GitHub), faster layout work (Figma), and checking the result in the browser.

All this needs security discipline: least privilege, narrow access, restricted outbound channels, and audit. Following these principles, MCP gives a balanced way to scale agent capabilities without exploding integration costs.

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed. "Correction" marks a claim that was inaccurate already at the time of writing._

- _Correction:_ ~~Pipes/stdio: local connection via standard streams or named pipes (on Windows).~~ The local MCP transport is the standard streams of a child process; named pipes are not part of it.
- _Was current as of spring 2026:_ ~~Prompt-injection defense: always normalize content, isolate unknown HTML/scripts, apply heuristics to detect instructions that change agent behavior.~~ Filtering content does not give reliable protection. Deterministic restrictions on access and channels have become the basis, and risk assessment by models only an additional layer.
- _Was current as of spring 2026:_ ~~The mechanism of "skills" is becoming more or less standardized.~~ Skills have become an open format supported by the major agent tools.

## Sources

- [Official MCP docs/spec](https://modelcontextprotocol.io)
- [Changes in the 2026-07-28 revision of the specification](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [GitHub organization](https://github.com/modelcontextprotocol)
- [TypeScript SDK](https://www.npmjs.com/package/@modelcontextprotocol/sdk)
- [Python SDK](https://pypi.org/project/mcp/)
- [Example servers and frameworks](https://github.com/modelcontextprotocol/servers)
- [Equipping agents with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) - Anthropic, on the skill format.
- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Simon Willison, on combining private data, untrusted content, and a channel to the outside.
- [Using MCP with agents (OpenAI Agents)](https://openai.github.io/openai-agents-js/guides/mcp)
- [Build an MCP server (Cloudflare Workers)](https://developers.cloudflare.com/agents/guides/build-mcp-server/)
- [Using MCP with Claude Desktop](https://docs.anthropic.com/claude/docs/mcp)
- [Azure agents with MCP](https://learn.microsoft.com/en-us/azure/developer/ai/intro-agents-mcp)
