# 3. Stating a task for an LLM: a clear task and completion criteria

_This article was rewritten as of December 2026. Earlier it was about prompting techniques in chat. Claims that are no longer current are collected at the end, with an explanation of what changed._

Just a year or a year and a half ago, the quality of a model's answer depended heavily on how exactly the request was worded, and building prompts was a separate skill. Now most of those techniques are either built into agents (system prompts, planning mode, exploring the code before a change) or simply no longer affect the result.

It is easy to draw the wrong conclusion from this: that stating the task no longer matters. What is actually outdated is controlling the *way* the work is done: what role to give the model, in what order it should think, what structure the prompt has. The precision of the *problem statement* and of the *completion criterion* is not outdated. On the contrary, it is the main thing a human brings into an agent's work.

## What a good task statement consists of

1. **Task and intent.** What needs to be done and why. Intent lets the model correctly decide what the statement does not cover.
2. **Completion criteria.** By what signs the work is considered done: what must work, what form the answer has, how complete it must be, which cases must be considered.
3. **Way to verify.** How the agent itself can make sure the criteria are met: tests, a command to run, a browser scenario, reference data. An agent that can check itself iterates until it gets the result. An agent without that ability stops at something plausible.
4. **Constraints and boundaries.** What must not be touched, which decisions are already made, where it should stop and ask.

Context matters here by its quality, not its volume. Everything extra dilutes the model's attention, and whatever is missing, the model fills in with assumptions.

## Example: a short task on which even the newest models fail

The request:

> In space, two tungsten spheres are flying toward each other along one straight line. The spheres rotate around the axis of flight, clockwise when viewed from behind in the direction of motion, and the rotation speed of the first is twice that of the second. The flight and rotation speeds do not exceed what the material can withstand, and the collision has some elasticity. What will be the mutual angle of separation in the laboratory frame after the collision, short and clear?

The model's answer: "180° - the spheres fly back apart along the same straight line." The explanation correctly says that the impact is central and the contact point lies on the rotation axis, so there is no sideways deflection. At the end there is a caveat: if the masses differ a lot, both spheres may fly in the same direction (0°).

The complete answer: "180°, 0°, or does not exist." The masses and speeds are not given, so three cases are possible: the spheres fly apart in opposite directions (180°), move in the same direction (0°), or one of them stops, and then the angle is undefined.

_The example was obtained on Claude Fable 5.2 in December 2026; the request was in Ukrainian and is translated here. A model's answer is probabilistic, so the effect may not appear on the first try: in the measurement below, the third case is not mentioned in 56 answers out of 60 with this request._

What went wrong:

- **The completion criterion stayed in the author's head.** The request did not say that all cases must be listed, so the model decided on its own what was essential in the answer. The addition "short and clear" was not the cause: without it, Fable loses the third case almost as often (see the measurement below).
- **A conditional result given as the answer.** The model picked the most likely case (similar masses) and presented a conditional result as the answer. It put the assumption into a caveat at the end rather than into the answer itself, and did not mention at all the case where the angle is undefined.
- **An unread constraint.** The condition about the strength of the material rules out one more case where the angle does not exist: destruction of the spheres. This is a signal that the author is going through exactly such cases, but the model did not use it and did not look for other similar cases.

As a result, an edge case was missed in a one-dimensional task a few dozen words long. In software, edge cases are exactly where failures happen most often.

It was enough to name the criterion:

> ...List all possible values of the mutual angle of separation in the laboratory frame depending on the masses and speeds, including the cases where the angle is undefined. Answer in one line.

There is nothing here from the prompt engineering arsenal: no role, no request to think step by step. Only the statement has changed: it names which answer counts as complete. In the measurement below, even three words were enough: "list all options".

## Why this example matters more than it seems

**Sensitivity to form has dropped, sensitivity to content remains.** Over the last year or year and a half, models have become dramatically less sensitive to the form of a request: the order of its parts, roles, and "magic" wording now change little. But a single ambiguity in how the goal is worded causes a huge problem even on a school physics task.

**This is not only about a request from a human.** In a long autonomous run, agents constantly state tasks to one another: the orchestrator to subagents, one stage to the next, compressed history to the continuation of the work. Every such handoff is the same kind of task statement with the same risks. If there is no external correction between steps, what was missed at one step quietly passes into the next ones, and the error accumulates.

