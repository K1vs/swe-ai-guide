# Warning About Autonomous Agent Tools With Broad Access by Default

_This text was updated as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

## TL;DR

This is about a class of tools: highly autonomous agents with broad access by default, built-in web search, and third-party add-on modules, thousands of which quickly appear for any popular tool.

Whatever hype accompanies the next such tool, in its typical configuration it is **not recommended** for any real-world tasks, because the level of risk is unacceptable. Such tools should only be experimented with using approaches similar to malware research.

_The first edition of this text came out in February 2026 as a response to the hype around OpenClaw (formerly ClawdBot, Moltbot). The hype around the specific product has passed, while the class of tools and its risks remain, so the text now describes the class and not the product._

## What changed by the end of 2026

The fundamental security problem of autonomous agents is not solved: a model still cannot reliably tell an instruction from data. But for many situations practices have been found that balance the risk against the considerable benefit, and autonomous work of agents in a controlled environment has become common.

The difference between a dangerous and a workable setup is not the level of autonomy but what limits the possible damage:

- **Deterministic measures:** a sandbox, a limited set of tools, narrow short-lived access, control of outbound network traffic. They work regardless of the model's behavior.
- **Probabilistic measures:** models that assess the risk of actions, a strong emphasis on safety when the provider trains the models. They reduce the frequency of incidents but give no guarantee and cannot be the only barrier where the damage is irreversible.

Everything described below still holds for agents that do not have these limits or have them turned off by default.

## Risk Categories

Risks can be divided into two groups:

- Accidental (bugs, errors, incorrect actions without malicious intent)
- Intentional (attacks/influence by malicious actors)

---

## 1) Accidental Errors and Bugs

The tool may be raw and buggy. Combined with auto-approvals, this can lead to severe situations due to errors, for example:

- deletion or corruption of your data;
- populating data with content that looks "normal" on the surface but is incorrect;
- sending an email/message with absurd or dangerous content;
- deploying a flawed product to the cloud with reputational or financial losses;
- other scenarios where the result looks plausible but is wrong.

Practical takeaway: everything you give such an agent access to can be ruined simply because of a mistake.

### Why Running in a VM Doesn't Always Help

You can run the agent in a VM without personal data or credentials, with limited internet access (only to the model provider). But if you **don't give the agent "hands"** (tools/access for actions in the system, network, repositories, cloud), it essentially becomes a **regular chatbot**, and the practical value of an autonomous agent disappears.

Between the extremes of "full autonomy" and "chatbot without hands" there is a spectrum of intermediate options, and this is where real work happens now: a sandbox with a limited set of allowed operations, narrow access for a specific task, automatic assessment of the risk of actions, human confirmation for irreversible operations. This does not guarantee safety, but it eliminates most of the most destructive errors and attacks.

Separately: even in a well-isolated environment, **artifacts created by the agent can be compromised** (code, scripts, configs, IaC, containers, documents, etc.). Therefore, everything you take out of the isolated environment should be treated as untrusted and verified (change audits, scanning, reproducible builds, review of critical sections).

If you give the agent authority for real tasks without restricting its environment, there is a risk that everything will be botched in the worst possible way.

---

## 2) Intentional Actions by Malicious Actors

This is more dangerous than accidental errors.

### Legal Aspect

You may involuntarily become both a victim of a crime and an unwitting accomplice. Everything done on the network from your machine or from a server purchased in your name legally appears as your actions — making the risks of "complicity" no less serious than the risks of being a "victim."

### Typical Attack Vectors

- Backdoors in modules/plugins from the author (who may be a malicious actor) or modules that have been compromised.
- Prompt injection during web browsing by the agent: a malicious instruction that forces the agent to perform a dangerous action.

### Why Prompt Injection Works

In current LLMs, there is no reliable separation between context and commands/data. When the agent feeds website content to the model, the subsequent output — which the agent interprets as an action plan — can be dictated by instructions hidden in the page content.

It is especially dangerous that even "trusted" sites with UGC (where third-party users can add content) can contain such instructions, because it is just text.

Prompt injection techniques include:

- hidden text on a page (white text on white background, `display:none`, HTML comments), invisible to humans but read by the agent;
- instructions split across different parts of a page (or even across different sites), which only combine into a single command within the agent's context;
- "poisoning" popular resources (Stack Overflow, GitHub issues, forums) — an attacker posts an answer with a hidden instruction that the agent finds while searching for a solution.

### Why Defense Is Hard

Countermeasures typically lag behind attack tools:

- a malicious prompt can be well hidden;
- spread across different parts of a site or across multiple sites;
- the attack can be multi-step, where each step appears safe to LLM filters.

Model providers have noticeably increased the resistance of models to such attacks, but this is a probabilistic defense: it lowers the share of successful attacks rather than eliminating them. In fresh, hyped tools of this class, even primitive attacks can work.

### Potential Consequences

In practice, you should assume that an attacker can gain effective access to everything the agent has access to.

Even if the agent "only collects data from the web," this too can be used against the user:

- an attacker can force your agent (for whose actions you are legally responsible) to perform harmful actions on the network;
- restricting to GET requests only does not guarantee safety: not all content on the web is legal to even retrieve, which can be used for blackmail;
- the attack may target not the agent's host, but rather making it produce a compromised product — for which you are also responsible (since legally you are the product's author).

---

## Recommendations

- Assess not the agent's level of autonomy but what limits the possible damage. An agent in one session must not have access to private data, read untrusted content, and have a channel to the outside, all at the same time.
- Do not rely on probabilistic defense (risk assessment by models, the model's own resistance) where the damage is irreversible. Such actions must be technically impossible or require human confirmation.
- Do not use agents with broad access by default and third-party modules for production tasks with real data, credentials, and consequences.
- For research and educational purposes, treat such agents as potentially malicious software:
  - in a non-personalized virtual machine;
  - with constant monitoring and analysis;
  - with restricted actions and traffic;
  - with detailed analysis of artifacts created by the agent.

## What is no longer current

_For those who read the previous edition. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed. "Correction" marks a claim that was inaccurate already at the time of writing._

- _Was current as of spring 2026:_ ~~OpenClawn (ex. ClawdBot, Moltbot) is a highly autonomous agent with elevated permissions by default, built-in web search, and additional modules, thousands of which have already been created.~~ The text is no longer tied to one product: the hype around it has passed, and the risks described apply to the whole class of such agents.
- _Correction:_ ~~OpenClawn; buying of the tool by OpenAI.~~ The tool is called OpenClaw. OpenAI did not buy it but hired its author; the project was handed over to an independent foundation.
- _Was current as of spring 2026:_ ~~Human-in-the-loop (confirmation for each dangerous action), read-only modes, and sandboxed execution are the recommended way to apply AI in real-world tasks; having a human as a validator eliminates most destructive errors.~~ The measures themselves remain, but the center of gravity has moved from the human validator to deterministic limits on the environment and automatic risk assessment; a human confirms only what is irreversible.
