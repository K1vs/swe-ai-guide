# 7. Bringing AI into development processes

_This article was rewritten as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

AI has already changed familiar processes and methodologies of software development. The most noticeable change is the shift of the bottleneck: writing code no longer limits the speed; now it is limited by checking the result. Processes built on the assumption that code is written slowly and read by a human in full work poorly in an environment with autonomous agents.

There is still no single universal "map" of changes, and the constant growth of model capability adds uncertainty. This should not stop adoption: start where AI already gives a clear boost in speed and quality, and build the means of verifying the result right away.

It is worth being honest about measurements. A developer feels a speed-up, but at the team level the picture is ambiguous. METR's controlled experiment in early 2025 showed a 19% slowdown of experienced developers while they felt a speed-up; the repeat experiment, whose results were published in early 2026, pointed to a likely speed-up, but METR itself called this result unreliable because of selection effects. The 2025 DORA report links AI adoption to higher delivery throughput and at the same time to lower delivery stability. Both results are consistent with checking having become the bottleneck.

## Safe use of AI in corporate development

The main rule: for any work tasks, use only corporate licenses and accounts of approved AI tools; personal or free accounts for working with company code and data are prohibited. This ensures enterprise privacy: data isolation, no training on your content, audit, SSO/SAML, and access control. The rest is common sense: do not paste secrets/PII into prompts and minimize the volume of context you send to the model.

There is also a less likely but real risk of license incompatibility: an LLM can generate code fragments whose license does not comply with company policies. Protection against such situations relies on provider reliability and careful use of LLMs when generating analogs of commercial algorithms.

### Security of autonomous agents

The fundamental security problem of autonomous agents is not solved: a model still cannot reliably tell an instruction from data, so prompt injection remains possible. Still, for many situations practices have been found that balance the risk against the considerable benefit. They fall into two types of different strength.

Deterministic measures give a guarantee:

- a sandbox for running commands and working with files;
- a limited set of tools;
- narrow, short-lived access: what the agent has no access to will not leak;
- control of outbound network traffic.

Probabilistic measures reduce the frequency of incidents but give no guarantee:

- models that assess the risk of actions, which automatic approval relies on;
- a strong emphasis on safety when the provider trains the models.

Probabilistic measures cannot be the only barrier where the damage is irreversible. A useful practical rule: an agent in one session must not have access to private data, read untrusted content, and have a channel to the outside, all at the same time. If all three properties are needed, human supervision is needed too.

The class of tools with high autonomy and broad access by default remains dangerous; for more detail, see [warn_1.md](warn_1.md).

## Cloud, self-hosted, and local models

Local deployment remains a way to keep data inside your infrastructure. But the division into cloud and local models is no longer enough: these are three different classes with different capabilities and different scenarios of optimal use.

1. **Frontier cloud models.** They are the ones that over the last year reached a qualitatively different threshold of autonomy in solving tasks. For agentic development this is the default mode.
2. **Open models on your own server (self-hosted).** The strongest open models need server hardware with several GPUs. They are already suitable for agentic work, although on long autonomous tasks they are noticeably behind the frontier ones. Scenarios: organizations with strict data requirements, large volumes of uniform tasks, executors of narrow subtasks under the control of a stronger model.
3. **Local models on a workstation.** Models that fit into a graphics card with 24 GB of memory or into an Apple Silicon computer and run through Ollama or LM Studio. They are gradually reaching agentic capability on short tasks. Scenarios: private data, work without a network, experiments, simple auxiliary tasks.

Local models are getting closer to agentic capability, but in that same time frontier cloud models move to the next threshold of autonomy. So local and cloud models remain in different classes, and the former should not be seen as a universal replacement for the latter.

## Tools for developers

The division into IDE tools, separate AI IDEs, and CLI agents has lost its meaning: one and the same tool is available in the terminal, in the IDE, as a desktop app, and in the cloud. Tools from the model providers have come to the fore: Claude Code, Codex, Antigravity. An overview of the tools and the reasons for this shift are given in [ai_5.md](ai_5.md).

For corporate adoption, the following points matter:

- **Vendor lock-in.** A tool from a model provider is usually the strongest, but it ties you to one supplier. Multi-model tools like GitHub Copilot reduce this dependency but do not remove it: their set of models depends on the relations between the tool's owner and the providers. A telling example from 2026: after SpaceX bought Cursor, OpenAI announced that it would withdraw its models from it and kept them there only after a new agreement, while the tool itself was renamed Grok Build.
- **Payment model.** A subscription with limits and usage-based billing behave differently under the load of autonomous agents. GitHub Copilot moved to usage-based billing on June 1, 2026, so the budget should be planned around the real volume of agentic work. At the moment, when a person uses the tool intensively, the price of tokens through the API can exceed the price of a subscription by as much as 2 orders of magnitude, which is worth keeping in mind.
- **Organizational boundaries.** Copilot is purchased within GitHub organizations; if the tool is set up in one organization and repositories are in another or outside GitHub, some features may be limited by access and integration policies.
- **Managed policies.** Permissions, the sandbox, and the list of allowed tools and extensions should be set centrally, not by each developer separately.

A stronger tool does not remove the need for control. The closer an agent gets to real command execution, repository changes, service access, or browser interaction, the more important it is to restrict its environment and check the result automatically instead of relying on demo effects.

## Access to model APIs

A subscription to an agent tool does not provide “free” API keys to models. If you need integration into internal services or backends, API access is bought separately - directly from providers like OpenAI, Google, or Anthropic (Claude) or through aggregators like OpenRouter, which provide access to different models under one contract.

