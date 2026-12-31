# 9. Software factory: light, dark, and what lies between them

_This article was written as of December 2026._

The previous articles describe separate components: the agent ([ai_5.md](ai_5.md)), stating the task ([ai_3.md](ai_3.md)), specification and verification ([ai_8.md](ai_8.md)), adoption in team processes ([ai_7.md](ai_7.md)). A software factory is what you get when they are assembled into a reproducible process. The development of the scaffolding around the model now matters for the result about as much as the development of the models themselves (see [ai_4.md](ai_4.md)).

The three flows (a flow is the order in which a task passes through the factory) described below are shown step by step in an [interactive diagram](https://htmlpreview.github.io/?https://github.com/K1vs/swe-ai-guide/blob/main/en/ai_9_flows.html). If the link does not open, download the file [ai_9_flows.html](ai_9_flows.html) and open it in a browser.

## What a software factory is

Addy Osmani proposed a convenient vocabulary:

- **Loop** - one agent doing one job in a cycle: it gathers context, acts, checks the result, and repeats until the completion condition is met.
- **Harness** - the walls around the loop: the sandbox it works in, the available tools, the memory between runs, and the checks that define what "done" means.
- **Factory** - many loops in a harness working at the same time: they are fed by a queue of tasks, there is a review before production at the exit, and the outer loop stays with the human.

So a software factory is not a separate product and not a "smarter agent". This guide uses the word "harness" more broadly than Osmani does: it is all the scaffolding around the model. In this sense, a factory is a developed harness that turns a task into the needed result, most often into a verified change, reproducibly, time after time, and not in one lucky session.

The term software factory itself is old: Osmani traces it back to 1968. The name "dark" came from manufacturing, where it is used for a factory that runs without people on the floor; "light" is its opposite. The current vocabulary, as Seif Sgayer observes, was established by three texts from 2026:

- In January, Dan Shapiro described levels of development automation modeled on the levels of autonomy of cars: from autocomplete to the "dark factory", a black box that turns specifications into software.
- In February, the StrongDM team described its own factory with two rules: people do not write the code, and people do not review the code.
- In July, Osmani distinguished the light factory, where the human stays in the loop, from the dark one, where agents define the scope of work themselves, build, and ship code that nobody reads.

**Light and dark are not two types of factories.** They are the two ends of one spectrum: how much human attention the implementation gets, and at which points exactly. This is about the implementation, not about human participation in general: the author of a prototype works with it all the time but does not look into the implementation, so the prototyping flow is dark. The harness is one and the same; what differs is the flows by which it carries different classes of tasks. A task's place on the spectrum is determined by two things: its criticality and its verifiability. Osmani says something close: it is one conveyor with the lights on in different places, and the real skill is deciding where to put each switch. A human is needed where an error is expensive and only a human can catch it; a loop deserves full automation only when its check is cheap, runs often, and relies on something that is hard to fool. Sgayer describes something similar as an autonomy dial: one repository can have different settings for different work.

Below are three key scenarios of using the factory.

| | Regular development | Prototyping | Maintenance |
|---|---|---|---|
| Place on the spectrum | closer to the light end | deeply dark | closer to the dark end |
| Goal | a full-fledged change in a production system | a quick approximation, to make sense of an idea in practice | quick closing of trivial tasks |
| Role of the human | keeps the mental model of the system and makes the key decisions | formulates and tests their own vision | the product maintainer checks tickets that come from untrusted content, answers the agent, and accepts texts; the engineer reviews code based on verification evidence and makes technical decisions |
| Result | a change in the main branch | a formed idea with a prototype as the reference, or a rejected idea; the code is not integrated | a small change, a ticket handed over to the first flow, or a rejected ticket |

## What to expect: accidental and essential complexity

In "No Silver Bullet" (1986), Fred Brooks divided the complexity of development into essential, which comes from the task itself, and accidental, which is added by tools, languages, infrastructure, and processes.

A software factory gives the biggest gain in the fight against accidental complexity. This is exactly why expectations of it are often not met. Everything depends on which complexity dominates in the project:

- If the share of accidental complexity in the project is large, the factory can give a great deal.
- If accidental complexity is already handled very well and the project itself has considerable essential complexity, the help from agents may turn out to be noticeably more modest.

Brooks made the same argument: an order-of-magnitude gain is possible only when the accidental complexity being removed makes up at least nine tenths of all the work.

This does not mean that an agent is useless in essential complexity. The direction of the help changes, and this is best seen in the first flow.

## Flow 1. Regular development

This is a highly automated approach to full production development. It relieves the human of as much of the accidental complexity as can be solved automatically or almost automatically. What is left for the human is mostly essential complexity, and to make optimal decisions about it, the human must have a complete and up-to-date mental model of the system, that is, a picture of how it is built and how its parts work together. This is not a condition for starting: at the beginning of a task the developer usually has only a certain base of such a model and deepens it along the way.

The usual path of a task is as follows. Often it starts not with criteria but with a couple of exploratory spikes, that is, short trial implementations: the developer asks the agent to quickly try something on the real system, looks at what came out, and in this way understands how the system is built and how things should be. The code of these spikes is usually thrown away; what remains is the understanding. If the developer already has a good picture of the relevant part of the system, this stage is not needed. With this understanding, the developer forms the acceptance criteria, the agent builds a check from them, and the developer approves it. Then the agent writes code until the checks pass. It makes cheap and reversible assumptions on its own and writes them down in a journal, and asks the developer about the rest (see [ai_8.md](ai_8.md)). The finished change is looked at first by the developer, then by the reviewer, and after the approval the developer merges it. Review is not lifted in this flow even when the factory is mature: the checks can miss a new problem, and then only a human can notice it. This does not mean reading every line: the depth of reading is determined by risk.

The help here goes in both directions:

- **With accidental complexity, the human sometimes helps the agent.** For example, by making a trade-off: models are often rather weak at balancing several trade-offs against each other.
- **With essential complexity, the agent helps the human:** it does spikes, researches documents, formalizes decisions.

An example of a trade-off where the agent needs a human: making separate CAP decisions (what the system sacrifices during a network partition: data consistency or availability) for different use cases. Here one has to take into account both how the use cases interact inside the system and how real users work, what they expect, and what political weight each use case has. This knowledge is usually not in the agent's context. The example itself lies at the intersection of both complexities: the technical decision here is inseparable from knowledge of the users and the business.

The finished change on this path is the final spike, a trial version (N+K′ in the diagram). If it is simple, non-critical, or people already understand how the system works together with it, then after review this version becomes the final one. If it is complex and critical and there is no such understanding yet, I recommend taking it as a reference and building anew. This strategy of stable development and the fork itself are described below.

## Flow 2. Prototyping

This is development at maximum speed that allows significant defects, instability, and hacks. Its point is to get an approximation of the implementation as soon as possible, to make sense of the idea in practice. A prototype can perfectly well be built on the real system too; it is just that the negative consequences for that system are not taken into account here. There is no goal of integrating the result as a production solution.

This flow is deeply dark: usually nobody looks into the implementation here. But its result is not a candidate either for the base of a working branch or for production. Even a good prototype is not integrated directly. In a conversation, the author hands the developer a formed idea and supports it with the prototype and its journal of intents - records of why each change was made. The prototype here is a reference for what the system does, not for how. What in it is intended and what is an accidental defect, the developer clarifies with the author. This is where the first flow begins: the developer explores the system with spikes if needed, forms the acceptance criteria, and the functionality is built anew.

**The specification here is context, not law.** The agent takes from it what is already known about the system: without this, the prototype would come out far from what is needed, or there would be too many questions. But the strictness is lowered on purpose, because a prototype often tests exactly what contradicts a rule in force. For example, the specification says that a cart belongs to one customer, and the idea is a shared cart. An obedient agent would cut off the idea itself. So deviating is allowed, but the agent writes every deviation down in the journal of intents, and at the handoff the developer sees right away which rules will have to be revised. This flow does not change the specification itself: it will be extended in the first flow, when the developer forms the criteria from the vision and the journal.

**There are verifiers here too, but not all of them.** Only the fast critical checks run (the prototype builds, starts, and passes the main scenario), plus an AI evaluation that determines stochastically whether the goal of the current version, that is, the intent written in the journal, has been reached. Regressions, conventions, and duplication are not checked here. What matters is not precision but narrowing the solution space: there can be many obviously broken versions, and if they are filtered out before they reach the human, the human will not spend time on them, and the concentration of potentially good ones among the rest will be higher. So the evaluation returns only an obvious miss to the agent and shows a doubtful version to the author: otherwise it might reject an unusual but successful one. The number of such returns is limited, because the main thing here is speed. Whether the idea itself is good, only the author decides.

**A frequent and useful result is to reject the idea.** It cost one prototype, not finished functionality. The reason is worth writing down in the same journal: if the idea comes back, nobody will have to find everything out again. The prototype itself can be removed, while the journal stays.

This mode gives people, even without technical skills but with good expertise, a way to formalize their knowledge, first of all for themselves: to iterate on it in practice and turn an idea into a full, detailed vision. Ideally the mode is complemented by temporary hosting, so that other participants can try the prototype and give feedback.

What the harness must be able to do for this:

- **Accumulate the intent of every change.** In this flow the harness records why each change was made and where it deviates from the specification, and so makes the later handoff easier. The degree of formalization at handoff varies: it depends on the other roles of the prototype's author (this can be either a product person or an engineer), on the available resources, and on urgency.
- **Keep the options not taken.** If possible, the agent keeps improving one version until the verifiers no longer see an obvious miss in it, and only then shows it to the author. It writes the other paths it could have taken in the same journal and offers them to the author as further directions of search.
- **Isolate the prototype.** How exactly the prototype is separated from the production system, real data, and the outside world must be built in by engineering. The prototype's author uses a ready environment and does not have to think about it.

There is a similar view in public texts too. Valentine Shi, in a post on dev.to, directly calls a prototype an executable draft of requirements, not an unfinished system. Uber describes how prototypes often appear even before the requirements are fully written up, and teams react to a concrete thing instead of arguing about an abstract description. The same text notes that a prototype shows what an idea can look like and how it can work, but does not explain why this particular direction was chosen and which trade-offs were made: that is left to the requirements document. This is why the harness must accumulate intent. Uber names as an open question how not to confuse a prototype with a solution that is ready to ship.

## Flow 3. Maintenance

This is a mode for very simple things, but with strong guarantees for autonomous execution: fast and highly automated solving of trivial tasks with minimal human involvement. Examples of such tasks:

- fixing trivial bugs;
- filing bugs based on user reports and analysis of observability data;
- small change requests: add an informational field, change a label or the text of a notification.

The point is to free people from sorting out trivial maintenance problems. Most of them are very simple to fix but require switching focus, and so they significantly reduce the team's throughput. A task this flow cannot take is either handed over to the first flow or rejected, in which case everything is deliberately left as it is. Rejecting is a full-fledged outcome too; the reason is written down so that the same thing is not analyzed twice, and the source of the signal is adjusted if needed, otherwise the ticket will come again.

**The main task of the flow is to tell the trivial from what needs deep work.** A label may turn out to be a legal text, and a new field may affect reporting. If it has to be decided how the system should behave, and not just a detail clarified, this is no longer maintenance. The same goes for cases where an error is expensive: a fix that can change the amounts in invoices is not a small thing, however simple it may be. It is first of all the agent that must recognize this: at different stages of the work it must be able to stop the automatic processing and ask a human for help. Then the ticket either gets additional instructions and continues along the autonomous path, or moves to the first flow, or is rejected. At the start of adoption, tasks may need to be classified by hand as candidates for this flow. As the harness improves, the agent goes a larger and larger part of the path without a human, and in the classes of changes that people have allowed, if everything is fine, it gets all the way to a complete solution (for the conditions and restrictions, see below).

**There are two human roles here.**

- **The product maintainer** knows the product and the signs of a suspicious ticket but does not have to be an engineer. They check tickets built from untrusted content, that is, from text that anyone at all could have written, and reject suspicious ones, answer the agent's non-technical questions, accept finished texts (content, length, translations), and approve the rules and checks that arose from their answers and comments.
- **The engineer** is primarily a reviewer. They review code, relying on developed means of verification, make critical technical decisions, determine where a task goes if it does not qualify for the automatic path, and approve the rules and checks that arose from their comments and decisions.

The usual path of a task is as follows. The triage agent builds a ticket from a user report or observability data, and the product maintainer checks it; a small request from the team itself skips this stage. The fixing agent assesses whether the task is really trivial, writes the change, and together with the verifiers removes the known flaws. The finished text is accepted by the product maintainer; code is reviewed by the engineer, who also lets the change into the main branch. If at any stage an agent sees or suspects that the task is not trivial, it stops and calls a human. A product question goes to the product maintainer, who will pass the ticket on to the engineer if the task really is not trivial; a technical conclusion goes straight to the engineer. Where the task goes next is decided by the engineer.

**What can be lifted over time is only the review of the finished change, not the check of the ticket.** At first there is always a live approver. Later, certain classes of changes where an error is cheap may go without code review, if compliance and the statistics of previous approvals (how often similar changes were accepted without comments) allow it. The list of such classes is set by people, and whether a change is really on it is checked by the harness, not by the agent itself: nobody would notice the agent's mistake here any more. People do not read the finished text in such changes either: an AI evaluation in a separate context compares it with the ticket. The check of a ticket built from untrusted content is never lifted.

**The agent that reads untrusted content must not generate code.** User reports are written by anyone at all, so this is untrusted content; the same goes for observability data, where strings controlled by a user occur. Having an agent that both reads such content and changes code is very dangerous: it is a direct path for prompt injection (see [warn_1.md](warn_1.md)). Merely restricting such an agent's access to data is not enough here: that protects against a leak, but the harm can also come from the code itself, which will go to production. So triage of reports and fixing are done by separate agents at separate stages, and a human, the product maintainer, stands between them. The maintainer checks the content of the ticket rather than just passing it on: a text written by the triage agent can carry an injection too. The fixing agent does not see the report itself, only the checked ticket. This does not give full protection, but it reduces the risk, so the access of both agents is still limited by deterministic means (see [ai_6.md](ai_6.md)). Hence the restriction: a fully autonomous path is possible only for tasks that do not come from untrusted content, for example for a small request from the team itself. For the rest, a human stays between triage and fixing, even when code review is no longer needed.

There are still few public reports about such pipelines, and they are company blogs, not studies. Three observations are worth taking from them: the first two agree with what is described above, and the third complements it.

- **Automatic merging is allowed only for a listed set of change classes.** The same Sgayer advises turning it on only for narrow named classes, and only after the factory's own history has shown that the checks catch everything important there. In the T2D3 report (it is written in the voice of the company's AI agent, so its details should be treated with care), they arrived at such a list after a period when the agent merged "on green" and nobody checked whether green meant anything for the specific change. Since then, only changes to texts, dependency version pins, lint fixes, and i18n keys merge on their own there, while the schema, authorization, and billing do not.
- **Whatever reads untrusted content holds no privileged access.** According to the same report, a triage agent that had both database credentials and access to a shell was removed at T2D3 for exactly this reason. Triage is now done by a panel of agents without access to the database.
- **Repeated "fixes" must be caught separately.** The Kairi blog describes a pipeline of three agents (error triage, fixing, checking), where a human always does the merge. The agent there "fixed" the same bug six times until a metric of repeated fixes caught it. In a similar pipeline, LaunchDarkly closed an adjacent risk, duplicates, with a deterministic deduplication key: otherwise several occurrences of one error would produce several almost identical plans, and after them several pull requests.

