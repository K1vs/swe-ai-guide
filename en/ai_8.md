# 8. Specification Driven Development

_This article was rewritten as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

## Philosophy

Specification Driven Development (SDD) is an approach in which the main artifact of the work is the specification: a text that describes the problem, the solution, the acceptance criteria, and the ways to verify them. Code becomes derivative: an agent generates it, while the human works at a higher level of abstraction, where knowledge is compressed to its essence.

The idea can be described in one paragraph, but there are many practical details and they change dynamically: what mattered for models half a year ago is now losing relevance. It is a philosophy that each team adapts to its own structure and process. The approach is not tied to one specific tool.

In its light form, as a plan before code, the approach has become generally accepted: a planning mode is built into practically every agent tool. In its heavy form, with the specification as the source of truth for a large system, it remains very important, but over the year it has also accumulated substantive criticism.

## The main problem: the pull toward waterfall

SDD naturally pulls toward big design up front: first describe everything, then generate everything. This is exactly what turned out to be its weak spot.

- For a sufficiently complex task, neither a human nor an LLM can build in advance a design that is coherent, consistent, and detailed enough for generation. Gaps and contradictions become visible only when the solution starts to work.
- Waterfall pushes code, as an accessible means of verification, further away. For autonomous agentic systems, the ability to run and check is critical: without it, a specification remains a hypothesis that nobody has checked.

That is why people now try to avoid a big up-front design that is not confirmed by code. The specification grows iteratively, and each of its layers is backed by something that can be run.

## Mindset Shift

Spending a significant part of a task's time on the specification is right. But not on a bare theoretical specification; on one backed by means of verification: acceptance scenarios, tests, prototypes, invariant checks.

Writing code has become cheap, and two conclusions follow from this, not one:

1. The main effort should move from code to describing what must be done and how to verify it.
2. Code can be used as a tool for checking the specification itself: a prototype, a PoC, or a draft implementation of a scenario gives an answer faster than any discussion.

Such checking code is mostly temporary. It should be thrown away ruthlessly as soon as what it was checking is gone: the hypothesis is confirmed or rejected, the decision is recorded in the specification. Temporary code that was kept because it seemed a pity to delete it turns into an undescribed part of the system.

## Specification Building Process

Every step below is documented — the specification is a living artifact that accumulates all decisions.

### Description

1. Clearly define the problem.
2. Sketch out the solution.
3. Describe individual important scenarios in detail — how they work.
4. For each scenario, describe the acceptance criteria and the way they can be checked.
5. Describe technical solutions at various scales.
6. Describe the code style.
7. Describe the testing approach.
8. Describe integrations, the role of the current module within them, etc.

### Decomposition

New models with new harnesses are often able to decompose a complex fragment of a plan on their own, sometimes splitting the work between subagents. So the reason to cut a task in advance is no longer its size but how easy it is to verify.

- If a fragment of the plan can be easily verified as a whole, there is no need to split it in advance; the agent will do that itself.
- If it is hard to verify as a whole, split it into parts, each of which has its own way to be verified.
- Separately mark the places where a human decision is needed, and the contracts between parts that will be carried out in parallel.

Each subtask, as before, needs the business problem and the technical solution described in detail. Depth is determined by complexity: a simple feature is a flat list, a complex system is a tree of subtasks with multiple levels.

### Validation

1. Completeness check — are all scenarios covered.
2. Consistency check — are there any conflicts between decisions.
3. Verifiability check - does each fragment of the plan have an acceptance criterion and a way to check it.
4. Check with code - technical risks and disputed decisions are checked quickly with a PoC using AI, separately from the main solution.
5. Improve the specification based on validation results - by yourself and with AI. Repeat until AI stops finding issues that are significant for you. The better the specification is, the faster AI will implement the plan.

### Specification Updates

The specification is not a static document. During implementation, new details, clarifications, and edge cases appear, so the specification is updated together with the code. AI is good at this: you describe what changed, and it updates the relevant parts of the specification.

From the author's practice: code diverging from the specification where the specification does state something is not a big problem - agents check the local conformity of code to the specification quite decently. The problem is usually elsewhere: where the specification is silent, assumptions appear in the code whose consequences the specification does not expect. How to work with them is covered in the section "Model Assumptions".

## Specification Format

