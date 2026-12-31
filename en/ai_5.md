# 5. LLM agents for software development: practical autonomy, not magic

_This article was rewritten as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

An LLM agent for software development is a tool built on top of a large language model. It reads repository context, plans the work, and performs actions (edits files, runs commands, writes and runs tests) until it reaches the goal or hits a boundary where a human is needed.

Unlike a simple chat, an agent follows a process: it plans, executes, checks the result, corrects, and reports.

## Core characteristics of an agent

- Context awareness: reads code and documentation, considers project structure, dependencies, and instructions in README/Makefile/CI.
- Planning: decomposes the task itself, keeps a plan and a progress log.
- Tool use: calls the compiler, tests, linters, package managers, scripts, a browser.
- Self-checking: runs checks and iterates on their results instead of stopping at the first plausible option.
- Multi-agent work: delegates subtasks to other agents and merges the results back into one working flow.
- Controlled autonomy: the level of independence is set by permissions, a sandbox, and rules, not by confirming every action.
- Reproducibility: keeps intermediate artifacts (logs, reports, evidence of checks) and forms a PR.

## Autonomy: what has become the norm

Autonomous work of an agent, where there is a clear goal and methods to verify it, has become the de facto standard of agentic development. Manual confirmation of every action is used less and less: agent tools have built-in systems for assessing the risk of actions and approving them automatically. As of December 2026, all the major tools have such a mode: auto mode in Claude Code, auto-review in Codex, Auto-review in Grok Build (formerly Cursor), assisted permissions in GitHub Copilot, and the Auto mode with a sandbox in Antigravity.

There are three conditions for such work:

1. **A clear goal.** The agent knows what exactly should come out.
2. **A method of verification.** The agent can determine on its own whether the goal is reached.
3. **Limited damage in case of an error.** A sandbox, narrow access, reversible actions.

Built-in auto-approval covers convenience, not security. It is a probabilistic assessment, and the vendors themselves do not present it as a security boundary: Anthropic, for example, reports that its classifier missed 17% of dangerous actions on a small sample of real cases. The third condition must be ensured by deterministic measures. More on this is in [ai_6.md](ai_6.md) and [warn_1.md](warn_1.md).

People often build their own guardrails and verifiers for a specific task, and it is their combination that often determines whether the task can be solved autonomously. Two telling public examples from 2026:

- OpenAI described a product of about a million lines where all the code was written by Codex. The main lesson: architectural rules must be checked mechanically, not described in words.
- Anthropic described a 100-thousand-line C compiler written by a team of 16 agents. The author notes that most of the effort went into the environment around the agents (tests, feedback), and that the verifier must be nearly perfect, otherwise the agent will solve the wrong task.

According to METR's measurements, the length of tasks that frontier agents complete with a 50% probability of success doubles roughly every 3-4 months, and at the end of 2026 it reaches about 24 hours of human work on some of the task sets. METR itself cautions that such a horizon does not mean that tasks of this length can be reliably delegated, that a longer horizon does not bring a proportional growth in automation, and that measurements on long tasks are becoming less and less reliable.

## Where autonomy does not work

- The goal is unclear, or the completion criterion exists only in the customer's head.
- The result cannot be checked automatically, or the check is too slow.
- An error is irreversible: production data, public contracts, external communications.
- The task affects the system as a whole. AI attention has significant limits: in complex systems it very often misses the transitive effects of elements on one another, and the result comes out locally coherent but globally wrong.

In such cases it is worth working interactively, or first building what is missing: clarify the goal, make a verifier, narrow the access.

## Verification has become the bottleneck

Highly autonomous agents produce a lot of code, and direct reading of it by a human no longer keeps up with generation. Besides, bugs in such code are hard to notice: locally every fragment is coherent.

That is why checking the result is increasingly automated and combines two sources: deterministic verifiers where they are possible and worthwhile, and AI evaluations in independent contexts. The human reviews the criteria, the verifiers, and the evidence of the work, and reads the code selectively, by risk. This is covered in more detail in [ai_8.md](ai_8.md).

### An extreme example of a verifier's success: mathematics and Lean

This logic has gone furthest in mathematics. Lean is a language of formal proofs: a proof written in it is checked by a program, and it either passes the check or does not. Such a verifier does not need a reviewer's opinion, and a plausible but wrong text will not convince it. This allowed AI labs to let models search for proofs autonomously and at large scale, and allowed the rest of the world to trust results that nobody had read through.

- **2024.** AlphaProof from Google DeepMind proved three problems of the International Mathematical Olympiad in Lean, including the hardest one; together with AlphaGeometry 2 this is silver-medal level.
- **January 2026.** Erdős problem #728 was solved by a combination of GPT-5.2 Pro from OpenAI and Aristotle from Harmonic. The result is a formal proof in Lean; it is the first Erdős problem considered to be solved by an AI system fully autonomously.
- **August 2026.** OpenAI published ten results, each of which solves a long-standing open problem in mathematics or theoretical computer science or substantially advances it. For each one, the model prepared a Lean certificate.
- **November 2026.** Levent Alpöge, a mathematician at Anthropic, made public a proof of the Riemann hypothesis obtained with an internal version of Claude: a Lean library of 17 million lines of code. The next day, the Lean FRO and the Mathlib Initiative confirmed in a joint statement that both the statement of the theorem and the proof are correct.