**The chance of missing nothing drops with every step.** The example shows that, despite all the progress of models, there is still a chance of missing something significant at a single step. Then the chance that nothing significant is missed along the whole chain of steps falls steadily for this reason alone, and it is not the only one. That is why autonomous work critically needs reliable verifiers: they are the external correction that holds back the accumulation of error.

## Compressing to the essentials is a weak spot of models

The answer in the example is not just short. The model compressed it to what it considered essential, and the third case did not make it in. This is a general problem, not a quirk of one request: compressing to the essentials is a weak, not a strong, side of LLMs. Where the tendency to compress comes from does not matter:

- from the training (fine-tuning) of the model itself;
- from system instructions and skills that compress results to save tokens and time: built into the tool, your own, or ready-made ones like caveman (terse answers) or ponytail (the smallest sufficient solution);
- from the request itself ("short and clear");
- from the summaries agents use to hand work over to one another, and from compressing the history of a long session.

What matters is that compression loses very simple things, where nobody expects a loss. And then the loss spreads: the next steps rely on an already incomplete result, and this can radically change the course of the whole task.

### The measurement

The task from the example was run in three wordings that differ only in how the question ends: "..., short and clear?", no addition, and "..., list all options?". The runs used the original Ukrainian text of the task and the endings. Each wording got 60 attempts on each of three models, Claude Fable 5.2, Claude Opus 5.5, and Claude Opus 5.6, at the xhigh effort level: 540 answers in total. Each attempt is a separate launch of the console agent Claude Code 2.1.310 (`claude -p`) in an empty folder, without tools, memory, or user instructions. Apart from the task text, the model sees only what the tool itself adds: the built-in system prompt and service data about the environment and the account. According to the models' own answers, there is no direct demand for brevity there, but there is a general instruction to give a recommendation rather than an exhaustive survey. This prompt is not the same for different models and changes slightly over time, so the difference between models was checked separately (see below). The answers were labelled by a separate run of Fable 5.2 that did not know which wording an answer was given to. The labels were compared with a keyword search and spot-checked by hand.

The share of answers in which the third case, one of the spheres stopping, is not mentioned at all (95% Wilson confidence interval in parentheses):

| How the question ends | Fable 5.2 | Opus 5.5 | Opus 5.6 |
|---|---|---|---|
| "..., short and clear?" | 56 of 60, 93% (84-97) | 55 of 60, 92% (82-96) | 17 of 60, 28% (19-41) |
| no addition | 50 of 60, 83% (72-91) | 30 of 60, 50% (38-62); in the repeat 45 of 60, 75% (63-84) | 5 of 60, 8% (4-18) |
| "..., list all options?" | 0 of 60 (0-6) | 0 of 60 (0-6) | 0 of 60 (0-6) |