- The specification is best stored in `*.md` format - it gives both full text freedom and anchors that are convenient for both AI and humans.
- Embed diagrams in `*.md` using **Mermaid**. AI builds them excellently from text descriptions or from a picture (in Paint or pencil on paper — whatever is faster for you), and also perfectly understands the essence of a diagram from its source.
- **Do not add** DrawIO diagrams or images to the specification - they bloat the context and are often interpreted incorrectly. Convert sketches and ideas into Mermaid while building the specification.

## Working with AI

With AI there is no need to cut the specification short - it is written quickly. You give AI a dump of thoughts and facts, it structures and formats them, and then you review the result. That is why specification documents can be created very fast.

### Strengths and Weaknesses of the Model

A modern model is a strong local analyst. It is good at finding contradictions in a fragment of the specification, the cause of a defect, a mismatch between code and a requirement.

The weak spot is system effects. In complex systems, AI very often misses the transitive effects of elements on one another, and the result comes out locally coherent but globally wrong. Just as unreliable are decisions that need knowledge that is not in the context: business priorities, implicit agreements, the history of earlier decisions.

Practical consequences:

- describe invariants and dependencies between parts of the system explicitly in the specification;
- have system-level checks, not only local ones: when local checks pass but the system breaks, it is exactly this class of errors;
- leave decisions with consequences for the whole system to a human.

### Context and Task Size

Context degradation over long work has not disappeared, but it has largely become the harness's concern: compaction, subagents, file-based memory. There is no longer a hard threshold in lines of code per task.

What remains mandatory: the state of long work must live in files (the plan, the progress log, the assumptions journal), not only in the model's context.

### Model Assumptions

Autonomous work on real tasks in a fuzzy world requires that the agent be able to make assumptions. A strict ban on them kills autonomy: the agent stops at every gap in the specification.

A more flexible compromise:

- The agent keeps a clear journal of the assumptions it made, and an audit of this journal is part of accepting the work. A journal that nobody reads gives nothing.
- The agent makes cheap and reversible assumptions on its own and records them. Expensive or irreversible ones (a public contract, a data migration, security) stop the work even in autonomous mode.
- A strict ban on assumptions is applied episodically: in critical areas and during interview blocks, when the agent questions the human before the work starts.

It is the assumptions journal that closes the problem of the specification's silence: every confirmed assumption is moved into the specification, every rejected one becomes a fix in the code.

### Prompts and Formulation

There are no magic prompts - this is no longer relevant for modern AI and agents, which already have built-in system prompts. It is enough to express your thoughts clearly, without extra noise, in the language you know best. What exactly a task statement should contain is covered in [ai_3.md](ai_3.md).

## Verifying the Result

Highly autonomous agents produce a lot of code, and direct reading of artifacts by a human has become the bottleneck. Besides, the errors that remain in such code are hard to notice by reading: locally every fragment is coherent, and there is nothing for the eye to catch on. The error profile here is different from that of human code: the weak point is nonlocal problems, and without a formed mental model of the system together with this change, reading diffs catches them poorly.

Because of this, verification should be mostly automated and combined:

- deterministic verifiers where they are possible and worthwhile: tests, types, linters, mechanical checks of architectural rules, acceptance scenarios;
- AI evaluations in independent contexts: the checker sees the specification and the result, but not the author's reasoning.

Two caveats:

- An agent that writes both the code and the tests for it is checking itself. Acceptance criteria must be protected from changes by the author, otherwise instead of a solution you may get something fitted to the check.
- Models of the same class share blind spots, so an independent context lowers the probability of the author and the checker making the same errors but does not remove it.

The human does not disappear from the process but shifts: they review the criteria, the verifiers, and the evidence of the work, and read the code selectively, by risk. For a complex critical change this is not enough: it takes a mental model of the system together with that change (see [ai_9.md](ai_9.md)).

## Results

If the plan in the specification is correct, code generation itself takes a small share of the time that traditional programming of the same feature would take. In the author's practice this is about 10%, but the figure is very approximate: it depends on the model, the effort level, and especially on how fast the verifiers are. Slow checks eat up the gain faster than anything else.

Building a good specification can take much more time than code generation, but the total time is still clearly lower than in the traditional approach, with clearly better quality.

The important distinction is this: agent autonomy without a clear goal and a way to verify is hype and a huge risk of mistakes, while autonomous execution of a task with a clear goal, means of verification, and limited damage from an error is a reliable practical reality.

> Less total time, significantly higher quality, full test coverage, no magic code and no cut corners.

