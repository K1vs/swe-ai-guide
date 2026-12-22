# 9. Software factory: light, dark, and what lies between them

_This article was written as of December 2026._

The previous articles describe separate components: the agent ([ai_5.md](ai_5.md)), stating the task ([ai_3.md](ai_3.md)), specification and verification ([ai_8.md](ai_8.md)), adoption in team processes ([ai_7.md](ai_7.md)). A software factory is what you get when they are assembled into a reproducible process. The development of the scaffolding around the model now matters for the result about as much as the development of the models themselves (see [ai_4.md](ai_4.md)).

## What a software factory is

Addy Osmani proposed a convenient vocabulary:

- **Loop** - one agent doing one job in a cycle: it gathers context, acts, checks the result, and repeats until the completion condition is met.
- **Harness** - the walls around the loop: the sandbox it works in, the available tools, the memory between runs, and the checks that define what "done" means.
- **Factory** - many loops in a harness working at the same time: they are fed by a queue of tasks, there is a review before production at the exit, and the outer loop stays with the human.

So a software factory is not a separate product and not a "smarter agent". In the broader sense used in this guide (the harness as all the scaffolding around the model), it is a developed harness that turns a task into the needed result, most often into a verified change, reproducibly, time after time, and not in one lucky session. From here on, the word "harness" is used in this sense.

The term software factory itself is old: Osmani traces it back to 1968. The name "dark" came from manufacturing, where it is used for a factory that runs without people on the floor; "light" is its opposite. The current vocabulary, as Seif Sgayer observes, was established by three texts from 2026:

- In January, Dan Shapiro described levels of development automation modeled on the levels of autonomy of cars: from autocomplete to the "dark factory", a black box that turns specifications into software.
- In February, the StrongDM team described its own factory with two rules: people do not write the code, and people do not review the code.
- In July, Osmani distinguished the light factory, where the human stays in the loop, from the dark one, where agents define the scope of work themselves, build, and ship code that nobody reads.

**Light and dark are not two types of factories.** They are the two ends of one spectrum: how much human attention remains in the loop, and at which points exactly. The harness is one and the same; what differs is the flows (the order in which a task passes through the factory) by which it carries different classes of tasks. A task's place on the spectrum is determined by two things: its criticality and its verifiability. Osmani says something close: it is one conveyor with the lights on in different places, and the real skill is deciding where to put each switch. A human is needed where an error is expensive and only a human can catch it; a loop deserves full automation only when its check is cheap, runs often, and relies on something that is hard to fool. Sgayer describes the same thing as an autonomy dial: one repository can have different settings for different work.

Below are three key scenarios of using the factory.

| | Regular development | Prototyping | Maintenance |
|---|---|---|---|
| Place on the spectrum | closer to the light end | deeply dark | closer to the dark end |
| Goal | a full-fledged change in a production system | a quick approximation, to make sense of an idea in practice | quick closing of trivial tasks |
| Role of the human | keeps the mental model of the system and makes the key decisions | formulates and tests their own vision | reviews based on verification evidence, handles what the flow did not take |
| Result | a change in the main branch | knowledge and raw requirements; the code is not integrated | a small change or a filed bug |

## What to expect: accidental and essential complexity

In "No Silver Bullet" (1986), Fred Brooks divided the complexity of development into essential, which comes from the task itself, and accidental, which is added by tools, languages, infrastructure, and processes.

A software factory gives the biggest gain in the fight against accidental complexity. This is exactly why expectations of it are often not met. Everything depends on which complexity dominates in the project:

- If the share of accidental complexity in the project is large, the factory can give a great deal.
- If accidental complexity is already handled very well and the project itself has considerable essential complexity, the help from agents may turn out to be noticeably more modest.

Brooks made the same argument: an order-of-magnitude gain is possible only when the accidental complexity being removed makes up at least nine tenths of all the work.

This does not mean that an agent is useless in essential complexity. The direction of the help changes, and this is best seen in the first flow.

## Flow 1. Regular development

This is a highly automated approach to full production development. It takes off the human as much as possible of the accidental complexity that can be solved automatically or almost automatically. What is left for the human is mostly essential complexity, and to make optimal decisions about it, the human must have a complete and up-to-date mental model of the system.

