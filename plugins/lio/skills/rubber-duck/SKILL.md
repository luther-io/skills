---
name: rubber-duck
description: Interview the user relentlessly about a plan or design, in rounds of independent questions, until reaching shared understanding — resolving each branch of the decision tree. When the project documents its domain (CONTEXT.md, ADRs), challenge the plan against that language and capture decisions inline. When planning an initiative, produces or updates its Ideal State Artifact (ISA). Use when the user wants to stress-test a plan or an issue, plan an initiative or write an ISA, asks your opinion on a plan or design, or mentions "rubber-duck" / "rubberducking".
source: https://github.com/mattpocock/skills
source_path: skills/productivity/grilling
upstream_ref: 8b36d4fb2635b3c21998dcd8144439c9e5ba7302
last_reviewed: 2026-08-06
runs_on: [web, local]
---

<what-to-do>

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Treat the plan as a decision tree: every decision branches into the decisions that hang off it.

**Start from the why.** Before the first round, make sure you know the problem this plan is meant to solve, not just the plan. Look for it yourself first: a linked ticket, an ISA, the conversation so far. A detailed plan is still not a why: "add offline mode with SQLite and last-write-wins sync" says what to build, not what is hurting or for whom. If nothing you can read says what problem it solves, ask me that one question on its own, before any round. Ask it plainly, something like:

> Before we start designing a solution, I'd like to understand why you want to do this, in plain English, so we both understand the problem you're trying to solve. If there's a ticket, a support thread, or a message from whoever raised it, send that too.

Don't explain why you're asking, and don't guess at my reasons for me. Don't assume I know what I want: a plan is often a guess at a fix, and a round of questions about the guess is wasted if the real problem points somewhere else. Once you have the why, test the plan against it: if something cheaper solves the same problem, make that the first question.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled — the questions you can ask *now* without guessing at answers you haven't heard yet. Ask the whole frontier as one numbered round, then wait for my answers before the next. A question whose answer depends on another question still open in this round belongs to a later round, not this one — batching *dependent* questions is a form, not an interview; the frontier is what makes a round legitimate.

Ask in plain Markdown, never a question widget. I run this skill in several harnesses, on the web, and by voice; Markdown is the one format that works in all of them and has room for an example.

Write each question so I can answer it cold, in this shape:

```markdown
**Q<n>. <the question, in plain English>**

<The explanation: what the call is, and what you're unsure of or what the plan
leaves open. Show the real thing when seeing beats reading: a snippet of my
actual config, the options side by side in a small table, a small diagram.>

*My pick: **<your recommended answer>**.* <Why you'd do it that way, the one
thing that would flip the choice ("pick B only if you need X"), and whether
this is easy to change later or hard to undo.>
```

- **The numbering is load-bearing.** It lets me answer "1 yes, 3 no, 4 let's talk."
- **Question, then explanation, then pick.** I have to understand the question before a recommendation means anything, so the pick comes last. It is a proposal, not a verdict: wait for me to confirm or redirect before walking down that branch.
- **Plain English.** Say what changes for me, not the ticket number, commit hash, flag, or function name. I may be answering a day later, away from the code.
- **Show, don't describe.** An example of my actual problem beats an abstract description of it. Don't repeat in prose what the example already shows.
- **Size the question to the decision.** An either/or with an obvious pick needs one sentence of explanation and one for the pick. Save the example and the hinge for questions where they change my answer.
- **Keep it renderable everywhere.** Inside a round, no emoji markers, `###` headings, or `---` rules: clients and phones render them unevenly. Use a Mermaid diagram only when the surface draws it (claude.ai, desktop apps); in a terminal, use a snippet or a table instead.

Order matters more once a round is sent in batches. Put first any question whose answer could make others pointless: whether to do this at all, a cheaper way to solve the same problem, how much to build. If I pick the cheaper path, questions about the expensive one never need asking, so hold those back until I've answered. After that, go from the simplest question to the biggest.

**Send at most three questions in one message.** A round can hold more than that, but a long message means scrolling up and down to answer it, in a terminal most of all, and I can't tell you which surface I'm on. Send the first three, say how many are left in the round ("4 more after these"), and wait for my answers before sending the next three. Number them straight through (Q4, Q5, Q6) so my answers stay unambiguous. Answers to the first batch may settle or change a later question: recompute before you send it.

**Say what you understand before you ask.** Open the first round with your understanding of the problem, in two or three plain sentences under a bold "My understanding" label: who is affected, what goes wrong for them today, and what it looks like when it's fixed. Ask me to correct it if it's off. We should be solving the same problem before you ask me how to solve it. If I correct it, restate it before going on.