In December, the journal Science named the impact of AI on mathematics the breakthrough of 2026.

Nobody will read through seventeen million lines, yet the Lean community declared full confidence in the result within a day. Four checks were enough for that, and none of them is reading the proof: the statement of the theorem is part of the Mathlib library and has been read by experts; the code builds, and dozens of people have reproduced this; the proven theorem exactly matches that statement, which was confirmed by two independent tools; the proof itself was accepted by several independent checkers. This is the same division of roles as in development: the human reviews the criterion and the verifier, not the artifact.

For comparison: the disproof of Erdős's unit distance conjecture, which an OpenAI model presented in May 2026 as an ordinary mathematical text, was checked by a group of invited mathematicians. Without a formal verifier, checking remains the manual work of a few experts.

This success has its limits too. Lean guarantees that what was proven is exactly what was stated, but not that the statement matches the intent: the statement has to be read by people. Verified does not yet mean understood: as of December 2026, no complete human-readable exposition of the proof has been published in a scientific journal, and mathematicians are only starting to work through its ideas. And in software development, a verifier of such strength is rare. Still, the direction is the same: the more precise the criterion and the more reliable the verifier, the more work can be handed over to the agent.

## Multi-agent work and decomposition

Instead of one agent pulling everything into its context window at once, it delegates separate subtasks to subordinate agents: one for code analysis, others for implementing the parts, another for verifying the result, sometimes on other models. This saves the context window, speeds up work through parallel execution, and improves quality, because instead of one overloaded context you get several narrowly focused passes.

New models with new harnesses are often able to decompose a complex fragment of a plan on their own and split the work between subagents. Because of this, the reason to cut a task in advance is no longer its size but how easy it is to verify. If the result is easy to verify as a whole, there is no need to split it during planning. It is also worth remembering the other side: every handoff of a task to a subagent is the same kind of task statement as a request from a human, and ambiguity in it leads in the same way to misses, which accumulate without external checking. An example and the conclusions from it are in [ai_3.md](ai_3.md). But this is not a reason to give up delegation, because compressing the main context has the same problem of selecting the essentials.

## Tools: capability tags instead of classes

The division into IDE extensions, separate AI IDEs, and console agents has lost its meaning. It is no longer a classification but capability tags of a specific tool:

- surface: terminal, IDE, desktop app, web, mobile app, chat integrations;
- place of execution: local or in the cloud;
- mode: interactive or asynchronous;
- multi-agent work;
- models: from one vendor or a choice;
- isolation and permissions: sandbox, risk assessment of actions;
- payment: subscription or usage-based.

_The overview below reflects the state as of December 2026 and ages faster than anything else in the series._

Tools from the model providers have come to the fore:

- **Claude Code** (Anthropic): terminal, IDE extensions, desktop app, web.
- **Codex** (OpenAI): terminal, IDE extensions, desktop app, cloud agents.
- **Antigravity** (Google): a desktop app and a CLI on a shared harness. In June 2026, Antigravity CLI replaced Gemini CLI for individual plans.

There are several reasons for this lead:

- models are tuned for the vendor's own tools;
- vendors make massive use of the newest models to develop their own tools;
- a vendor can sell access to its models in a subscription at a better price than third-party tools that buy the same models through the API. Tellingly, GitHub Copilot moved to usage-based billing on June 1, 2026.

Other notable tools:

- **Grok Build** (SpaceX, the developer of the Grok models): a desktop app that was called Cursor until November 2026, and a terminal agent. SpaceX bought Cursor in August 2026. Its own models are included in the subscription; models from other vendors are available starting from the Premium plan at API prices. So the most notable independent tool has also become a model vendor's tool.
- **GitHub Copilot**: the broadest integration with popular IDEs and with GitHub itself; autocomplete remains unlimited in paid plans, the rest is billed by usage.
- **Devin Desktop** (Cognition): the former Windsurf, renamed in June 2026.

Two axes are worth distinguishing. In capabilities, the model vendors' tools are ahead. In adoption within enterprises, the picture is different: existing integration weighs a lot here, as with Copilot and GitHub. The downside of a vendor's tool is being tied to a single model provider. Multi-model tools reduce this dependency but do not remove it: their set of models depends on the relations between the tool's owner and the providers. After SpaceX bought Cursor, OpenAI announced that it would withdraw its models from it, and kept them there only after a new agreement in December 2026.

## Modes of work

- **Interactive.** The agent works next to you; the human sees the steps and directs them. Suitable for exploration, unclear tasks, and critical areas.
- **Autonomous.** The agent works in a restricted environment until it reaches the goal; the human receives the result with evidence of checks.
- **Asynchronous.** Tasks run in the background or in the cloud, often several at once; the result arrives as a PR with a report. Suitable for everything that has a clear goal and a check: migrations, dependency upgrades, generating tests and documentation, fixes from a defect description.
- **Autocomplete and inline edits.** They remain for small local changes when a human writes the code. This is now rarely the main mode of work.