In one respect these reports differ from what is described above. What stands between triage and fixing there is not a human: at LaunchDarkly it is a checker agent, and at T2D3 the same panel of agents that triages user reports decides what to let through to fixing. At LaunchDarkly, a human appears when a plan is rejected and at pull request review; at T2D3, changes of the allowed classes merge without one.

## A strategy of stable development: first a reference, then a solution

_From the author's practice. The first results are good, but I do not have statistical evidence yet. The strategy is worth trying for those who, despite a developed harness, suffer from comprehension debt (the code works, but people no longer have a picture of how) or from a review that is long and yet leaky - leaky exactly where the complexity is not accidental. In the [diagram](https://htmlpreview.github.io/?https://github.com/K1vs/swe-ai-guide/blob/main/en/ai_9_flows.html) it is shown in flow 1, the "Critical functionality" example._

### The problem

There is a business problem P. To solve it, an increment K has to be added to the stable base of the system N, so that N+K solves P and keeps the solutions of the previous problems correct.

- You can spend a long time thinking over and writing out the specification of K. This is dangerous: actual verification is very far away, and the design may not solve the problem (on the pull toward waterfall see [ai_8.md](ai_8.md)). A specification is needed, but it should grow together with the code that confirms it.
- You can do it fast. Such a solution may have many regression and integration problems, and the human does not have time to comprehend it and notice these problems.

