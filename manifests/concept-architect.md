---
number: 1
title: "The Concept Architect Manifesto"
shortTitle: "Concept Architect"
slug: "concept-architect"
subtitle: "Leading AI agents through judgment, constraints, and ideas that outlive code."
version: "1.0"
date: "2026-12-14"
updated: "2026-12-14"
author: "Denys Dudko (@WarrDoge)"
ogImage: "/images/og-default.png"
description: "A manifesto on the Concept Architect role in post-AI engineering: concepts and judgment over code, breaking rules on purpose, verification and the Whiteboard Defense, single-lead delegation, and managing attention, time, and mental capacity."
tags:
  - Concept Architect
  - Post-AI Engineering
  - Architecture
  - Manifesto
keywords:
  - Concept Architect Manifesto
  - Concept Architect
  - post-AI software engineering
  - vibe coding
  - concepts vs features
  - Whiteboard Defense
  - cognitive load software architecture
  - human-md
  - ponytail yagni
  - WarrDoge manifests
values:
  - left: "Concepts and judgment"
    right: "features and code"
  - left: "Breaking rules on purpose"
    right: "statistical averages"
  - left: "Sharp tools for clear problems"
    right: "feature sprawl"
  - left: "Stopping to rethink"
    right: "sleepless execution"
valuesClosing: "While there is value in the items on the right, we value the items on the left more."
effort:
  - label: "Concept Design"
    share: 50
    display: "~50%"
  - label: "Verification"
    share: 25
    display: "~25%"
  - label: "Maintenance"
    share: 15
    display: "~15%"
  - label: "Implementation"
    share: 10
    display: "~10%"
---

# The Concept Architect Manifesto

Writing code is no longer the main bottleneck in building software. Frontier AI models now produce working code, decent performance, and passing-grade security by default.

That shift is creating a distinct engineering role: the **Concept Architect**, someone who leads AI agents by designing the Concepts that agents then implement.

Through building software with agents, we have come to value:

- **Concepts and judgment** over **features and code**
- **Breaking rules on purpose** over **statistical averages**
- **Sharp tools for clear problems** over **feature sprawl**
- **Stopping to rethink** over **sleepless execution**

> While there is value in the items on the right, we value the items on the left more.

## Vibe coders vs. Concept Architects

Vibe coders and Concept Architects are two sides of the same coin. Both rely on AI agents instead of writing every line by hand, which is why skeptics often lump them together. The difference is ownership.

Vibe coding is irresponsible: bypassing the coding gate without engineering judgment, shipping whatever the model generates, and walking away from the consequences. Early on, that produced apps that were buggy, insecure, unpleasant to use, and hard to maintain, even when models did well on raw performance or resource usage. A Concept Architect takes the opposite stance and owns the software and systems end to end, from core design and constraints down to failure modes and production behavior.

Frontier models closed much of that gap. Decent structure, acceptable security, and good performance became defaults.

That also settled the question of boring software. Routine CRUD apps and standard internal glue no longer need humans writing them; agents design and build that tier on their own. Concept Architects do not compete with boring software. They exist for the projects worth caring about, the ones that actually stand out.