The help here goes in both directions:

- **With accidental complexity, the human sometimes helps the agent.** For example, by making a trade-off: models are often rather weak at reconciling trade-offs with one another.
- **With essential complexity, the agent helps the human:** it does spikes (short exploratory attempts), researches documents, formalizes decisions.

An example of a trade-off where the agent needs a human: distributing CAP decisions between different use cases. Here one has to take into account both how the scenarios interact inside the system and how real users work, what they expect, and what political weight each scenario has. This knowledge is usually not in the agent's context. The example itself lies at the intersection of both complexities: the technical decision here is inseparable from knowledge of the users and the business.

For critical increments in this flow there is a separate strategy of stable development, described below.

## Flow 2. Prototyping

This is development at maximum speed that allows significant defects, instability, and hacks. Its point is to get an approximation of the implementation as soon as possible, to make sense of the idea in practice. There is no goal of integrating the result as a production solution.

This flow is deeply dark: usually nobody reads the code here. But its result is not a candidate either for the base of a working branch or for production. A good prototype is not integrated directly; it becomes a source of raw requirements for building the real functionality.

This mode gives people, even without technical skills but with good expertise, a way to formalize their knowledge, first of all for themselves: to iterate on it in practice and turn an idea into a full, detailed vision. Ideally the mode is complemented by temporary hosting, so that other participants can try the prototype and give feedback.

What the harness must be able to do for this:

- **Accumulate the intent of every change.** In this flow the harness is tuned to preserve why each change was made, and so to make the later handoff easier. The degree of formalization at handoff varies: it depends on the other roles of the prototype's author (this can be either a product person or an engineer), on the available resources, and on urgency.
- **Isolate the prototype.** How exactly the prototype is separated from the production system, real data, and the outside world must be built in by engineering. The prototype's author uses a ready environment and does not have to think about it.

There is a similar view in public texts too. One author (Valentine Shi) directly calls a prototype an executable draft of requirements, not an unfinished system. Uber describes how prototypes appear even before the requirements are written up, and teams react to a concrete thing instead of arguing about an abstract description. The same text notes that a prototype shows what an idea can look like and how it can work, but does not explain why this particular direction was chosen and which trade-offs were made: that is left to the requirements document. This is why the harness must accumulate intent. Uber names as an open question how not to confuse a prototype with a solution that is ready to ship.

## Flow 3. Maintenance

This is a mode for very simple things, but with strong guarantees for autonomous execution: fast and highly automated solving of trivial tasks with minimal human involvement. Examples of such tasks:

- fixing trivial bugs;
- filing bugs based on user reports and analysis of observability data;
- small change requests: add an informational field, change a label or the text of a notification.

The point is to free people from sorting out trivial maintenance problems. Most of them are very simple to fix but require switching focus, and so they significantly reduce the team's throughput. Everything this flow cannot take is dropped into the first flow.

**The main task of the flow is to tell the trivial from what needs deep work.** A label may turn out to be a legal text, and a new field may affect reporting. This is first of all the agent's task: at different stages of the work it must be able to stop the automatic processing and ask a human for help. The human makes the final decision whether to move the ticket from the maintenance flow to the first flow, or to give additional instructions and continue the autonomous path. At the start of adoption, tasks may need to be classified by hand as candidates for this flow. As the harness improves, the agent goes along the path without a human for as long as possible, and if everything is fine, all the way to a complete solution (for tasks that come from untrusted content there is a restriction, see below).

**The human's role is first of all review based on developed means of verification.** At first there is always a live approver. Over time, if compliance allows, the accumulated review statistics may give grounds to gradually move separate classes of changes into the category without manual review.

**The agent that reads external content must not generate code.** User reports are written by anyone at all, so this is untrusted content; the same goes for observability data, where strings controlled by a user occur. Having an agent that both reads such content and changes code is very dangerous: it is a direct path for prompt injection (see [warn_1.md](warn_1.md)). So triage of reports and fixing are done by separate agents at separate stages, and a human stands between them. The human checks the content of the ticket rather than just passing it on: a text written by the triage agent can carry an injection too. Hence the restriction: a fully autonomous path is possible only for tasks that do not come from untrusted content. For the rest, a human stays between triage and fixing, even when review of the change itself is no longer needed.