### Step 1. A quick reference N+K′

With AI you can quickly get a trial increment K′ and with it a working state of the system N+K′. For complex critical functionality it is not reliable enough: it may contain nonlocal problems that a human without a deep mental model will not catch (see the fork below). But it is enough to check quite precisely whether the problem is solved. A prototype from the second flow can stand on the real base N too, but it ignores the negative consequences for that base. K′ must take them into account and pass all the verifiers, not only the fast ones: it answers not the question of what to build but the question of whether the solution solves the problem.

- **This is not necessarily one attempt.** Usually it is a series of spikes N+T(1..K′), where T is each successive spike: the initial ones reach individual local goals, the final one reaches the overall goal. The first of them are often exploratory: their purpose is not to bring K′ closer but to deepen the developer's mental model. They are judged by the developer: there are no criteria yet, and so no checks based on them.
- **This is not a linear path.** The spikes form a bundle of alternative paths, and most of these lead to a dead end, even if individual spikes reached their local goals. Then you go back to where the paths split and try another one, and the reason for the dead end is written down.
- **Acceptance criteria grow together with the spikes.** The problem is known from the start, but clear criteria often appear only after the first exploratory spikes. They keep developing after that, because understanding grows. The criteria are formed by the human; AI checks whether they are met. AI helps with the criteria themselves too, but its role here is secondary. The criteria and the decisions made along the way are written into the specification: this is how it grows.
- **The check is approved before the agent starts looking for K′.** The agent builds it from the criteria, a human confirms it, and from then on the agent does not change it on its own: otherwise it could fit the check to its own code. When the criteria are extended, the agent updates the check, and the human approves it again.

