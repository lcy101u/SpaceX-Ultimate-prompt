# SpaceX-Ultimate-prompt

> **Unofficial.** This is a personal project. It is not affiliated with or endorsed by SpaceX, SpaceXSI, xAI, Cursor, or [@poteto](https://x.com/poteto), and it contains no leaked or internal prompts.

English | [繁體中文](README.zh-TW.md)

Twelve prompts for working with AI agents, based on what Lauren Tan ([@poteto](https://x.com/poteto)), who works on Grok Bot, has shared in public. There is nothing to install. Copy one, replace the `[brackets]`, and paste it into any agent.

Each prompt says when to use it, when to skip it, and where the idea comes from.

## Pick a prompt

| Your situation | Prompt |
|---|---|
| I can't describe what I want | [1. Find the right words](#1-find-the-right-words) |
| My request is messy and I don't want it misread | [2. Say it back to me](#2-say-it-back-to-me) |
| Something is broken or unfamiliar | [3. Evidence first](#3-evidence-first) |
| I know what I want done (**start here**) | [4. Goal and proof](#4-goal-and-proof) |
| The answers I get are too timid | [5. Aim unreasonably high](#5-aim-unreasonably-high) |
| I want to walk away while it works | [6. Run without me](#6-run-without-me) |
| My rules file keeps growing | [7. Make the rules earn their place](#7-make-the-rules-earn-their-place) |
| I lost track of what the agent did | [8. Catch me up](#8-catch-me-up) |
| The logic is tangled and retries scare me | [9. Draw it, then break it](#9-draw-it-then-break-it) |
| It worked, and I'll need it again | [10. Save the workflow](#10-save-the-workflow) |
| "40% faster" sounds too good | [11. Doubt the number](#11-doubt-the-number) |
| Agents keep copying old mistakes | [12. Stop repeat mistakes](#12-stop-repeat-mistakes) |

## The prompts

### 1. Find the right words

**Use when** you're new to a field, or the answers feel generic because your question is.<br>
**Skip when** the request is already clear and small.

```text
I don't know this field's vocabulary. Here is my idea in my own words: [idea].

Don't start building yet.

1. Give me the 5 to 8 terms that would most change what gets built. For each, one plain sentence on what it means and which part of my idea it names.
2. Tell me what an expert would do here that I haven't asked for, what raw material they would start from, and what evidence, other than your opinion or mine, would show the result is good.
3. Rewrite my request using those terms. Make it deeper, not bigger.
```

Source: adapted from the pstack skills [`reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) and [`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md).

#### Words to start with

The list is from [this post](https://x.com/poteto/status/2128224903812006072). The explanations and example requests are ours.

| Term | What it means | What you can ask for |
|---|---|---|
| coyote time | A short grace period in which a game character can still jump after leaving a ledge | "Add 100 ms of coyote time to the jump." |
| hitstop | Freezing the action for a few frames when a hit lands, so it feels heavy | "Add hitstop to heavy attacks only." |
| impact frame | A frame or two of exaggerated, high-contrast art at the moment of a hit | "Add an impact frame to the final blow." |
| perceived latency | How long a wait feels, as opposed to how long it is | "Cut the perceived latency of search, even if the query takes just as long." |
| optimistic UI | Showing the result before the server confirms it, and undoing it on failure | "Use optimistic UI for likes, and roll back on error." |
| graceful degradation | When one part fails, the rest keeps working with less | "If recommendations are down, degrade gracefully to a static list." |
| progressive disclosure | Showing the basics first and the details on demand | "Use progressive disclosure for the advanced settings." |
| information scent | Cues, such as link text, that tell people whether a path leads to what they want | "Review the navigation labels for information scent." |
| liveness | A guarantee that something good eventually happens | "Check liveness: every accepted job eventually finishes or fails." |
| deadlock freedom | No group of tasks can ever get stuck, each waiting on another in the group | "Show deadlock freedom for these locks, or give me the path to a deadlock." |
| linearizability | Each operation on shared data appears to take effect at one instant between its start and end, so once a write finishes, later reads see it or a newer value | "Does this cache keep reads linearizable? Find a counterexample." |
| vacuously true | True only because there was nothing to check | "Make sure this test isn't vacuously true: show it failing once." |

### 2. Say it back to me

**Use when** the background is long or messy, or you're handing over a routine you've never written down.<br>
**Skip when** there is only one sensible way to do it. If you're past five questions, tell it to start.

```text
Don't start yet, and don't propose a solution. Here is everything I have about [topic]: [paste notes, chat logs, or a voice transcript].

First, restate in your own words what you think my goal is and what problem I'm trying to solve.

Then ask me about what's still missing: how I make decisions, where the information comes from, how I'd check the result, and when you should stop and ask me. Ask one question at a time. Start work only after I confirm.
```

Source: adapted from [this post](https://x.com/poteto/status/2104744961904394699), the pstack skill [`in-your-own-words`](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md), and [Automate Anything with Grok Bot](https://x.com/poteto/status/2123159537016533493).

### 3. Evidence first

**Use when** you're debugging, checking facts, or taking over code you don't know.<br>
**Skip when** the agent can't reach the real files, logs, or system. Without them it can only guess.

```text
Read only. Don't change any files.

Be empirical. Find out how [thing] works today and why [symptom] happens. Reproduce it if you can.

Tell me the most likely cause, and back each claim with something I can check: a file and line, command output, or a log entry. If you couldn't check something, label it a guess.
```

Source: "be empirical" is from [this post](https://x.com/poteto/status/2127183911050690606).

### 4. Goal and proof

**Use when** you're building a feature, fixing a bug, or processing data. This is the everyday one.<br>
**Skip when** success is a matter of taste and no check could pass or fail.

```text
Goal: [the outcome in one sentence, not the steps].
Done when: [checks that clearly pass or fail].
Don't break: [what has to stay the same].

Fix the root cause, not the symptom. When you finish, show me it working: the actual output, a screenshot, or a before and after. "It compiles" doesn't count as done.
```

Source: adapted from the pstack principles [`prove-it-works`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-prove-it-works/SKILL.md) and [`fix-root-causes`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-fix-root-causes/SKILL.md).

### 5. Aim unreasonably high

**Use when** the code is slow or bloated and you keep getting small patches.<br>
**Skip when** you have no tests or can't roll back. Never point it at production data.

```text
Goal: [pick one]
- Make [critical path] 100x faster.
- Delete half of [module] without breaking anything.
- Turn every bug we've ever fixed in [module] into a property test.
- Find the implicit invariants in [module]. Prove each one or find a counterexample.

Before you change anything, record a baseline and set up the check that will catch a regression.

I don't want a minimal patch or a long plan. If there are several ways to do it, build small working versions, measure them, and keep the best. Leave me only the choices an experiment can't settle.

If you can't reach the goal, show me how far you got and what limits it.
```

Source: the four goals are from [this post](https://x.com/poteto/status/2126754224843473374). Settling choices by experiment is from [`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md).

### 6. Run without me

**Use when** the job is long and repetitive, such as a migration, a batch edit, or tuning.<br>
**Skip when** the agent can't check its own results. It will only pile up mistakes faster.

```text
I'm stepping away. Keep going until [a finish line you can check yourself], or stop at [time or cost limit].

Make reversible decisions yourself. Leave anything irreversible for me, including [pushes, deploys, deletions, messages to people].

Make one change at a time. Check it, then add one line to [log file]: what you did, why, the evidence, and the result. Revert changes that don't help. If an approach fails twice, try a different one.

At the end, give me one page in plain words: what's done, what isn't, and what needs my decision, with your recommendation and the risk.
```

Source: adapted from the pstack skills [`show-me-your-work`](https://github.com/cursor/plugins/blob/main/pstack/skills/show-me-your-work/SKILL.md) and [`never-block-on-the-human`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-never-block-on-the-human/SKILL.md).

### 7. Make the rules earn their place

**Use when** your `AGENTS.md`, rules, or standing prompts keep growing and results aren't improving.<br>
**Skip when** the task is a one-off.

```text
Audit the text we give agents here: [AGENTS.md, rules, skills, long prompts]. Work on a branch. Put every instruction in one of three groups:

1. The code or types already say it. Delete it.
2. A lint, type, test, or script could enforce it. Build that check, show it failing on a real violation, then delete the text.
3. It needs judgment. Keep it, in one sentence.

Then test what's left. Pick a real task, a pass/fail rubric, and a rule for what gets cut, all before you run anything. Do the task three times with the text and three times without it, in fresh sessions. Cut what the rule says to cut, and show me the results.
```

Source: a shorter version of the audit prompt in [this post](https://x.com/poteto/status/2128595523787431957). Use the original if you want blinded grading.

### 8. Catch me up

**Use when** you're back from another task, or the agent's last reply was a wall of jargon.<br>
**Skip when** you watched the whole thing happen.

```text
Don't change anything. Catch me up on what happened since my last message, in plain words.

Tell me what changed, why you did it this way, and what we gave up by not doing it another way.

Then list only the decisions waiting on me. For each one, give me the background I need, the evidence, the risk, and what you'd pick. If nothing is waiting on me, say so.
```

Source: adapted from the pstack skills [`ketchup`](https://github.com/cursor/plugins/blob/main/pstack/skills/ketchup/SKILL.md) and [`bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md).

### 9. Draw it, then break it

**Use when** you're working on payments, refunds, orders, approvals, or anything else where a retry could do damage.<br>
**Skip when** it's a static page or a throwaway script.

```text
Don't change any code. Read how [feature] works today and draw every state and transition as a Mermaid state diagram. Include failures, timeouts, and cancellations.

List the rules that must always hold, such as [a customer is never charged twice].

Then try to break each rule using concurrency, retries, timeouts, and duplicate or out-of-order messages. For every break you find, give me the shortest path to it, step by step, with the lines of code involved.

We'll agree on a fix after I've seen the paths.
```

Source: a lightweight take on the pstack skill [`statechart`](https://github.com/cursor/plugins/blob/main/pstack/skills/statechart/SKILL.md), which checks a formal model. This prompt relies on the agent's reasoning, so finding no breaks doesn't prove there are none.

### 10. Save the workflow

**Use when** you've just got a task working and will repeat it.<br>
**Skip when** you probably won't do it again.

```text
That worked. Save it as a reusable [skill, template, or script] that a fresh session can follow.

Put every step that has one right answer into code. Write instructions only for the steps that need judgment.

Include the goal, the inputs and where they come from, how I make the judgment calls, when to stop and ask me, and how to check the result. Leave out details that only applied today.

Then prove it works: run it from scratch on [a different input] and show me the result.
```

Source: based on [Automate Anything with Grok Bot](https://x.com/poteto/status/2123159537016533493) and [this reply](https://x.com/poteto/status/2129446769574736124) about turning workflows into deterministic code.

### 11. Doubt the number

**Use when** an agent reports a speedup or any other measured improvement.<br>
**Skip when** there's no measurement involved.

```text
Don't call it an improvement yet. Show me how you measured [claim].

1. What exactly did you measure, on what data, and how does that differ from production?
2. Did the work really happen? Rule out warm caches, skipped branches, early errors, and the wrong metric.
3. Run before and after under the same conditions, alternating between them, at least 5 times each. Give me the median and the range.
4. What is the bottleneck, and does it explain a gain this size?

If the gap is smaller than the variation between runs, say there's no measurable difference.
```

Source: adapted from the pstack skill [`benchmark-checklist`](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md).

### 12. Stop repeat mistakes

**Use when** an older codebase is full of workarounds that new agents keep copying.<br>
**Skip when** the project is an early draft that will change next week anyway.

```text
Don't add features. Read this repo's recent commits, reverts, bug fixes, review comments, and comments that explain workarounds. Find the mistakes that happened at least twice.

For each one, show me the evidence and propose the strongest fix that works, in this order: restructure so it can't happen, a type, a lint whose message names the right way, a test, and docs last.

Separately, list the dead code, the workarounds, and the comments that only repeat the code. Say which can go.

Wait for my OK. Then fix one at a time, one commit each, and show me each new check failing on a real past mistake.
```

Source: adapted from the pstack skill [`correct`](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md).

## Eight ideas behind them

1. **Ask for more than feels reasonable.** "[your prompts should feel a little delusional](https://x.com/poteto/status/2126754224843473374)". A big goal needs a check just as strong.
2. **Have the agent restate the goal before it starts.** "[restate in your own words what you think my goals are](https://x.com/poteto/status/2104744961904394699)". A misunderstanding is cheapest to fix before any work is done.
3. **Don't ask for the smallest change by default.** "[what seems like a harmless bandaid may lead to that pattern being copied by the next agent](https://x.com/poteto/status/2121646643124809848)". People wrote quick patches by hand because they rarely had time to do it properly. "[agents change this calculus](https://x.com/poteto/status/2121646643124809848)", so sometimes the root cause is worth fixing even if the change is more invasive.
4. **Ask for evidence.** Adding "[be empirical](https://x.com/poteto/status/2127183911050690606)" asks the agent to go and look instead of guessing.
5. **Learn the words.** "[you can only ask for what you can imagine](https://x.com/poteto/status/2128224903812006072)". There are [twelve to start with](#words-to-start-with) under prompt 1. Clear writing matters for the same reason: "[the terminal skill was english composition](https://x.com/poteto/status/2097580035930751417)", and "[the only thing left between you and what you want is whether you can form a clear thought and put it into words](https://x.com/poteto/status/2097580035930751417)".
6. **Treat instructions as a cost.** Unstructured text in a codebase "[can hurt model performance](https://x.com/poteto/status/2128593148456898836)", so test whether yours helps.
7. **Start with nothing.** "[just prompt and observe the failure modes](https://x.com/poteto/status/2065261102888575028)". When one repeats, write it down as a skill or, better, make it impossible with a lint rule or code structure.
8. **Expect the scaffolding to shrink.** Lauren calls pstack "[a disappearing plugin](https://x.com/poteto/status/2129623012693725272)", and recommends investing in "[your codebase, static analysis, verification](https://x.com/poteto/status/2129624509712138361)".

The same goes for this page. Once you know what a prompt is for, a sentence of your own will often do.

## Related work from others

- **Addy Osmani** [shared the "delusional" post](https://x.com/addyosmani/status/2126789804600029549), then wrote [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420). One exercise: divide an estimate by 30 and ask what it would take to hit that date. If your revert rate climbs as you aim higher, build the missing checks first.
- **Brian D. Evans** [built two Grok Bots](https://x.com/BrianDEvans/status/2093386515972030780) with early access: one screens pitch decks against set investment criteria, the other tracks usage across AI subscriptions. The post says Grok Bot can interview you to learn your context, which is close to prompt 2.
- **Matt Pocock** lists Lauren among the [top three skill makers](https://x.com/mattpocockuk/status/2105022638368403658). After the two talked, Matt argued for [more abstractions plus harsh lint rules](https://x.com/mattpocockuk/status/2106425743479546343), to leave agents fewer ways to go wrong. Matt also [highlighted a line from Lauren's talk](https://x.com/mattpocockuk/status/2122316570852487441): "nuance tends to lead to slop".
- **Ibelick** made [extract-taste](https://x.com/Ibelick/status/2128766346716500384), a skill that turns a visual reference into typography, components, layouts, and motion. Lauren called it "[a really nice skill!](https://x.com/poteto/status/2129499522242146793)"
- **swyx** posted [a deep dive on Grok Bot](https://x.com/swyx/status/2128724609763877013) from AI Engineer CODE, in which Lauren's bot works out a change with a coworker's bot in Slack and comes back with a PR. Lauren's [AI Engineer talk](https://youtu.be/O_zcc6Xl12g) covers how the team ships quickly without giving up quality.

## What has been tested

The English versions of prompts 2, 3, and 4 were tried with Claude Sonnet on copies of [python-humanize](https://github.com/python-humanize/humanize): 2 and 3 once, and 4 twice with slightly different wording. Each did what it describes: 2 restated the goal and asked one question at a time, 3 traced a real bug without touching a file, and 4 fixed another and showed the output before and after.

That shows they work at least once. It doesn't show they beat your own wording. The other nine, and all the Chinese versions, haven't been tested as written.

## Credits

- **[@SUOHA_AI](https://x.com/SUOHA_AI)** wrote [the Chinese article](https://x.com/SUOHA_AI/status/2129810628533440681) that this repo started from. The twelve situations and the "use when / skip when" format come from there. The prompts here are rewritten from the primary sources, and the article says its versions don't represent Lauren's own advice. Neither do these.
- **Lauren Tan ([@poteto](https://x.com/poteto))** is the source of most of the ideas. If you want the full workflow, install [pstack](https://github.com/cursor/plugins/tree/main/pstack).

Found a misquote or a broken link? Please open an issue.

## License

[MIT](LICENSE). Parts are adapted from pstack, also MIT; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Quoted posts belong to their authors.