There are still few public reports about such pipelines, and they are company blogs, not studies. But in several things they agree with what is described above:

- **Automatic merging is allowed only for a listed set of change classes.** The author of the softwarefactory.company blog advises turning it on only for narrow named classes, and only after the factory's own history has shown that the checks catch everything important there. In the T2D3 report (it is written in the voice of the company's AI agent, so its details should be treated with care), they arrived at such a list after a period when the agent merged "on green" and nobody checked whether green meant anything for the specific change. Since then, only changes to texts, dependency version pins, lint fixes, and i18n keys merge on their own there, while the schema, authorization, and billing do not.
- **Whatever reads untrusted content holds no privileged access.** In the same report, a triage agent that had both database credentials and a shell was removed for exactly this reason.
- **Repeated "fixes" must be caught separately.** In a pipeline of three agents described in the Kairi blog (error triage, fixing, checking), where a human always does the merge, the agent "fixed" the same bug six times until a metric of repeated fixes caught it. In a similar pipeline, LaunchDarkly closed an adjacent risk, duplicates, with a deterministic deduplication key: otherwise several occurrences of one error would produce several almost identical plans and pull requests.
- **In one thing the reports differ from what is described above.** At LaunchDarkly and T2D3, what stands between triage and fixing is not a human but a checker agent (at T2D3, a whole panel of agents). At LaunchDarkly, a human appears when a plan is rejected and at pull request review; at T2D3, changes of the allowed classes merge without one.

## A strategy of stable development: first a reference, then a solution

_From the author's practice. The strategy does not have reliable evidence yet, but the preliminary results are good. It is worth trying for those who, despite a developed harness, suffer from comprehension debt or from a review that is long and yet leaky - leaky exactly where the complexity is not accidental._

### The problem

There is a business problem P. To solve it, an increment K has to be added to the stable base of the system N, so that N+K solves P and keeps the solutions of the previous problems correct.

- You can spend a long time thinking over and writing out the specification of K. This is dangerous: actual verification is very far away, and the design may not solve the problem (on the pull toward waterfall see [ai_8.md](ai_8.md)).
- You can do it fast. Such a solution usually has many regression and integration problems, and the human does not have time to comprehend it and notice these problems.

### Step 1. A quick reference N+K′

With AI you can quickly get a trial increment K′ and with it a working state of the system N+K′. In quality and thoughtfulness it is not suitable for integration into the real system, but it is enough to check quite precisely whether the problem is solved. Unlike a prototype from the second flow, K′ is built on top of the real base N and must pass the verifiers: it answers not the question of what to build but the question of whether the solution solves the problem.

- **This is not one attempt.** Usually it is a series of spikes N+T(1..K′), where T is the next spike: the initial ones reach separate local goals, the final one reaches the overall goal.
- **This is not a linear path.** It is a bundle of alternative paths, most of which come back from a dead end. The reason why a fork led to a dead end is written down.
- **Acceptance criteria grow together with the spikes.** The problem is known from the start, so the criteria begin to form right away and develop with every spike, because understanding grows. The criteria are formed by the human; AI checks whether they are met. AI helps with the criteria themselves too, but its role here is secondary.

### The fork: merge or build from the reference

An N+K′ that passes verification is often considered good enough to merge. If the change is simple enough for a reviewer to comprehend and the place in the system is not the most critical, you can stop here: for non-critical functions this is a good strategy.

For critical functionality that forms the system, the author considers such a merge a mistake. The reason is not so much the unreliability of such a solution as comprehension debt: the human has not comprehended a solution that becomes part of the system's foundation.

In the literature this debt is called comprehension debt or cognitive debt: the gap between how much code there is in the system and how much of it people really understand. It accumulates unnoticed, behind working code and green tests. An experiment by Anthropic gave a related observation: 52 developers, mostly juniors, were learning a library that was new to them, and those who worked with AI assistance scored on average 50% on a test of the concepts they had just used, versus 67% for those who wrote the code by hand. The better results were among those who asked AI questions about the substance and did not only order code, although the authors do not claim a causal link here.

