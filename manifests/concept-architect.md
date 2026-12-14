---
number: 1
title: "The Concept Architect Manifesto"
shortTitle: "Concept Architect"
slug: "concept-architect"
subtitle: "Leading AI agents through taste, constraints, and ideas that outlive code."
version: "1.0"
date: "2026-12-14"
updated: "2026-12-14"
author: "Denys Dudko (@WarrDoge)"
ogImage: "/images/og-default.png"
description: "A manifesto on the Concept Architect role in post-AI engineering: concepts over code, breaking rules on purpose, T-shaped technical judgment, scaling autonomy with complexity, and managing attention, time, and mental capacity."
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
  - cognitive load software architecture
  - human-md
  - ponytail yagni
  - WarrDoge manifests
values:
  - left: "Concepts and taste"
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
    share: 60
    display: "~60%"
  - label: "Maintenance"
    share: 30
    display: "~30%"
  - label: "Implementation"
    share: 10
    display: "10–15%"
---

# The Concept Architect Manifesto

Writing code is no longer the main bottleneck in building software. Frontier AI models now produce working code, decent performance, and ordinary security by default.

What used to be called "vibe coding" is turning into a distinct IT role: the **Concept Architect**, someone who leads AI agents by designing the Concepts that agents then implement.

Through building software with agents, we have come to value:

- **Concepts and taste** over **features and code**
- **Breaking rules on purpose** over **statistical averages**
- **Sharp tools for clear problems** over **feature sprawl**
- **Stopping to rethink** over **sleepless execution**

> While there is value in the items on the right, we value the items on the left more.

## From vibe coder to Concept Architect

"Vibe coder" originally described people with low technical skill using AI to bypass the coding gate. Without engineering, architectural, and system-design judgment, their apps came out buggy, insecure, unpleasant to use, and hard to maintain, even when models did well on raw performance or resource usage.

Frontier models closed much of that gap. Decent structure, reasonable security, and good performance became defaults.