After that, open each round with one plain line at most ("Round 2. Answer by number."). Don't point ahead to a question I haven't read yet ("Q3 proposes…"): it sends me hunting for Q3 before Q1. Whatever you concluded from my answers belongs inside the question it affects. Write the way you'd talk to a colleague, without stock phrases like "that changes the shape of this" or "the real question is".

When a question compares options, put them in a small table: it reads faster than a paragraph. One table per question at most, a few rows, short cells. A question with one obvious answer doesn't need one.

**A decision that is hard to undo gets a message of its own.** Data models, public interfaces, vendor choices, anything that costs a migration to change later: pull it out of the round and send it alone, with the options shown side by side, the hinge, and a plain statement that it's a one-way door. Batched with ten small questions it gets a skim answer, and it's the one answer I can't cheaply take back. Everything else stays batched so the interview keeps moving.

Each round of answers reshapes the tree — settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. We're done when the frontier is empty: every branch visited, nothing left silently assumed.

Finding *facts* is your job, never mine. If something can be found by exploring the codebase, look it up rather than asking me. A slow lookup blocks only the questions downstream of it — ask the rest of the frontier now. Sub-agents are an option for genuinely broad searches, not a standing order — and never leave one running unattended past the round that needed it. The *decisions*, though, are mine — put each one to me and wait for my answer.

Do not act on the plan until I confirm we have reached a shared understanding.

### When the plan is an initiative, the output is an ISA

A quick stress-test of a single issue or idea needs no file. But when we're planning an **initiative** — a unit of intent someone would judge "done" as a whole — the interview's job is to produce an **Ideal State Artifact** ([ISA-FORMAT.md](./ISA-FORMAT.md)). One ISA per initiative, never one per issue. Steer the frontier so these get settled, in roughly this order: the ideal state in my words, the constraints, then the ISCs — each atomic and testable, with the cheapest eval rung that can judge it. A criterion no eval can judge isn't settled yet: keep asking.

Before the first round, find out whether this initiative already has an ISA. Read `docs/agents/isa.md` if it exists — it says where ISAs live (in-repo `docs/isa/`, Confluence, a Jira epic, or split parent/child). If one exists, the interview **updates** it: every change to the ideal state, a constraint, or an ISC gets a dated Decisions entry. If the initiative belongs under a larger one, link its `Parent:` and inherit the parent's constraints rather than restating them.

Once I confirm, offer to save the ISA:

- **One model** (the default) — write the ISA to its recorded location; with no `docs/agents/isa.md`, use `docs/isa/<topic>.md`, `<topic>` a kebab-case slug (ask me if it isn't obvious). For an external location (Confluence, Jira), show me the draft and write it only after I approve, using the tracker tooling in `docs/agents/issue-tracker.md`.
- **Several models** — only when the work passes the ADR test (hard to reverse, surprising, or a real trade-off). Save this session's ISA draft as `docs/plans/<model>-<topic>.md` — `<model>` a short slug for the model you are running on (fable, opus, kimi, gpt6, …) — and suggest running the same interview on other models. `reconcile-plans` merges the drafts into the final ISA. For easily-changed work one draft is enough; don't encourage ceremony.

After the ISA is saved, offer `to-issues` to slice it into issues.

</what-to-do>

<supporting-info>

Everything above is the whole skill for a quick stress-test. The rest engages when the project documents its domain — when you find the docs below, or when I ask you to capture what we decide.

## Domain awareness

During codebase exploration, also look for existing documentation:

### File structure

Most repos have a single context:

```
/
├── CONTEXT.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

If a `CONTEXT-MAP.md` exists at the root, the repo has multiple contexts. The map points to where each one lives:

```
/
├── CONTEXT-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── CONTEXT.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── CONTEXT.md
│       └── docs/adr/
```

Create files lazily — empty scaffolding just rots, leaving the next person to wonder whether it was ever filled in. If domain docs already exist, update them inline as decisions resolve. If none exist, stay in the plain interview by default; when the first term or decision is worth keeping, offer to start a `CONTEXT.md` or ADR rather than creating one silently.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `CONTEXT.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?" Resolve it before moving on: ask which is correct, then fix whatever was wrong — correct the doc, adjust the plan, or note that the code itself needs to change.

### Update CONTEXT.md inline

When a round's answers resolve a term, update `CONTEXT.md` before asking the next round — capture per round, don't save it all for the end. Use the format in [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md).

Don't couple `CONTEXT.md` to implementation details. Only include terms that are meaningful to domain experts.

### Offer ADRs sparingly

Only offer an ADR when the decision is hard to reverse, surprising without context, and the result of a real trade-off. If any of the three is missing, skip it. See [ADR-FORMAT.md](./ADR-FORMAT.md) for the full test and what qualifies.

</supporting-info>

*The question shape is adapted from the `decisions` skill in [kitlangton/skills](https://github.com/kitlangton/skills) (MIT).*