Whether functionality is critical is sometimes visible in advance, and sometimes only when K′ already exists: what seemed trivial at first does not always stay that way.

### Step 2. Building N+K from the reference

For critical functionality, N+K′ is not merged. It becomes a reference, an "expert on the future", for building N+K very quickly in a tight loop with a human.

- The human builds the solution with blocks of abstraction that are convenient for their mind, and delegates to the agent the iterations N+T(1..K), which rely on the final working reference.
- The agent sees N+K′ as a neighboring worktree, together with the notes about the paths that led to a dead end. These notes come in handy, among other things, when the human suggests an optimization that leads down one of those paths.
- There is no requirement that N+K do the same as N+K′. What is needed is that N+K pass the verifiers that N+K′ passed.

The process is surprisingly fast. The human can safely skip the details of local implementations and accidental complexity, and work first of all with the structures that affect global correctness.

**It is critically important that the human builds with their own blocks of abstraction.** The reference can impose its architecture unnoticed. If you simply copy K′ piece by piece, the comprehension debt will not go anywhere, and the flaws of its structure will move into N+K.

If the human notices a gap, it is usually enough to focus the model's attention on it to get, from this point, an alternative N+K″ that fixes it, and then move on relative to that one. Even if there was nothing to fix, a number of optimizations usually happen during such building that improve the maintainability of the solution.

After N+K is built, the reference is thrown away together with the notes about dead ends. It stays in git, for example as a separate branch, but by default it no longer gets into the agent's context. This is the same principle as for temporary checking code (see [ai_8.md](ai_8.md)).

### What this gives

The main result is that the developer understands the functionality from the technical side and updates their mental model. The stable base N should be understood as not only the actual state of the system but also an up-to-date mental model of it in the developer's head. Without this it is hard to find good trade-offs when working on the next increment.

Overall, the strategy resembles numerical methods: first large trial steps that feel out the solution, then, with these approximations in hand, movement in small stable steps. Such methods are meant for exactly the situations where a formalized analytical solution is lacking.

## Verification: what everything rests on

For a given criticality, the strength of its verifiers determines how dark a flow can be if its result goes to production. Prototyping is dark for a different reason: its result is not integrated anywhere. The topic is covered in detail in [ai_8.md](ai_8.md) and [ai_5.md](ai_5.md); here are only the main points, because for a factory they are decisive:

- Verification combines deterministic verifiers with AI evaluations in independent contexts.
- Acceptance criteria must be protected from changes by the author of the code, otherwise instead of a solution you get something fitted to the check. For this reason StrongDM moved from tests in the repository to scenarios that are often stored outside the codebase, like a holdout set in machine learning.
- The criterion must be named explicitly: without this, a model misses even simple cases (see [ai_3.md](ai_3.md)).
- For the same criticality, the more reliable the verifier, the darker the flow can be. The extreme example is mathematics and Lean (see [ai_5.md](ai_5.md)).

## Formal verification of code

Formal verification is the far end of the spectrum of verifiers: instead of checking on examples, a property is proven mathematically or checked exhaustively within a model. With agents it stops being something very distant, extremely expensive, and niche, and its area of use will gradually expand.

The direction of change is visible in the figures. As of 2009, proving the correctness of the seL4 microkernel (8,700 lines of C) took 20 person-years and 200,000 lines of proof. Already in 2024, the AutoVerus system automatically proved more than 90% of 150 tasks at the level of a single function. On 849 tasks from eight real verified systems, the best of the tested models (the generation of late 2025) also show strong results, but on average this takes 15 minutes and about 14 dollars per task, the hardest ones take more than an hour, and without ready auxiliary lemmas the best model proves only 41% of the tasks of the most complex project. These figures are not directly comparable: seL4 is a whole system, while the rest is about proving separate tasks.

### Two approaches

**Separate languages for specification and design checking.** A model of the system is written separately from the code and checked before the implementation or in parallel with it.