API keys are useful to developers to build their own agents, create internal tools and bots, integrate checks into CI, and for automated migrations and refactoring. For building your own agents, vendors offer SDKs that give you the ready harness of their agent tool. If the infrastructure is in the cloud, Microsoft Foundry (formerly Azure AI Foundry) and AWS Bedrock let you connect external keys or buy models directly, providing enterprise‑level access control, monitoring, and billing.

## AI for working with requirements and tickets

In Atlassian products, Rovo is useful - a built‑in assistant in Jira and Confluence that helps search, summarize, and generate content. You can also reach Jira/Confluence via MCP servers from the agent tool. In practice, LLMs save time with requirements: they concisely summarize epics and tickets, extract facts and risks, propose links between tasks, and detect duplicates. They can form acceptance criteria, checklists, and basic test scenarios, and speed up grooming - from splitting an epic and estimating complexity to refining wording. After work is done, an LLM can help with release notes and short status updates based on PRs and commits.

Acceptance criteria carry special weight here: for an autonomous agent, they become the goal and the basis for checking the result.

## Transcription and meeting summaries

Transcription gives the full text of a meeting, but the main practical value is summarization: quick highlighting of key decisions, action items, risks, and open questions. For example, Fireflies integrates with calendars and video-conferencing systems and provides APIs through which notes can be automatically loaded into internal tools. Today, typical corporate messengers like Teams have built-in transcription and summarization. The leading tools from AI vendors are also getting their own ways to integrate with communication platforms, for example Claude Meetings, which can integrate with Google Meet. But when summarizing, do not forget that something important may be lost in the process (see [ai_3.md](ai_3.md)).

## Summary

The potential of LLMs for development has moved from promise to practical reality. The period when using these tools was optional has ended; the question now is how to rebuild the process around them.

There is no single "ideal" methodology. SDD (Specification Driven Development) remains the most practical basis for enterprise development with AI, but in an iterative form: a specification backed by means of verification, without big design up front. More on this is in [ai_8.md](ai_8.md).

The main thing worth investing in at the process level now is automated verification of the result and restricting the agents' environment. They determine what share of the work can be safely handed over to autonomous agents.

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed._

- _Was current as of August 2025:_ ~~AI will significantly change familiar processes and methodologies of software development in the coming years.~~ It already has: the bottleneck has moved from writing code to checking the result.
- _Was current as of August 2025:_ ~~The period when using these tools was optional is quickly ending.~~ It has ended.
- _Was current as of spring 2026:_ ~~Models like Gemma 3 can be run via Ollama or LM Studio; the quality gap between local models and the best hosted models grew even more, and local models do not reach the threshold of agent-based development.~~ Open models are reaching agentic capability, and they are worth dividing into self-hosted on a server and local on a workstation. The gap remains, because frontier models have meanwhile moved to the next threshold of autonomy.
- _Was current as of spring 2026:_ ~~An overview of tools by class: Copilot, Cursor, Windsurf, CLI agents.~~ The classes blurred, and tools from the model providers became the leaders. After being bought by SpaceX, Cursor became Grok Build, and Windsurf is now called Devin Desktop and belongs to Cognition, not Codeium.
- _Was current as of spring 2026:_ ~~Azure AI Foundry.~~ The service was renamed Microsoft Foundry.

## Sources on productivity

- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) - METR, 2025.
- [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) - METR, 2026: why the repeat experiment gave an unreliable result.
- [Announcing the 2025 DORA Report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) - DORA, 2025.

## Sources on data‑leak and security risks

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) - key threats (prompt injection, data leakage, access escalation) and mitigations.
- [NIST AI Risk Management Framework 1.0](https://www.nist.gov/itl/ai-risk-management-framework) - risk management framework for AI, including privacy and security.
- [NCSC (UK): Guidelines for secure AI system development](https://www.ncsc.gov.uk/files/Guidelines-for-secure-AI-system-development.pdf) - guidelines for secure AI system development.
- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Simon Willison: private data, untrusted content, and a channel to the outside.
- [OpenAI: API data usage policies](https://openai.com/policies/api-data-usage-policies) - API data usage policy: whether data is used for training and what privacy controls are available.

## Links to tools and providers

- [OpenAI](https://openai.com/) - provider of GPT models and the Codex agent tool.
- [Anthropic Claude](https://www.anthropic.com/claude) - Claude model family and the Claude Code agent tool.
- [Google Gemini](https://ai.google.dev/) - Gemini models; access via Gemini API and Vertex AI.
- [Google Antigravity](https://antigravity.google/) - agentic development platform from Google.
- [Grok](https://x.ai/) - Grok model family; since 2026 developed by SpaceX, which absorbed xAI.
- [Copilot for Microsoft 365](https://www.microsoft.com/microsoft-copilot) - assistant across Microsoft 365 apps with org data and enterprise controls.
- [GitHub Copilot](https://github.com/features/copilot) - agent tool with integration into IDEs and GitHub; enterprise variants.
- [Grok Build](https://docs.grok.com/build) - formerly Cursor; a SpaceX product since August 2026, renamed in November.
- [Devin Desktop](https://devin.ai/desktop) - formerly Windsurf, now a Cognition product.
- [OpenRouter](https://openrouter.ai/) - aggregator offering multiple models behind a single API and billing.
- [Atlassian Rovo](https://www.atlassian.com/software/rovo) - built‑in assistant in Jira/Confluence for search, summarization, generation.
- [Fireflies](https://fireflies.ai/) - meeting transcription and summarization with integrations.