As [HUMAN.md](https://human-md.ai) points out, models follow rules well because they are trained on the average, while humans are much better at knowing a rule cold and breaking it on the right occasion. Left to itself, an AI builds a generic app with no personality: the statistical average of how most people solve that prompt. Exceptional projects are not "most cases." Building something truly valuable means hitting the 0.1% with a specific perspective and flavor.

Many companies will still call this person a Staff Engineer or Software Architect because those titles already exist. The daily craft, though, has shifted. A traditional Staff Engineer is expected to be an expert hand-coder who can pass any LeetCode interview. A Concept Architect almost never writes code by hand and may even forget the syntax of specific languages. The workflow is pointing an agent at a codebase, pulling out its core Concepts, judging their value, and steering agents from there.

It mirrors how sysadmins and systems engineers became DevOps engineers. On the surface both handle infrastructure, yet DevOps brought its own tooling and principles like cloud and infrastructure as code. DevOps was an evolution of sysadmin work. Concept Architect is the same kind of evolution for senior engineering.

## Where the work goes

Based on my own past projects (a personal estimate, not an industry statistic), the effort of a post-AI software project breaks down roughly like this:

| Phase | Share | What happens |
| :--- | :--- | :--- |
| Concept Design | ~50% | Sketching on a board, brainstorming, borrowing ideas across fields (as T. S. Eliot wrote, "Immature poets imitate; mature poets steal"), building throwaway prototypes, and playing devil's advocate against your own idea with agents or teammates. |
| Verification | ~25% | Testing, evals, security checks, formal proofs, deep review of risky seams, and making sure you can defend the system on a whiteboard. |
| Maintenance | ~15% | Security patching, resource balancing, bug fixing, and evolving live software over time. |
| Implementation | ~10% | Turning concrete feature blueprints into working code. |

Code is no longer the limit. You can point an agent at an existing project, raid it for the core idea, and rewrite it in a language that fits your constraints.

None of these phases run in a straight line. A real project lifecycle never finishes, even after release; Robert L. Glass noted that maintenance typically consumes 40 to 80 percent of traditional software costs, and Titus Winters called software engineering "programming integrated over time." Concept Architecture is constant back-and-forth between the board, cheap prototypes, and live production: re-evaluating assumptions, learning from reality, rejecting past decisions, and deleting old code. Some of the best pull requests have a negative line count, in the spirit of Bill Atkinson's `-2000` lines on the Apple Lisa and Edsger W. Dijkstra's reminder to count lines of code as "lines spent" rather than "lines produced."

## Concepts are for humans, features are for AI

A Concept is the underlying idea that gives a tool its value. A Feature is a specific technical implementation of that Concept.

Take `grep`. Its value is not its C codebase, which was already rewritten in Rust in `rg`. Its value is two Concepts:

1. Pipeline-first shell searching and filtering (`stdin` to match to `stdout`).
2. Out-of-the-box availability on every Linux machine via POSIX.

Concepts belong to humans, because humans live in the real world and bring perspective and judgment; their experience comes from the real-life good, bad, and ugly at the job. Features belong to AI: they are blueprints an agent can implement in any given tech stack.

Simple vibe coding hits a glass wall here. Recognizing Concepts in code or existing projects requires technical experience. You cannot understand why `grep` matters on a Linux box if you have never used Linux. The broader your experience, the better you get at evaluating Concepts. A good Concept Architect is broadly T-shaped: familiar with most of the stack at least at surface level, with deep specialization in one or two specific fields.

## Scale, delegation, and three scarce resources

On a large project, the Concept Architect has to track a huge amount of detail: how components communicate (interfaces), how they run, what hardware they use, what the system costs, which algorithms fit the work, and the trade-offs of the chosen tech stack.

Cognitive load grows with project size. There are more Concepts to hold in mind, more rules for how they coexist in one project, and how they connect can become a Concept on its own.

Agent autonomy has to shrink as the project grows:

- On small projects, agents can make most decisions autonomously.
- On large projects, almost every mid-to-large decision should go through the Architect. Handing a large project away to agents turns it into slop very quickly.

The practical skill is risk management: the riskier a piece of functionality, the more human attention it needs. Low-risk parts can be left to agents, high-risk seams demand deep review, and the highest-risk core (critical security boundaries, subtle concurrency, or gnarly low-level paths) is where writing the code by hand still makes sense.

Large systems also outgrow one person's head. Every project still needs a single lead, because history has never been kind to multiple kings in one place. Scaling cleanly comes down to delegation. A senior Concept Architect reads people and working styles, understands what each person excels at and prefers, and answers one concrete question before handing off a slice: "If I give this piece of software to this person, what will they do with it?"

A real post-AI project should actively optimize for three finite human resources:

### Attention
Human attention has become one of the most valuable resources in the 21st century. You cannot keep focus on ten things at once, and running too many parallel agent threads spreads your judgment thin until you start rubber-stamping bad decisions. Encode recurring checks as automated guardrails (types, tests, linters, formal verification) so agents catch routine errors without burning human focus.

### Time
Deadlines are always real, so you have to juggle time deliberately: move fast where delegated choices are good enough, and slow down where the decision actually matters. Even though agents allow blazing-fast development, taking your time when you can still pays off.

### Mental capacity
You cannot work ten hours straight without losing quality. Make hard problems accessible with as little mental overhead as possible: choosing is far easier when real metrics, trade-offs, and test data are already on hand.

Keeping Concepts alive across sessions also takes living Architecture Decision Records (ADRs). Whether you use `CLAUDE.md`, `AGENTS.md`, built-in agent memory, or RAG, pick what fits your setup. What matters is the loop: agents update these records during day-to-day work, architects periodically review and prune them, and the result stays a synthesis of both human and agent rather than one-sided dogma. And remember to break the rules when reality calls for it, even when those rules are your own.

## Growing into the role and the Whiteboard Defense

If agents handle boilerplate and routine code, how do juniors build real judgment?

Start by finding one specific domain ("your thing": low-level programming, web, databases, infrastructure) and going deep on everything inside it. Learn what works and what breaks. Even without writing every line by hand, you see which prompts make agents stumble and which ones hold up. Stay curious, read, ask, argue, and use AI as a learning tool. Agents put demos and prototypes at arm's length, so sometimes the fastest lesson is building something yourself instead of accepting "never do this" at face value. Every now and then you find that an old rule stopped working specifically because you broke it and saw what happened.

Mitchell Hashimoto's **Whiteboard Defense** sets the bar for shipping. For throwaway prototypes and quick demos, move as fast as you like. For production, customer-facing software, you do not need to remember every AI-written line, but you must be able to walk up to a whiteboard and clearly explain how the system works, what its risks are, and which trade-offs you accepted.

Real room for juniors and mid-level engineers remains on both ends of the scale. Large systems need multiple owners taking bounded pieces under a lead, so one architect does not become a bottleneck or rubber-stamp garbage. Small, agent-driven projects still need a human owner to take responsibility and turn vague non-technical requirements into a clear definition of what problem the software actually solves.

## Twelve principles

1. **Aim for the 0.1%, not the average.**
   Agents already own boring software and default to the median solution for a prompt. Supply the point of view and specific flavor that make a tool worth using.

2. **Know the rules cold, then break them on purpose.**
   Machines follow conventions faithfully. Humans decide when breaking a rule makes the product better, and why ([HUMAN.md](https://human-md.ai)).

3. **Steal Concepts, rewrite features.**
   Borrow ideas across fields. Extract the Concept that makes another tool work and reimplement it cleanly for your own stack.

4. **Iterate at the board, and delete what fails.**
   Spend roughly half your effort designing, testing ideas with throwaway prototypes, and playing devil's advocate with agents and teammates. Reject bad past choices and celebrate negative-line-count PRs.

5. **Build T-shaped technical judgment.**
   Pick one or two domains to master deeply while staying literate across the rest of the stack. You cannot evaluate Concepts in fields you have never touched.

6. **Do not build what already exists.**
   Follow the [Ponytail](https://github.com/DietrichGebert/ponytail) mindset: KISS, YAGNI, and the simplest working surface. If a library, standard tool, or simpler design already solves the problem, use it.

7. **Keep tools sharp, Unix-style.**
   Aim for a sharp tool that solves one or two problems well instead of a bloated app that is bad at ten thousand things.

8. **Stop and rethink.**
   Agents never sleep, eat, or question a bad direction on their own. Stopping to reflect on what you are doing and what you built is a human responsibility.

9. **Steer agents away from stack misfits.**
   Agents rarely push back hard against the wrong tool. Catch structural roadblocks early instead of watching an agent try to squeeze C-level performance out of Python or JavaScript when Rust or Go fits cleanly.

10. **Keep one lead, shrink agent autonomy with scale, and delegate well.**
    Small projects can delegate widely to agents. Large systems need one lead holding interfaces, execution, hardware, cost, algorithms, and how Concepts connect, delegating bounded slices to people whose strengths fit the work.

11. **Optimize verification around attention, time, and mental capacity.**
    Verification now outweighs implementation. Turn recurring checks into automated guardrails, bring real metrics and test data to every hard decision, juggle speed against slowing down, and match human scrutiny to risk (up to writing critical code by hand when needed).

12. **Pass the Whiteboard Defense and keep ownership human.**
    Agents write and refactor fast, but humans live with production bugs, security patches, resource limits, and users. Never ship customer-facing software whose design, risks, and trade-offs you cannot defend on a whiteboard.

## Two failure modes in Concept design

Broad technical knowledge also helps you understand constraints and dodge the two traps that sink AI-built projects.

### 1. Feature bloat (the manticore)
Trying to do too many things in one project turns it into a manticore without a clear goal or reasoning. It ends up bad at ten thousand things instead of being a sharp tool for one or two problems.

### 2. Tech stack misfit (the sleepless grind)
Agents are stubborn and never need food or sleep. They rarely push back, or only do so passively, and will keep grinding through a solution that would be much easier in another stack, or run straight into a roadblock. Spotting that wall early and switching stacks (Rust or Go instead of trying to force C-level speed out of Python or JavaScript) is the Architect's job.

## References

- [Manifesto for Agile Software Development](https://agilemanifesto.org/) (2001): the four-value, twelve-principle structure.
- [HUMAN.md](https://human-md.ai) by Briana (Mazzio) May: "Models are trained on the average... Our job is to know the rule cold, and then break it on purpose, in public, with a reason."
- T. S. Eliot, *The Sacred Wood* (1920): "Immature poets imitate; mature poets steal" (the line later popularized as "Good artists copy, great artists steal" and often misattributed to Picasso).
- [Ponytail](https://github.com/DietrichGebert/ponytail) by DietrichGebert: KISS, YAGNI, and "the best code is the code never written."
- Mitchell Hashimoto: the **Whiteboard Defense**, being able to explain the design, risks, and trade-offs of any customer-facing system you ship even when agents wrote the code.
- Robert L. Glass, *Facts and Fallacies of Software Engineering* (2003, Fact #41) and Titus Winters et al., *Software Engineering at Google* (2020): maintenance consuming 40–80% of traditional software costs, and software engineering as "programming integrated over time."
- Bill Atkinson (`-2000` lines of code on Apple Lisa, 1982) and Edsger W. Dijkstra (EWD 1036, 1988): counting lines of code as "lines spent," not "lines produced."
- The Unix philosophy and POSIX: sharp, composable tools like `grep`.

---

*Concept Architect Manifesto, v1.0 (December 2026) by [Denys Dudko (@WarrDoge)](https://github.com/WarrDoge). Source at [github.com/WarrDoge/Manifests](https://github.com/WarrDoge/Manifests).*