## Practical advice

- The level of autonomy is determined by three conditions: a clear goal, a method of verification, limited damage. If all three are there, let the agent work on its own. If at least one is missing, work interactively or first build what is missing.
- Invest in verifiers and guardrails for the task. The result depends on their quality more than on the wording of the request.
- Keep checks fast. A slow verifier eats up the gain from autonomy.
- Demand evidence, not reports: test results, run logs, screenshots, a journal of the assumptions made.

The lower bound of truth is this: agents already carry out whole tasks on their own, not only routine. Human engineering judgment has not disappeared because of this; it has moved: from checking every step to setting the goal, the criteria, and the boundaries. They determine whether the agent becomes a productivity multiplier or a source of hidden debt.

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed._

- _Was current as of spring 2026:_ ~~Fully autonomous agents for complex development are still closer to fantasy than reality; truly reliable autonomy is still very far away.~~ The estimate of the distance is outdated: autonomous work with a clear goal, a method of verification, and limited damage has become a normal mode, including on large tasks. Without these conditions, autonomy in complex development still does not work.
- _Was current as of spring 2026:_ ~~User control: any significant action only after confirmation.~~ Confirming every action was replaced by permissions, sandboxes, and automatic risk assessment.
- _Was current as of spring 2026:_ ~~Minimal necessary autonomy: pick the level that solves the task with the least overhead.~~ What limits autonomy is not caution just in case, but whether there is a goal, a check, and bounds on the damage.
- _Was current as of spring 2026:_ ~~The security problem of this approach is absolutely not solved; you should experiment only using practices for working with malware.~~ Fundamentally the problem is not solved, but for many situations practices have been found that balance risk and benefit. The old rule still holds for tools with broad access by default, see [warn_1.md](warn_1.md).
- _Was current as of spring 2026:_ ~~An overview by class: Cursor, Copilot, Windsurf, Antigravity, console agents.~~ The classes blurred into capability tags. After being bought by SpaceX, Cursor became Grok Build; Windsurf became Devin Desktop; Gemini CLI was replaced by Antigravity CLI for individual plans; Claude Code and Codex have long been more than console tools.
- _Was current as of spring 2026:_ ~~Copilot: less control over model choice.~~ The choice of models in Copilot is broad; the difference now is usage-based billing.
- _Was current as of spring 2026:_ ~~Products that are async-first by design are still relatively rare in real applied work.~~ The separate class of "asynchronous tools" has dissolved: asynchronous and cloud runs have become a normal mode of general-purpose tools.

## Sources and further reading

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) - Anthropic, basic patterns for building agents.
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) - OpenAI, 2026.
- [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler) - Anthropic, 2026.
- [AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) - METR, November 2026.
- [Clarifying limitations of time horizon](https://metr.org/notes/2026-01-22-time-horizon-limitations/) - METR, on the limits of applicability of these measurements.
- [Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) - joint statement of the Lean FRO and the Mathlib Initiative, November 2026.
- [Science's 2026 Breakthrough of the Year: AI transforms math](https://www.science.org/content/article/breakthrough-2026) - Science, December 2026.
- [Ten advances in mathematics and theoretical computer science](https://openai.com/index/ten-advances-in-mathematics/) - OpenAI, August 2026.
- [An OpenAI model has disproved a central conjecture in discrete geometry](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) - OpenAI, May 2026.
- [Resolution of Erdős Problem #728: a writeup of Aristotle's Lean proof](https://arxiv.org/abs/2601.07421) - January 2026.
- [Olympiad-level formal mathematical reasoning with reinforcement learning](https://www.nature.com/articles/s41586-025-09833-y) - Google DeepMind on AlphaProof, Nature, 2025.
- [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) - Lilian Weng, overview of approaches.
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) - S. Yao et al., 2022.
- [Windsurf is now Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop) - Cognition, 2026.
- [Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) - Google, 2026.
- [GitHub Copilot is moving to usage-based billing](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/) - GitHub, 2026.
- [SpaceX renames Cursor as Grok Build](https://thenextweb.com/news/grok-build-cursor-rename-spacexsi-agents-window) - TNW, December 2026.
- [Our decision on Cursor following its acquisition by SpaceX](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/) - OpenAI, August-December 2026.
- [Claude Code: auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) - Anthropic, how automatic approval works and how much it misses.
- [Codex: auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review) - OpenAI, automatic approval of actions.
- [Cursor: Auto-review](https://cursor.com/blog/agent-autonomy-auto-review) - description of the automatic approval mode, 2026.
- [GitHub Copilot assisted permissions generally available](https://github.blog/changelog/2026-10-26-github-copilot-assisted-permissions-generally-available) - GitHub, October 2026.
- [Antigravity: agent permissions](https://antigravity.google/docs/permissions/) - Google.
- [Claude Code documentation](https://code.claude.com/docs)
- [Codex documentation](https://developers.openai.com/codex)
- [Google Antigravity](https://antigravity.google/)
- [Grok Build documentation (formerly Cursor)](https://docs.grok.com/build)
- [GitHub Copilot documentation](https://docs.github.com/en/copilot)