A clarification: this is a result the approach makes achievable, not a guarantee. It rests on the means of verification. Where checks are weak, or can be changed by the author of the code, an agent is quite capable of both cutting corners and fitting the tests to the implementation (see the section "Verifying the Result"). Full test coverage also proves nothing if nobody has checked the tests themselves.

Reviewing such code needs no more effort than reviewing the code of an average developer on the project, and possibly even less, provided the specification is clear and the reviewer has a formed mental model of the system, including how this change works in it. The second condition is very important: without a mental model, a review comes down to looking for local problems, and those are not the weak point of agent artifacts anyway. A reviewer without such a model will not catch nonlocal problems; what to do about this is described in [ai_9.md](ai_9.md). At the level of a single fragment, AI writes good code and follows conventions and practices no worse than a developer does. For a reviewer with such a model, the bottleneck is not the difficulty of the code itself but its volume: there is catastrophically more code, and a human does not have time to read all of it (see the section "Verifying the Result").

## Compatibility

All current flagship models (Claude, GPT, Gemini) and the major agent tools (Claude Code, Codex, Antigravity, Grok Build, Copilot) work with this approach and do not require any extra tools. Specific model versions are deliberately not listed here: they change every few months.

## Tools

There are many ready-made tools for SDD: [Kiro](https://kiro.dev) from AWS, [spec-kit](https://github.com/github/spec-kit) from GitHub, OpenSpec, BMAD, and others. They give an easy start, so you can try SDD without building your own process from zero.

At the same time, such tools impose many structures and conventions that may be unnecessary or not suitable for your project. Anything unnecessary consumes precious context window size and can make the result worse. Also, universal solutions do not let you fully use the newer and more specific capabilities of agents, and it is these solutions that push most strongly toward big design up front.

If you want to start somewhere but do not know where, it can be a good option. But once you have enough understanding and experience, a custom SDD process usually gives a better result.

## What Is No Longer Current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed. "Correction" marks a claim that was inaccurate already at the time of writing._

- _Was current as of spring 2026:_ ~~Specification Driven Development is a return to a more classical waterfall strategy of working with code.~~ It is the pull toward waterfall that turned out to be the main problem of the approach. The specification remains central, but it grows iteratively and is backed by code.
- _Was current as of spring 2026:_ ~~The key is to allow yourself to have no code until the very last moment.~~ Code is cheap and is the most accessible means of checking the specification. It is worth having it early, as temporary code, and throwing it away once it has done its checking.
- _Was current as of spring 2026:_ ~~A single minimal atomic unit of the plan must fit into the model's context - around 1k to 3k lines of code. Crossing this threshold should be treated as critical.~~ Models with new harnesses decompose on their own. The boundary of a task is now determined by verifiability, not size.
- _Was current as of spring 2026:_ ~~Your system prompt should state firmly that the model must **never** make assumptions and must ask questions instead.~~ Such a ban kills autonomy. Instead of it: an assumptions journal with an audit, and a strict ban only in critical areas.
- _Was current as of spring 2026:_ ~~Modern AI is an excellent translator, but an unreliable analyst and decision-maker.~~ Within a single fragment the model analyzes well. It is unreliable in system effects and in decisions for which the knowledge is not in the context.
- _Was current as of spring 2026:_ ~~Models: Opus 4.6, Gemini 3.1 Pro, GPT 5.3 Codex.~~ Several generations of models have changed since then; the article no longer keeps a list of versions.
- _Correction:_ ~~The pioneer among ready-made tools for SDD is spec-kit from GitHub.~~ spec-kit was not the first: BMAD and Kiro appeared earlier, and there are now many more tools.

## Sources

- [Spec-Driven Development & Spec-Kit - Microsoft Developer Blog](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)
- [Spec-Driven Development with AI: Get Started with a New Open Source Toolkit - GitHub Blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- [SDD Tools - Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- [Spec-Driven Development: The Waterfall Strikes Back - Marmelab](https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html) - criticism of the approach's waterfall nature.
- [Harness engineering: leveraging Codex in an agent-first world - OpenAI](https://openai.com/index/harness-engineering/) - on checking architectural rules mechanically.
- [Building a C compiler with a team of parallel Claudes - Anthropic](https://www.anthropic.com/engineering/building-c-compiler) - on the role of verifier quality in autonomous work.
- [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270) - on fitting solutions to tests.