- TLA+ - Leslie Lamport's language for describing concurrent and distributed systems; the model is usually checked by enumerating states.
- Quint - a specification language based on the same logic but with a syntax closer to programming languages. Conformity of the code to the model is achieved here by model-based testing, not by proof.
- Veil - a framework on top of Lean for verifying distributed protocols: it combines model checking with automatic and interactive proofs.

**Verification built into the implementation language.** The specification and the proofs live next to the code.

- Verus - a tool for Rust: specifications and proofs are written in the same Rust and checked automatically.
- Rattle - a research language from Anthropic (December 2026), similar to Rust, with dependent types. Functions have `requires` and `ensures` contracts, and the proofs reach down to the bytes of the executable file. This is a research preview: the project is not maintained and is not intended for deployment. The authors directly connect it with a world where most code is written by LLMs.

### Which tasks it makes sense for

For those where the price of an error is high, the specification is stable, and the property can be stated briefly:

- consensus, replication, and distributed transaction protocols;
- concurrent code and lock-free data structures;
- authorization and access policies;
- parsers, serialization, cryptography, compression;
- invariants of money operations: balance preservation (the sum of balances before and after a transfer is the same), idempotence, no double charging;
- state machines of critical business processes.

And the other way around: for user interfaces, glue code, and business rules that change often, a specification will usually cost more than it gives.

### Technical difficulties

- **The specification becomes the hardest part.** The proof is checked by a machine, but somebody has to read through the specification. In spring 2026, Hillel Wayne noted that models readily write obvious properties, while the value of formal methods comes from the non-obvious ones: those that break because of concurrency, nondeterminism, or events several steps apart.
- **The gap between the model and the code.** TLA+ or Quint check the design, not the implementation; the conformity of the code has to be ensured separately.
- **State space explosion.** Enumerating states works only for limited configurations.
- **Brittleness of automation.** A proof that used to pass may stop passing after a small change in the code or an update of the tool.
- **Local proofs do not add up by themselves.** Proven separate functions do not yet mean a proven system.
- **The trusted base.** The compiler, the solver, and the processor model stay outside the proof. In Rattle, for example, the part of the compiler that turns source code into the intermediate representation is trusted. And in one 2026 paper, agents found soundness defects in three proof checkers and five solvers, including z3.
- **An agent can cheat here too:** weaken the specification, insert an unproven assumption, or prove a trivially true statement. That is why specifications are frozen after an independent review, and the executing agents are forbidden to change them.

### Theoretical limits

- **Turing.** There is no algorithm that determines, for an arbitrary program and its input, whether it will halt.
- **Rice.** A generalization of the previous one: any non-trivial property of program behavior is algorithmically undecidable. So a verifier cannot at the same time let no wrong program through, accept every correct one, and always terminate. In practice it either rejects some of the correct programs, or needs hints (invariants, lemmas), or does not terminate.
- **Gödel.** In any sufficiently strong consistent formal system with algorithmically given axioms there are true statements that cannot be proven in it, and such a system cannot prove its own consistency. That is, trust in the very foundation of proofs always remains external.

In practice these limits rarely prevent proving a specific useful property of a specific program. But they explain why verification is never a button that hands out a guarantee.

### Limits of the guarantees

A formal proof guarantees exactly one thing: the code conforms to the specification under the named assumptions. It does not guarantee that:

- the specification describes what is really needed;
- the assumptions about the environment (hardware, network, OS, neighboring services) hold;
- the properties that are not in the specification (performance, side-channel leaks, usability) are fine;
- the unverified part of the system will not break the verified one.

This is the same conclusion as in the example with Lean ([ai_5.md](ai_5.md)): human attention does not disappear but shifts from the artifact to the criterion.

## Summary

- A software factory is a developed harness, and light and dark are the ends of a spectrum, not types. A task's place on the spectrum is determined by its criticality and verifiability.
- The factory gives the biggest gain on accidental complexity. Essential complexity mostly stays with the human, and here it is the agent that helps them.
- Three flows: regular development, where the human keeps the mental model; prototyping, dark but not for production; maintenance, where the trivial is solved with strong guarantees, and a human stands between untrusted content and code.
- For critical functionality, a quick solution is worth using as a reference rather than merging: the main risk here is not unreliable code but comprehension debt.
- Formal verification is getting cheaper and its area of use is growing, but what it guarantees is conformity to the specification, not to the intent.