### The fork: merge or build from the reference

An N+K′ that passes verification is often considered good enough to merge. Whether this is so depends on three things: whether the reviewer has a formed mental model of the system together with K′, whether the increment is complex enough to leave room for nonlocal problems, and how critical the thing it touches is. Critical means that an error in it is expensive or that the rest of the system rests on it. Understanding how the system worked before the change is necessary but not sufficient: the point is how it works together with K′. The reviewer here is anyone who judges the change: the code was written by an agent, so the first to end up in this role is the developer. Whether an increment is complex and critical is sometimes visible in advance, and sometimes only when K′ already exists: what seemed trivial at first does not always stay that way.

- **Such a model already exists, or the increment is simple and the model is easy to complete.** The former happens, for example, when the developer set the structure of the solution before there was any code. It is enough for the developer to have the model: they will pass it on to the second reviewer in a conversation, as described in step 2. Then an ordinary review is enough, even if the change is critical: reading AI code is no harder than reading the code of an average developer (see [ai_8.md](ai_8.md)).
- **There is no such model, and the increment is complex but not too critical.** You can accept a superficial mental model and deliberately treat the rest as implementation details of no fundamental importance. For non-critical functionality this is often a good strategy.
- **There is no such model, and the increment is complex and critical.** I consider such a merge a mistake: to preserve understanding, I recommend taking N+K′ as a reference and building anew.