That exposed the real limit. As [HUMAN.md](https://human-md.ai) points out, models follow rules well because they are trained on the average, while humans are much better at knowing a rule cold and breaking it on the right occasion. Left to itself, an AI builds a generic app with no personality: the statistical average of how most people solve that prompt. Exceptional projects are not "most cases." Building something truly valuable means hitting the 0.1% with a specific perspective and flavor.

## Where the work goes

With code cheap to write, the effort of a software project splits roughly like this:

| Phase | Share | What happens |
| :--- | :--- | :--- |
| Concept Design | ~60% | Sketching on a board, brainstorming, borrowing ideas across fields (as T. S. Eliot wrote, "Immature poets imitate; mature poets steal"), and playing devil's advocate against your own idea with agents or teammates. |
| Maintenance | ~30% | Security patching, resource balancing, bug fixing, and keeping production systems healthy. |
| Implementation | 10–15% | Turning concrete feature blueprints into working code. |

Code is no longer the limit. You can point an agent at an existing project, raid it for the core idea, and rewrite it in a language that fits your constraints.

## Concepts are for humans, features are for AI

A Concept is the underlying idea that gives a tool its value. A Feature is a specific technical implementation of that Concept.

Take `grep`. Its value is not its C codebase, which was already rewritten in Rust in `rg`. Its value is two Concepts:

1. Pipeline-first shell searching and filtering (`stdin` to match to `stdout`).
2. Out-of-the-box availability on every Linux machine via POSIX.

Concepts belong to humans, because humans live in the real world and bring perspective and taste; their experience comes from the real-life good, bad, and ugly at the job. Features belong to AI: they are blueprints an agent can implement in any given tech stack.

Simple vibe coding hits a glass wall here. Recognizing Concepts in code or existing projects requires technical experience. You cannot understand why `grep` matters on a Linux box if you have never used Linux. The broader your experience, the better you get at evaluating Concepts. A good Concept Architect is broadly T-shaped: familiar with most of the stack at least at surface level, with deep expertise in a few specific fields.

## Scale, cognitive load, and three scarce resources

On a large project, the Concept Architect has to track a huge amount of detail: how components communicate (interfaces), how they run, what hardware they use, what the system costs, which algorithms fit the work, and the trade-offs of the chosen tech stack.

Cognitive load grows with project size. There are more Concepts to hold in mind, more rules for how they coexist in one project, and how they connect can become a Concept on its own.

Agent autonomy has to shrink as the project grows:

- On small projects, agents can make most decisions autonomously.
- On large projects, almost every mid-to-large decision should go through the Architect. Handing a large project away to agents turns it into slop very quickly.

The practical skill is risk triage: spotting which parts are risky and need deep review, and which low-risk parts you can safely leave to agents.

A mature Concept Architect manages three finite human resources:

### Attention
Human attention has become one of the most valuable resources in the 21st century. You cannot keep focus on ten things at once, and running too many parallel agent threads spreads your judgment thin until you start rubber-stamping bad decisions.

### Time
Deadlines are always real, so you have to know when a delegated agent choice is good enough. Even though agents allow blazing-fast development, it is also important to take your time and slow down when you can.

### Mental capacity
You cannot work ten hours straight without losing quality. Save your sharpest hours for high-risk interfaces, stack choices, and architectural reviews.

## Twelve principles

1. **Aim for the 0.1%, not the average.**
   Agents default to the median solution for a prompt. Supply the point of view and specific flavor that make a tool worth using.

2. **Know the rules cold, then break them on purpose.**
   Machines follow conventions faithfully. Humans decide when breaking a rule makes the product better, and why ([HUMAN.md](https://human-md.ai)).

3. **Steal Concepts, rewrite features.**
   Good artisans borrow ideas across fields. Extract the Concept that makes another tool work and reimplement it cleanly for your own stack.

4. **Spend ~60% of the work at the board.**
   Sketch ideas before prompting. Use agents and teammates as devil's advocates to poke holes in your Concept before writing code.

5. **Build T-shaped technical judgment.**
   You cannot evaluate Concepts in domains you have never touched. Know the broader field at surface level and go deep in a few areas.

6. **Do not build what already exists.**
   Follow the [Ponytail](https://github.com/DietrichGebert/ponytail) mindset: KISS, YAGNI, and the simplest working surface. If a library, standard tool, or simpler design already solves the problem, use it.

7. **Keep tools sharp, Unix-style.**
   Aim for a sharp tool that solves one or two problems well instead of a bloated app that is bad at ten thousand things.

8. **Stop and rethink.**
   Agents never sleep, eat, or question a bad direction on their own. As Chief Aramaki puts it in *The Ghost in the Shell* (2026, Ep. 4), "Humans need to take time and reflect on their lives every once in a while, and being able to do that... is something only humans can do."

9. **Steer agents away from stack misfits.**
   Agents rarely push back hard against the wrong tool. Catch structural roadblocks early instead of watching an agent try to squeeze C-level performance out of Python or JavaScript when Rust or Go fits cleanly.

10. **Shrink agent autonomy as scale grows.**
    Small projects can delegate widely. On large systems, route mid-to-large choices (interfaces, execution, hardware, cost, algorithms, and how Concepts connect) through the Architect, or the codebase turns into slop fast.

11. **Triage risk around attention, time, and mental capacity.**
    Review risky seams deeply and let agents handle low-risk work. Respect your own limits: you cannot track ten threads at once, ignore deadlines, or grind ten hours straight at full quality.

12. **Keep ownership human.**
    Agents write and refactor fast, but humans live with production bugs, security patches, resource limits, and users.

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
- *The Ghost in the Shell* (2026, Episode 4, "Robot Rondo"): Daisuke Aramaki on taking time to reflect as "something only humans can do."
- The Unix philosophy and POSIX: sharp, composable tools like `grep`.

---

*Concept Architect Manifesto, v1.0 (December 2026) by [Denys Dudko (@WarrDoge)](https://github.com/WarrDoge). Source at [github.com/WarrDoge/Manifests](https://github.com/WarrDoge/Manifests).*
