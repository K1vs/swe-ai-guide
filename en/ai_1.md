# 1. AI - tool #2 right after the developer's mind

_This article was updated as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

Modern AI in development is a jump beyond a “better IDE”: it adds speed, reduces routine to zero, and raises quality by freeing human time that can be used for well‑known quality practices that never had time. Used correctly, AI does not replace thinking; it amplifies it, turning ideas into results much faster and more reliably.

## Why now

- **Accessibility**: getting started is very simple. You can proceed step by step, adding new AI use cases as needed and as you are ready.
- **Context**: models with modern scaffolding hold the context of whole tasks, and split large tasks between subagents themselves.
- **Quality**: given a clear goal and a way to verify it, AI performs tasks with a quite acceptable level of quality. The human sets the goal, the criteria, and the boundaries.
- **Speed**: for almost any development task, it is already more profitable to involve AI than not to involve it. Sometimes the gain is small, sometimes it is very large, but the default strategy has changed: if a task can be given to AI safely and in a meaningful way, it is usually faster than doing it fully by hand. At the same time, the feeling of speed-up is usually greater than the effect measured at the team level, so estimates and plans call for caution; for the measurements see [ai_7.md](ai_7.md).
- **Tools**: today AI is not just a bare model that can only chat, but a powerful tool that can do many tasks with minimal human involvement. This almost solves last years’ problem where explaining context to AI and applying the result took longer than doing the task yourself.

## Where to start if you write code by hand

Below are short scenarios of assisted work: the human builds the code and leads AI step by step. For agentic work with frontier models, this manual mode is already outdated: the agent finds the needed files itself, writes the tests itself, and iterates until it gets the result, while the human provides the goal, the criteria, and the way to verify (this is covered in the next section and the rest of the series). Still, these scenarios can be useful in two cases: during a transition period, while you or your team are only starting to build AI into the process, and when access to models is limited, for example when compliance allows only local models. What they say about verification and boundaries (check the tests themselves, do not give write access to production data) holds in any mode. The list is not exhaustive, and everything is described very briefly.

### 1) Tests: unit and integration

- **Describe the API**: describe the API of the module you test right away. Add the file or folder with it into context.
- **State what must be proven**: describe the behavior, invariants, and edge cases the tests must cover, not each test separately. The agent can write out the set of tests itself.
- **Check the tests themselves**: a test that does not fail on a broken implementation proves nothing. Make sure the tests check the requirement and are not fitted to the existing code.
- **Grow gradually**: “happy path” → negative scenarios → edge cases. The more tests the module has, the better AI generates the next, more complex tests.

Result: good test coverage for little cost that can grow gradually; the cost of each new test keeps decreasing.

### 2) XML comments, logs, traces

- **Automate built‑in documentation**: if the method body is clean and without “spaghetti,” AI confidently completes XML comments, parameter and return descriptions.
- **Logging and tracing**: provide a template for what and how to log, and the agent will do it quickly. For new code, it is enough to record these rules in the project instructions for the agent, and it will add logs itself.

Result: documentation and diagnostics do not slow you down, do not overload the developer, but sharply improve observability and clarity of the program’s behavior.

### 3) Implement business logic by contract

- **Business logic**: copy the required fragment of the requirements into context or refer to the ticket number in Jira (if MCP is available).
- **Contract**: define the contract and create an empty method with the signature that needs to be implemented.
- **Tests**: write tests for the contract according to the requirements; if the ticket has acceptance criteria, AI will cope with minimal interventions.
- **Implementation**: ask AI to provide the implementation - it will write code that meets the requirements, the contract, and the tests.
- **Iterate**: adjust the code as needed, by hand or with the agent, until it is correct and meets the desired quality.

Result: fast and high‑quality implementation of business logic.

### 4) Work by analogy and spread solutions

- **Create an example**: create the example you need to spread, manually or with AI assistance.
- **Add to context**: add the example to context and describe what to pay attention to in it.
- **Spread**: specify where to apply the example, and AI will do it for you.

Result: scaling best practices without manual routine and standardization of style and practices.

### 5) Test HTTP requests and SQL scripts