The point is not that the code is bad: locally, an LLM usually writes well. The trouble is nonlocal problems, when each part is correct but together they work wrongly. An LLM makes them often, and a reviewer without a deep mental model will not catch them. For example, a solution has the blocks "reservation" and "payment", and only "reservation" should change the stock balance. If "payment" changes it too, each block looks correct on its own and the checks may be green, but now two blocks are responsible for the balance, and sooner or later the stock figures will diverge. A known rule is worth writing into the specification and, where possible, checking automatically, but first somebody has to notice that it is needed.

And building a mental model by looking at a complex pull request as a whole will not work reliably: the solution has to be recomposed, and this is exactly what step 2 does. Complexity here is not the size of the change but the connections that both the agent and a human who looks superficially may fail to keep track of.

If such a change is merged as is anyway, comprehension debt remains: the human has not comprehended a solution that becomes part of the system's foundation. The consequence is quite concrete: the chance of missing a serious error now or in the next increment grows.

In the literature this debt is called comprehension debt or cognitive debt: the gap between how much code there is in the system and how much of it people really understand. It accumulates unnoticed, behind working code and green tests. An experiment by Anthropic gave a related observation: 52 developers, mostly juniors, were learning a library that was new to them, and those who worked with AI assistance scored on average 50% on a test of the concepts they had just used, versus 67% for those who wrote the code by hand. The better results were among those who asked AI questions about the substance and did not only order code, although the authors do not claim a causal link here.