Whether the difference can be explained by chance (Fisher's exact test):

| Comparison | p |
|---|---|
| Opus 5.6 vs Opus 5.5 and vs Fable 5.2, request with no addition | less than 0.001 |
| Opus 5.6 vs Opus 5.5 and vs Fable 5.2, "short and clear" | less than 0.001 |
| Opus 5.6: "short and clear" vs request with no addition | 0.008 |
| Opus 5.5: "short and clear" vs request with no addition | less than 0.001; vs the repeat 0.026 |
| Fable 5.2: "short and clear" vs request with no addition | 0.15, not significant |
| Request with no addition vs "list all options" | less than 0.001 for Fable 5.2 and Opus 5.5; 0.057 for Opus 5.6, which loses little anyway |

**Is the difference really in the model.** The built-in system prompt differs in size between the three models, so the table alone does not prove it. That is why the request with no addition was run once more: with a short system prompt, the same for all, instead of the built-in one (the tool still adds the service data), 40 attempts per model, interleaved and at the same time.

| System prompt | Fable 5.2 | Opus 5.5 | Opus 5.6 |
|---|---|---|---|
| the same for all | 35 of 40, 88% (74-95) | 29 of 40, 73% (57-84) | 4 of 40, 10% (4-23) |

The advantage of Opus 5.6 held in full (p less than 0.001 vs both models), so it is a property of the model and not of the tool's instructions. The difference between Fable 5.2 and Opus 5.5, on the other hand, was not confirmed (p = 0.16). The first run of Opus 5.5 gave 50%, and the repeat a day or two later gave 75% (p = 0.008). The cause was not established, but the conclusion is practical: one measurement on one model can differ noticeably from a repeat.

The 0° case is named in 539 answers out of 540. But in the first two wordings the main answer was almost always a single number, 180° (346 answers out of 360), and the other cases appeared further on as caveats. Opus 5.6 is no exception here: in all 120 such answers it starts with 180°, and when it does mention the third case, it does so closer to the end.

If we also require words saying that the angle is undefined in this case, as in the complete answer above, the losses are greater: 60 and 57 of 60 for Fable 5.2, 58 and 45 for Opus 5.5, 42 and 14 for Opus 5.6 in the first two wordings, and again none in the third. This does not change the order of the models.

This is one task, one language, one tool, models from one vendor, and one effort level, so the figures show that the effect exists, not how large it will be in other conditions. Anyone can repeat the measurement, but the attempts must be truly context-free. Subagents may not be suitable for this: in a trial run, the agent tool passed them messages from the conversation where this example was discussed, and all 4 answers to the first two wordings came out complete. The run script and all 720 labelled answers, including the repeat and the check with the same prompt, are in [experiments/ai_3_compression](../experiments/ai_3_compression/): the tables can be recomputed from them without running the models.

### Conclusions

- **Models compress even without being asked.** With no addition at all, Fable 5.2 does not mention the third case in 83% of answers, and Opus 5.5 in 50-75% depending on the run. With a short system prompt instead of the built-in one, they lost it no less often, so the tool's built-in instructions are unlikely to be the reason.
- **The quality of compression depends on the model, and there is progress here.** With no addition, Opus 5.6 loses the case in only 8% of answers. It also reasons less while doing so: a median of 1052 tokens versus 1525 for Opus 5.5. But the request "short and clear" raises the losses to 28%.
- **An explicit request to compress adds losses.** With "short and clear", Fable 5.2 and Opus 5.5 lost the case in 92-93% of answers, and Opus 5.6 in 28%. For Opus 5.6 this is more than three times as often as with no addition, for Opus 5.5 it is 1.2-1.8 times. For Fable the difference is not statistically significant: it compresses almost to the limit even without being asked.
- **The loss is not the price of brevity.** The correct answer here is no longer than the one with the gap: "180°, 0°, or does not exist" fits on the same line as "180°". The data show this too: with no addition, the answers that mentioned the third case are practically the same length as those that lost it (a median of 1330 and 1324 characters for Fable 5.2, 1701 and 1678 for Opus 5.5, 1933 and 1961 for Opus 5.6). Opus 5.6 answers are 9-15% longer than Opus 5.5 answers overall, but within each model length here is not related to the loss. The model loses the case not for lack of space but because it wrongly decides what is essential here.
- **Naming the criterion solved the problem on this task.** The three words "list all options" gave a complete answer in 180 attempts out of 180. This has a price: answers became 11-27% longer, and 1.5-1.9 times more reasoning was spent.

For now, training a model to be this meticulous in general is not a workable option: it would become too slow and heavy on tasks where the list is non-trivial and not worth the effort. And models often lack the general "common sense" a human relies on for truly correct compression to the essentials. That is why completeness has to be set by the task statement.

Hence a distinction that is important to keep clear. There are practices that usually no longer improve accuracy on modern models: roles like "imagine you are a senior developer", "magic" wording. And there is a good task statement, like "list all options" in this example. The former tries to control how the model works; the latter names which result counts as complete.

The CAVEWOMAN study (see the sources) gives a similar picture on other tasks: compressing the answer reduces cost; compressing the task statement collapses accuracy and does not reduce cost; and on models without reasoning, about half of the answers under compression, even though correct, no longer cover the content of the model's own uncompressed answer. Ready-made skills have safeguards of their own: caveman does not shorten security warnings, and ponytail ends the answer with a list of what was skipped. But these too are instructions, that is, probabilistic measures.

So wherever a result is compressed, countermeasures are needed:

- name explicitly what must not be shortened: the list of cases, the assumptions made, the constraints, the checks that were not passed;
- do not compress the statement when handing a task to a subagent: the goal, the criteria, and the boundaries must arrive in full;
- compress the presentation, not the content: the full result must stay in a file or a log, even if a short summary goes into the answer, and the next step must read the file, not the summary;
- check completeness with an independent verifier against an explicit list of what the result must contain, instead of relying on a condensed report.

### Progress is already visible

Opus 5.6 came out while this article was already being written, and it compresses considerably better than its predecessors. Still, misses in 8-10% of answers even without a request to compress are too many: roughly every tenth answer to a short school task remains incomplete. If the improvement continues and is not rolled back in the next versions, summarization will become truly much more reliable. This will affect two things:

- **Requirements for the task description.** The less often the model loses something important on its own, the less will have to be spelled out explicitly.
- **Stability of long scenarios.** Compression happens inside them constantly: subagent reports, handing work over between stages, compressing the session history. The less is lost at each such step, the longer an agent works without accumulating error.

For now this is an expectation, not a reason to give up the countermeasures.

## Which of the former practices are still useful

1. **A plan before execution.** For complex tasks, first get a plan and review it before work starts. This is the cheapest point of intervention. Most agents have a built-in planning mode for this.
2. **Keeping state in files.** For large tasks, the plan and the marks of completed steps should live in an `.md` file, not only in the context. This helps refresh context without losing progress and make intermediate commits.
3. **Alternatives and criticism.** When designing solutions, it helps to get several alternatives, compare them, and discard dead ends.
4. **Counterexamples.** Ask for a scenario where the proposed approach will not work: "Under what conditions will this algorithm be inefficient?", "What edge cases can cause problems?" This works best in a separate context that has not seen the reasoning of the solution's author.
5. **Quality criteria.** Evaluate solutions by maintainability, scalability, reusability, security, performance, and so on. Not all at once: pick the 3-4 most important for the current task and set priorities. In essence, these are the same completion criteria.
6. **The TDD approach.** First empty contracts, then tests, and only then code. The tests here are a completion criterion expressed in a form the agent can check itself.
7. **Manual help.** If you see the AI "stuck," stop it and help by describing exactly what you did. Then it can continue and adapt.
8. **Sources for facts.** For decisions based on facts about technologies or libraries, require links. Agents with web search give real sources, but you still need to check that the source really says what is attributed to it.
9. **Language.** Express your thoughts clearly, without extra information, in the language you know best.

Working with the model's assumptions and the assumptions journal are covered in [ai_8.md](ai_8.md).

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed._

- _Was current as of spring 2026:_ ~~Prompt engineering techniques appeared in response to the high sensitivity of models to the wording and structure of the request, and it is worth using them regularly.~~ Sensitivity to the form of a request has dropped dramatically, and the techniques themselves are built into agents. Sensitivity to the content of the statement remains: a single ambiguity in the goal leads to a miss even on the newest model. What remains hard is the statement itself: what to do, how to tell that it is done, and how to verify it.
- _Was current as of spring 2026:_ ~~Give the AI a role: "You are a senior .NET developer with 10+ years of experience. Write production-ready code."~~ This gives no noticeable gain in quality: that was already the case on the models of 2023-2024 (see the study on roles in the sources). And manually overriding a role on top of an agent's system prompt can contradict it. Specialization is set through custom agents and skills.
- _Was current as of August 2025:_ ~~Explicitly ask to create a plan before doing the task and to verify the cause-and-effect relationships.~~ Planning is built into agents as a separate mode.
- _Was current as of spring 2026:_ ~~If the task touches a large body of existing code, ask to explore the integration points.~~ Agents explore the code before a change themselves.
- _Was current as of spring 2026:_ ~~To reduce hallucinations, it sometimes helps to ask for a confidence level from 1 to 10.~~ A model's numeric self-assessment is not a reliable indicator of answer quality.
- _Was current as of spring 2026:_ ~~The best prompt structure: context, task, notes.~~ The form of the request no longer matters. What matters is that it contains the task with its intent, the criteria, the way to verify, and the boundaries.
- _Was current as of spring 2026:_ ~~Modern models often generate non-existing or inaccurate links.~~ Agents with web search cite real sources. Invented links remain a problem where there is no search.

## Sources and further reading

- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) - Anthropic, including why an agent needs a way to verify its own work.
- [Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) - Anthropic, overview.
- [Prompt engineering best practices](https://platform.openai.com/docs/guides/prompt-engineering) - OpenAI, guide.
- [Prompt Engineering Guide](https://www.promptingguide.ai) - DAIR‑AI, continuously updated.
- [When "A Helpful Assistant" Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models](https://arxiv.org/abs/2311.10054) - a study on 2023-2024 models showing that roles in the system prompt do not improve answer quality.
- [CAVEWOMAN: How Large Language Models Behave Under Linguistic Input and Output Compression](https://arxiv.org/abs/2606.24083) - a 2026 study of what is lost when the input text and the model's answers are compressed.

The history of techniques that are now built into models and agents:

- [Chain‑of‑Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) - J. Wei et al., 2022.
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) - S. Yao et al., 2022.
- [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601) - S. Yao et al., 2023.