- **HTTP**: by looking at the code, especially if it has well‑documented public contracts, AI can create the needed test request for Curl / VS Code REST Client according to your wishes.
- **SQL**: using database extensions (for example, PostgreSQL for VS Code, or a CLI tool like psql), AI can create a script to create test data or collect data from the DB and analyze it. For its work, AI can rely on the DB schema, example data, and how your code uses it, so even a basic task description gives a good result. The main rule is to never grant write access to the production DB.
- **HTTP + SQL**: together this allows AI to perform the needed check from your text description. If the check scenario is successful, you can save it as an integration test.

Result: faster testing and problem diagnostics.

## The main mode today: almost any task with a clear goal and a way to verify it

This is no longer an assisted mode: the agent works on its own, while the human sets the goal and the criteria and checks the result.

- **Goal and criteria**: if you have a clear description of what should come out and criteria by which it can be checked, AI can do not only separate typical subtasks, but almost any kind of development work.
- **Way to verify**: an agent that can run the check itself iterates until it gets the result. The faster and more reliable the check, the larger the task you can hand over as a whole.
- **Decomposition**: it is worth cutting a task in advance where the result is hard to verify as a whole or where a human decision is needed. Modern agents do the rest of the decomposition themselves.
- **Natural consequence**: this leads directly to the SDD approach, where the specification, acceptance criteria, and means of verification become the central part of the process. More about this is explained in [ai_8.md](ai_8.md).

Result: AI can be used effectively not only for separate "convenient" scenarios, but for almost any task if it has a clear goal and a way to verify the result.

## The importance of AI in development

Today, starting to use AI in development is more important than the switch from a plain text editor to an IDE was a decade ago.

The switch “Notepad → IDE” gave autocompletion, refactoring, and debugging. Adding an AI agent gives:

- **Artifact creation**: tests, mocks, built‑in documentation, telemetry, method implementations, mappings, validations - not just “helps you write,” but “does the writing itself” from your task description.
- **Structured transformations**: complex refactoring by example or by a description across a large volume of code.
- **Code behavior analysis**: answers to how the code works, what problems are possible, what solutions exist; explanations of the cause of an already found problem.

This is a larger step than just a “better editor.” It is adding a second performer to your team. Right now, using AI in development is more important than using an IDE has been in the last 15 years.

### Not only speed: quality and reliability

- **More time for design**: AI removes routine and frees hours for domain modeling, contract alignment, and simplifying the architecture.
- **Large refactorings**: multi‑stage changes can be made quickly, and better test coverage (thanks to their low cost) increases refactoring safety.
- **Less “magic”**: where there used to be “magical” frameworks to reduce boilerplate, now you can write explicit, transparent code - the agent will generate the boilerplate. Clarity > magic.

### Synergy with DDD

- **Unambiguous context**: bounded context, ubiquitous language, aggregates, invariants - this is exactly what LLMs need. Clear names and boundaries minimize ambiguity.
- **Turning design into code**: time spent on design pays back immediately because AI can work faster and more autonomously when there is a clear technical design.
- **Evolution without breaking the language**: when the business changes, the agent allows quick updates while keeping the unity of the ubiquitous language in reality and in code.

Conclusion: DDD reduces complexity and gives AI a high‑quality, bounded context; AI reduces the cost of implementing DDD and prevents Time‑to‑Market growth.

### Synergy with TDD

- **Cheaper tests**: the time spent on writing tests is the main pain of TDD. AI radically lowers the cost of creating and maintaining tests.
- **Tests as a specification for LLM**: every test is a precise expectation. The agent “understands” what is wanted and has an explicit success criterion.
- **Caution**: an agent that writes both the code and the tests for it is checking itself. Tests that serve as an acceptance criterion must be reviewed independently and protected from changes during implementation.

Together: TDD makes requirements clearer for AI, and AI removes the cost barrier for tests.

### Anti‑patterns to avoid