### Step 2. Building N+K from the reference

A complex critical N+K′ for which there is no mental model yet is not merged. It becomes a reference, an "expert on the future", for building N+K very quickly in a tight loop with a human.

- The human builds the solution with blocks of abstraction that are convenient for their mind, and delegates to the agent the iterations N+T(1..K), which rely on the final working reference (T here is no longer a spike but a building step).
- The agent sees N+K′ as a neighboring worktree, together with the notes about the paths that led to a dead end. These notes come in handy, among other things, when the human suggests an optimization that leads down one of those paths.
- There is no requirement that N+K do the same as N+K′. What is needed is that N+K pass the verifiers that N+K′ passed and those that were added during the building. An individual block is checked by the ones that concern it, and the finished N+K by all of them.

The process is surprisingly fast. The human can safely skip the details of local implementations and accidental complexity, and work first of all with the structures that affect global correctness, that is, with the blocks, their boundaries, and their connections: for the human, the increment they delegate to the agent and then review contains exactly this. The details inside are written by the agent from the reference and checked by the verifiers.

**It is critically important that the human builds with their own blocks of abstraction.** The reference can impose its architecture unnoticed. If you simply copy K′ piece by piece, the comprehension debt will not go anywhere, and the flaws in the structure of K′ will move into N+K.

If the human notices a gap in a block, the same gap is often in the reference too: for example, the payment was canceled but the reservation remained. Usually it is enough to focus the model's attention on it. The agent fixes the block and proposes a check for this case, and the human approves the check. The reference itself is fixed as well, because the next blocks will rely on it: this gives an alternative N+K″, and from then on it serves as the reference. Even if no gaps were found, a number of optimizations usually happen during such building that improve the maintainability of the solution.

The developer hands the finished N+K over for peer review, and it starts with a conversation. Two people in a dialogue can quickly synchronize the mental model at a level sufficient for a review. This synchronization is itself part of the review: the developer, while explaining the solution, may notice a problem or a gap, and the reviewer may spot one with a fresh eye. Then, with this model, the reviewer looks at the change itself: whether the blocks and the connections really are as explained. With the N+K′ that became the reference, this would not have worked: nobody had a mental model of it yet, so there was nothing to synchronize. The reviewer returns comments to the developer, who delegates the fixes to the agent and merges after the approval. In this way, at least two people understand the structure of critical functionality.

After N+K is merged, the reference together with the notes about dead ends is no longer needed. It stays in git, for example as a separate branch, but by default it no longer gets into the agent's context. This is the same principle as for temporary checking code (see [ai_8.md](ai_8.md)).

### What this gives

The main result: the developer understands how the functionality is built technically, and their mental model stays up to date. The stable base N is not only the actual state of the system but also a mental model of this system in the developer's head that is up to date, at least in everything fundamental. Only then is the developer really able to find good trade-offs when working on the next increment.

Overall, the strategy resembles numerical methods: first large trial steps that feel out the solution, then, with these approximations in hand, movement in small stable steps. Such methods are meant for exactly the situations where a formalized analytical solution is lacking.

## Verification: what everything rests on

For a given criticality, it is the strength of the verifiers that determines how dark a flow can be if its result goes to production. The extreme examples are mathematics and Lean (see [ai_5.md](ai_5.md)) and formal verification of code, which has a separate section below. Prototyping can be dark thanks to the second factor, low criticality: its result is not integrated anywhere and an error is cheap, so fast checks that filter out an obvious miss are enough. The topic is covered in detail in [ai_8.md](ai_8.md) and [ai_5.md](ai_5.md); here are only the main points, because for a factory they are decisive:

- Verification combines deterministic verifiers with AI evaluations in independent contexts.
- The author of the code must not be able to change the acceptance criteria and the checks, otherwise they can fit the check to their own code. There is an opposite risk too: fitting the code to a check that the author can see. For this reason StrongDM moved from tests in the repository to scenarios that are often stored outside the codebase, like a holdout set in machine learning.
- A new check must catch the previous, wrong version and let the fixed one through. Otherwise it is unknown whether it checks anything at all. An AI evaluation is run several times for this: its answer may differ from run to run.
- The criterion must be named explicitly: without this, a model misses even simple cases (see [ai_3.md](ai_3.md)).
- For critical things, even a strong verifier does not remove the human: the human is also needed for the sake of understanding the system.

## How the factory learns

A human's answers and comments must stay in the factory, not only in one change. Based on them, the agent prepares both a fix and a record for the future: an addition to the specification, a new check, or both. The assumptions journal works the same way: what is confirmed becomes a record in the specification, and what is rejected becomes a fix in the code and a record of the right decision.

The specification here is not a document written in advance but a living artifact that accumulates decisions, conventions, and examples (see [ai_8.md](ai_8.md)). The agent reads it before it starts working, so it is the agent's knowledge of the project.

A human's answer takes effect in the current task right away. A record for the future is only proposed by the agent, and it takes effect after a human agrees, because a wrong rule would harm all similar tasks. In the first flow the records are approved by the developer; in maintenance, by the person whose answer, comment, or decision gave rise to the record. Temporary records about dead ends and the journal of intents do not need such consent: they do not become rules for the next tasks. Prototyping only reads the specification: deviations and decisions from the prototype's journal may get into it later, through the first flow.

- **A convention goes both into the specification and into a check.** A record in the specification helps the agent do it right the first time. But an instruction can fall out of its attention, and then a verifier will notice. What is hard to check automatically, such as the style of texts, stays only in the specification or is left to an AI evaluation. And the other way around: for a simple mechanical requirement, such as a length limit, the check alone is often enough: the agent will see the violation in its result and fix it.
- **Known flaws are removed by the agent and the verifiers on their own.** A verifier returns the change, the agent fixes it, and so on in a loop without human participation until the checks pass. This is the point of developing verifiers: the more they can notice, the longer the agent works on its own. The number of attempts is limited: once they are used up, the agent stops and calls a human. A new flaw, however, may go unnoticed by the verifiers.
- **The human sees which records the agent relied on and can object.** Otherwise an old decision will be silently applied where it no longer fits. Changes that no longer go through human review lack this safeguard, which is one more reason to exempt only the classes where an error is cheap.

**Maturity is a state of the same factory, not a different factory.** An early one also learns, starting with the very first task, but it asks a lot, and people return its changes more often. In a mature one, human attention goes mostly to what is new and critical, while known flaws are caught by the verifiers, so the same flow gets darker with maturity. In complex critical functionality the difference is best seen on the path to N+K′: the agent goes through it by itself over several spikes, without questions, because the answers are already in the criteria and the specification. The criteria, the building from blocks, the review, and the merge stay with people here too. In maintenance, a mature factory also recognizes the non-trivial earlier, often before any code is written.

## Formal verification of code

Formal verification is the extreme degree of verifiability: instead of checking on examples, a property is proven mathematically or checked exhaustively within a model. A test shows that there is no error on the examples checked, while a proof shows that the property holds in all the cases the specification covers. For a factory this is a super-powerful but also super-expensive verifier for special needs, not for every change. With agents it is becoming more accessible and cheaper, so its area of use will gradually expand.

The direction of change is visible in the figures. As of 2009, proving the correctness of the seL4 microkernel (8,700 lines of C) took 20 person-years and 200,000 lines of proof. Already in 2024, the AutoVerus system automatically proved more than 90% of 150 tasks at the level of a single function. On 849 tasks from eight real verified systems, the best of the tested models (the generation of late 2025) proved 94% (797), although the specification is already given there. On average this takes 15 minutes and about 14 dollars per task, and the hardest ones take more than an hour. Without ready auxiliary lemmas (460 tasks) it proves 87%, and on the most complex project only 41%. These figures are not directly comparable: seL4 is a whole system, while the later figures are about proving individual tasks.

