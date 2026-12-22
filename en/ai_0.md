# AI in Software Development

## Foreword

This series is meant to inform and discuss the use of AI in software development. The field is very dynamic, and many developers find it hard to follow news and technologies.

Marketing often raises expectations about AI in programming, which leads to two extremes: either developers consider AI unusable, or they expect AI to do everything for them. The truth is somewhere in the middle.

The goal of this series is to give a realistic picture of the capabilities and ways to use modern AI in software development, based on practical experience rather than marketing promises.

## Status as of the end of 2026

_This article was rewritten as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what exactly changed._

1. AI is **the main tool for software development after human judgment**, more important, for example, than the IDE. For those who work with agents, it already writes most of the code, and the debate is about how to fit it correctly into one's own process, stack, and team practices. At the same time, numbers deserve caution: a developer feels a speed-up, but team-level measurements are ambiguous, and the bottleneck has moved from writing code to checking it. More on this is in [ai_1.md](ai_1.md) and [ai_7.md](ai_7.md).

2. The basis of modern AI is still the transformer architecture and the LLMs (Large Language Models) built on it. There have been no architectural breakthroughs since then, but improvement is steady, and its pace clearly picked up after the release of Opus 4.5 at the end of 2025 and stayed that way through all of 2026. The accumulation of quantitative changes has several times turned into a change in the very way of working. The gains come from training on agentic tasks, reasoning before answering, work with tools, and the scaffolding around the model. The fundamental problems remain, above all the practical impossibility of learning during inference. But for now, compensating for them with scaffolding and with growth in other directions keeps opening new possibilities for AI. More on this is in [ai_2.md](ai_2.md) and [ai_4.md](ai_4.md).

3. The first way to use LLMs was a simple chat, and the skill of wording requests was called prompt engineering. The techniques of "clever" prompting have lost their importance: they are either built into agents or no longer affect the result. Instead, the task statement itself now matters more: the clarity of the task, its completion criteria, and the way to verify it. Models have become dramatically less sensitive to the form of a request, but a single ambiguity in how the goal is worded causes problems even for the newest model. More on this is in [ai_3.md](ai_3.md).

4. The tools that give models "eyes and hands" are called LLM agents. Autonomous work of an agent, where there is a clear goal and methods to verify it, has become the de facto standard. Manual confirmation of actions is used less and less: agent tools have built-in systems for risk assessment and automatic approval. People often build their own guardrails and verifiers for a task, and how these are combined often determines whether the task is solved autonomously. More on this is in [ai_4.md](ai_4.md) and [ai_5.md](ai_5.md).

5. Multi-agent work has become an everyday tool: an agent launches subordinate agents, sometimes on other models, and coordinates their work. New models with new harnesses often decompose a complex fragment of a plan themselves. So the reason to split a task in advance is no longer its size, but how easy it is to verify.

6. Direct reading of artifacts by a human has become the bottleneck: highly autonomous agents produce a lot of code, and bugs in it are hard to notice, because locally every fragment is coherent. That is why verification is increasingly automated and combines AI evaluations in independent contexts with deterministic verifiers wherever they are possible and worthwhile.

7. For extending agents there is the MCP protocol, proposed in November 2024: it lets a tool implement an interface for an agent without prior mutual integration. MCP servers have appeared for almost everything, and the protocol itself has been handed over to the Linux Foundation. Alongside it, the mechanism of "skills" became standardized: ready packages of behavior, instructions, and integrations. The quality and security of extensions are still very uneven. More on this is in [ai_6.md](ai_6.md).

8. Developer tools are no longer divided into IDE extensions, separate AI IDEs, and console agents: these are now capability tags of a single tool. Tools from the model providers (Claude Code, Codex, Antigravity) have come to the fore. Local models are gradually reaching agentic capability, but frontier cloud models have meanwhile reached a qualitatively different threshold of autonomy, so these are still different classes. More on this is in [ai_5.md](ai_5.md) and [ai_7.md](ai_7.md).

9. The fundamental security problem of autonomous agents is not solved, but for many situations practices have been found that balance the risk against the considerable benefit: deterministic guardrails, limited tool sets, risk-assessment models, sandboxes, a strong emphasis on safety in model training. The basic rule is unchanged: most companies have an AI usage policy that you must read. Its main goal is to prevent data leaks through non-corporate or personal accounts. For personal open-source projects, you can use any AI tool from a trusted vendor with any pricing plan.

10. SDD (Specification Driven Development) has become the standard basis of enterprise development with AI, but it has also accumulated criticism. Its main problem is the pull toward waterfall and big design up front, which also pushes code, as a means of verification, further away. So the specification remains very important, but people try to avoid a big up-front design that is not confirmed by code. More on this is in [ai_8.md](ai_8.md).

11. The separate components are assembled into a software factory: a developed harness that reproducibly turns a task into the needed result, most often into a verified change. Light and dark factories are not two types but the ends of one spectrum; a task's place on it is determined by its criticality and verifiability. The factory pays off most on accidental complexity, while essential complexity mostly stays with the human. More on this is in [ai_9.md](ai_9.md).

Details for each point are covered in the later posts of the series. Please respond if you want to help expand this series of publications. I will appreciate any wishes, notes, and suggestions. What is described here is only my personal opinion, though backed by other sources, so discussion in search of truth is welcome. The only request is to not post bare links to AI news without your own conclusion, because there are far too many of them and their reliability is very low.

[List of series updates as of the end of 2026](upd_ai_3.md).

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed._

- _Was current as of November 2025:_ ~~The capabilities of the transformer architecture are almost exhausted, and now we only see quantitative improvements, which do not change the approaches to using AI in development.~~ There were indeed no architectural breakthroughs, but the pace of improvement has grown since the end of 2025, and quantitative changes have several times changed the very way of working.
- _Was current as of spring 2026:_ ~~What matters much more now is the ability to control context size and context quality.~~ Context size is increasingly controlled by the scaffolding itself: compaction, subagents, file-based memory. What is needed from the human is a clear task, criteria, and a way to verify; context quality still matters.
- _Was current as of August 2025:_ ~~Writing prompts by hand is a difficult task that requires experience and practice.~~ Prompting techniques are built into agents; what remains important is the clarity of the task and the criteria.