- Tasks without a completion criterion and a way to verify. Task size by itself is no longer a problem, but a task for which it is impossible to tell whether it is done still is.
- Unclear names and no contracts. Introduce a glossary and lock down the interfaces before code generation.
- Complex and non-typical tasks without preparation. Trying to solve such a task directly through an AI agent, without a specification and means of verification, usually only wastes time and tokens.
- Accepting the result based on the agent's report. You need evidence: the results of checks, run logs, a journal of the assumptions made.

## In closing

The most important synergy is between the human brain and AI. LLMs generate many simple, trivial things instantly, confidently solve complex tasks with a clear goal, and analyze well locally: they find the cause of a defect, a contradiction in requirements, a mismatch between code and specification. The weak spot of AI is the coherence of the system as a whole: in complex systems it often misses the transitive effects of elements on one another. Humans remain irreplaceable where one needs to keep the system as a whole in mind, define the goal and the criteria, choose a trade-off, and make a decision for which the knowledge is not in the context. Together this lets you move faster and more reliably: the machine executes and checks, and the human directs and defines what counts as a result. AI is tool #2, and because of that it turns a strong developer’s mind into a team able to build a quality product significantly faster.

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed._

- _Was current as of August 2025:_ ~~Some tasks, especially simple and typical ones, AI can do much faster than a person; the share of such tasks is small.~~ With AI involved, it is more profitable to do almost any task.
- _Was current as of spring 2026:_ ~~This is a list of short examples you can start using today; it is a good start.~~ The scenarios with manually adding files to context and step-by-step implementation remain for those who write code by hand. For agentic work they are outdated, but they can be useful during a transition period and when access to models is limited.
- _Was current as of spring 2026:_ ~~Do not give the agent a too general request like "write tests for all methods." Describe each test separately: name, preconditions, steps, expectations, and what to mock.~~ It is enough to state what the tests must prove; the agent can write them out itself. What needs checking is the tests themselves.
- _Was current as of spring 2026:_ ~~For new code, rely on autocomplete which adds the needed log by context in seconds.~~ Writing code by hand with autocomplete is now rarely the main mode of work.
- _Was current as of spring 2026:_ ~~One task atom must be small enough to fully fit into the model's working context.~~ Agents decompose on their own; the boundary of a task is determined by how easy it is to verify.
- _Was current as of spring 2026:_ ~~Overloaded "do everything at once" prompts. Better: small, sequential tasks with clear artifacts at each step.~~ A large task with a clear goal and a check is done as a whole.
- _Was current as of spring 2026:_ ~~Humans remain unmatched where there is uncertainty: they form hypotheses, choose trade-offs.~~ Only the part about hypotheses is outdated: the model forms local hypotheses well. Choosing trade-offs, the coherence of the system as a whole, and decisions for which the knowledge is not in the context stay with the human.

## Recommended links

- Vaswani et al., "Attention Is All You Need" (2017): [arxiv.org](https://arxiv.org/abs/1706.03762)
- Kaplan et al., "Scaling Laws for Neural Language Models" (2020): [arxiv.org](https://arxiv.org/abs/2001.08361)
- Wei et al., "Chain‑of‑Thought Prompting Elicits Reasoning in Large Language Models" (2022): [arxiv.org](https://arxiv.org/abs/2201.11903)
- METR - "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity" (2025): [metr.org](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- METR - "We are Changing our Developer Productivity Experiment Design" (2026): [metr.org](https://metr.org/blog/2026-02-24-uplift-update/)
- DORA - "State of AI-assisted Software Development" (2025): [cloud.google.com](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- Vaughn Vernon - "Implementing Domain‑Driven Design" (Addison‑Wesley): [informit.com](https://www.informit.com/store/implementing-domain-driven-design-9780321834577)
- Vaughn Vernon - "Domain‑Driven Design Distilled" (Addison‑Wesley): [informit.com](https://www.informit.com/store/domain-driven-design-distilled-9780134434421)
- Kent Beck - "Test‑Driven Development: By Example": [informit.com](https://www.informit.com/store/test-driven-development-by-example-9780321146533)
- Martin Fowler - "Refactoring: Improving the Design of Existing Code": [martinfowler.com](https://martinfowler.com/books/refactoring.html)