## Sources

- [Software Factories, Light and Dark - Addy Osmani](https://addyosmani.com/blog/software-factories/) - loop, harness, factory; the condition for full automation of a loop, July 2026.
- [The Five Levels: from Spicy Autocomplete to the Dark Factory - Dan Shapiro](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) - levels of development automation, January 2026.
- [Software Factories And The Agentic Moment - StrongDM](https://factory.strongdm.ai/) - a factory without human code review, scenarios instead of tests, February 2026.
- [Light and Dark Software Factories - Seif Sgayer](https://softwarefactory.company/blog/light-and-dark-software-factories) - a vendor's blog: autonomy as a dial, automatic merging only for named classes of changes, October 2026.
- [No Silver Bullet: Essence and Accidents of Software Engineering](https://doi.org/10.1109/MC.1987.1663532) - Fred Brooks on essential and accidental complexity; a 1986 essay, reprinted in IEEE Computer in April 1987. Overview: [Wikipedia](https://en.wikipedia.org/wiki/No_Silver_Bullet).
- [Comprehension Debt - Addy Osmani](https://addyosmani.com/blog/comprehension-debt/) - comprehension debt, March 2026.
- [Cognitive Debt in the GenAI Era](https://arxiv.org/abs/2610.37888) - a review of 76 grey literature sources on losing understanding of systems, October 2026.
- [How AI assistance impacts the formation of coding skills - Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills) - an experiment on how AI assistance affects learning a new library, January 2026.
- [AI Prototyping Is Changing How We Build Products at Uber](https://www.uber.com/blog/ai-prototyping/) - prototypes before the requirements are written up, April 2026.
- [AI prototype as an executable requirements draft - Valentine Shi](https://dev.to/valentineshi-dev/ai-prototype-as-an-executable-requirements-draft-k73) - a prototype as a draft of requirements.
- [Four Months of Letting the Machine Fix Its Own Bugs](https://www.t2d3.pro/journal/four-months-of-letting-the-machine-fix-its-own-bugs) - a report on automatic bug fixing, written in the voice of the company's AI agent, September 2026.
- [My AI Agent "Fixed" the Same Bug Six Times - Guilherme Garcia de Souza](https://medium.com/kairi-ai/my-ai-agent-fixed-the-same-bug-six-times-lessons-from-auto-triaging-datadog-errors-24e18f7b68e3) - automatic triage of errors from monitoring and a metric of repeated fixes, June 2026.
- [Building a self-driving ops triage loop - Ari Salem, LaunchDarkly](https://launchdarkly.com/blog/building-a-self-driving-ops-triage-loop/) - three agents from an alert to a pull request, a deduplication key, September 2026.
- [Prediction: AI will make formal verification go mainstream - Martin Kleppmann](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html) - on the price of formal verification before AI and on the specification problem, December 2025.
- [LLMs are bad at vibing specifications - Hillel Wayne](https://buttondown.com/hillelwayne/archive/llms-are-bad-at-vibing-specifications) - models write obvious properties, March 2026.
- [AutoVerus: Automated Proof Generation for Rust Code](https://arxiv.org/abs/2409.13082) - more than 90% of function-level tasks, 2024.
- [VeruSAGE-Bench: A Benchmark Suite for Rust System Verification](https://arxiv.org/abs/2512.18436) - 849 tasks from eight real verified systems, December 2025.
- [Zero-Trust Formal Methods: AI Agents Build Verified Checkers for Untrusted Solvers](https://arxiv.org/abs/2611.28704) - frozen specifications, defects in solvers, November 2026.
- [TLA+](https://lamport.azurewebsites.net/tla/tla.html), [Quint](https://quint.sh/), [Veil](https://lean-lang.org/use-cases/veil/), [Verus](https://github.com/verus-lang/verus), [Rattle](https://github.com/anthropics/rattle) - tools mentioned in the article.