### Two approaches

**Separate languages for specification and design checking.** A model of the system is written separately from the code and checked before the implementation or in parallel with it.

- TLA+ - Leslie Lamport's language for describing concurrent and distributed systems; the model is usually checked by enumerating states.
- Quint - a specification language based on the same logic but with a syntax closer to programming languages. That the code conforms to the model is not proven here but checked by model-based testing.
- Veil - a framework on top of Lean for verifying distributed protocols: it combines model checking with automatic and interactive proofs.

**Verification built into the implementation language.** The specification and the proofs live next to the code.

- Verus - a tool for Rust: specifications and proofs are written next to the code in an extended Rust syntax and checked automatically.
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
- **The trusted base.** The compiler, the solver, and the processor model stay fully or partly outside the proof. In Rattle, for example, the part of the compiler that turns source code into the intermediate representation is trusted. And in one 2026 paper, soundness defects were found in three proof checkers and five solvers, including z3.
- **An agent can cheat here too:** weaken the specification, insert an unproven assumption, or prove a trivially true statement. That is why specifications are frozen after an independent review, and the executing agents are forbidden to change them. This does not protect against unproven assumptions (`assume` in Verus, `sorry` in Lean): a separate check must reject them.

### Theoretical limits

- **Turing.** There is no algorithm that determines, for an arbitrary program and its input, whether it will halt.
- **Rice.** A generalization of the previous one: any non-trivial property of what a program computes (as opposed to how it is written or how many steps it takes) is algorithmically undecidable. So no verifier can do all three at once: reject every wrong program, accept every correct one, and always terminate. In practice it either rejects some of the correct programs, or needs hints (invariants, lemmas), or does not terminate, or checks only part of the behavior.
- **Gödel.** In any sufficiently strong consistent formal system with algorithmically given axioms there are true statements that cannot be proven in it, and such a system cannot prove its own consistency. That is, trust in the very foundation of proofs always remains external.

In practice these limits rarely prevent proving a specific useful property of a specific program. But they explain why verification is never a button that hands out a guarantee.

### Limits of the guarantees

A formal proof guarantees exactly one thing: the code or the model conforms to the specification under the named assumptions. It does not guarantee that:

- the specification describes what is really needed;
- the assumptions about the environment (hardware, network, OS, neighboring services) hold;
- the properties that are not in the specification (performance, side-channel leaks, usability) are fine;
- the unverified part of the system will not break the verified one.

This is the same conclusion as in the example with Lean ([ai_5.md](ai_5.md)): human attention does not disappear but shifts from the artifact to the criterion and the verifier.

## Summary

- A software factory is a developed harness, and light and dark are the ends of a spectrum, not types. A task's place on the spectrum is determined by its criticality and verifiability. The darker the flow, the less human attention the implementation gets.
- The factory gives the biggest gain on accidental complexity. Essential complexity mostly stays with the human, and here it is the agent that helps them.
- Three flows: regular development, where the human keeps the mental model and, if needed, deepens it with exploratory spikes; dark prototyping, where fast checks only filter out an obvious miss, and the result is a formed idea with a reference or a well-founded rejection of it, but not code for production; maintenance, where the trivial is solved with strong guarantees. In maintenance, the product maintainer stands between untrusted content and code, and the engineer reviews code and makes technical decisions.
- When a change is complex and critical and people do not yet have a mental model of the system together with it, I recommend not merging it but taking it as a reference and building anew. Locally the code is usually good, but a reviewer without a deep mental model will not catch nonlocal problems: comprehension debt remains, and the chance of missing a serious error now or in the next increment grows. This comes from the author's practice; there is no statistical evidence yet.
- The factory learns: people's answers and comments become checks and records in the specification, which take effect after a human agrees, and the agent and the verifiers remove known flaws without a human.
- Formal verification is a super-powerful but super-expensive verifier for special needs. It is getting cheaper and its area of use will gradually expand, but what it guarantees is conformity to the specification, not to the intent.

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
