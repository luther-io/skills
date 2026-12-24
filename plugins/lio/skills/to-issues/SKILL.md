---
name: to-issues
description: Break an ISA (or a plan, spec, or PRD) into independently-grabbable issues on the project issue tracker using tracer-bullet vertical slices. Use when user wants to slice an ISA into issues, convert a plan into issues, create implementation tickets, or break down work into issues.
runs_on: [web, local]
---

# To Issues

Break an initiative into independently-grabbable issues using vertical slices (tracer bullets). The usual source is an ISA and its ISCs; a plan, spec, or PRD works too.

The issue tracker and triage label vocabulary should have been provided to you — run the `marshal` skill if not.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes an issue reference (issue number, URL, or path) as an argument, fetch it from the issue tracker and read its full body and comments.

If the source is an **ISA** (Ideal State Artifact — see `docs/agents/isa.md` for where they live), read it in full: its ISCs are the definition of done for every slice, its constraints bind every slice (they stay on the ISA or epic; never copy them into each issue), and its Decisions log overrides anything older in the conversation. An ISA is sliced per initiative — for a parent ISA with child ISAs, slice each child, not the parent. If the user passes a plan that clearly describes an initiative but there's no ISA, say so and offer `rubber-duck` to write one first; proceed without it only if they decline.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Issue titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Probe the tracker's native fields

Before drafting, discover what this project's tracker natively supports: issue types, labels, priority, and sizing (Linear's estimate field, if enabled for the team; Jira story points or custom fields such as t-shirt size — check the issue type's field metadata; GitHub labels and Projects fields).

Metadata goes in native fields, never in body prose. Only data with no native home earns a body header line (e.g. **Repo:** / **Files:** in a multi-repo project). If the tracker has no sizing field, omit sizing entirely — free-form metadata text just takes up space. HITL/AFK is expressed as the work-type label (`hitl` / `afk`, mapped in the triage-labels doc), never in the body.

Links between issues follow the same rule: use the native field when it exists, a one-line header only when it doesn't, and never write a value that says "none".

| Thing | Jira / Linear | GitHub Issues | Local files (`issues/NNNN-slug.md`) |
| --- | --- | --- | --- |
| Type (`afk` / `hitl`, bug) | Labels and issue type | Labels | In the status line |
| Parent | Native parent field | Sub-issues if the repo uses them; otherwise omit | Omit; `issues/README.md` is a flat index |
| Dependencies | Native "blocks" link | `Blocked by: #14` line, only when blocked | `Blocked by: 0003` in the status line, only when blocked |
| Sub-tasks | Native sub-tasks; the parent Story links them | Flat issues unless the repo uses sub-issues | Flat files, one per slice |
| Spec | One-line footer | One-line footer | One-line footer, omitted if there's no ISA |

A local issue file starts like this, and nothing else goes above **What**:

```markdown
# 0004 Add Needs EOB status to report-workorders

Status: open · Type: afk · Blocked by: 0002
```

### 4. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Prefer many thin slices over few thick ones
- Any prefactoring should be done first
- From an ISA: each slice cites the ISC IDs it satisfies (fully or partly), and every ISC is covered by at least one slice
</vertical-slice-rules>

**Stories and sub-tasks.** When the tracker has a hierarchy and the work needs it, a **Story** is one outcome (usually one ISC) and its **sub-tasks** are the slices. The Story says What and Why, links its sub-tasks, and keeps only story-level checks ("sub-tasks X and Y are done, and one end-to-end run passes"). The detailed checks live on each sub-task. Never copy a sub-task's checklist onto its Story. Without a hierarchy (most GitHub repos, local files), every slice is a flat issue.

**Coverage check (ISA source only).** Before quizzing, map ISCs → slices. An ISC no slice covers is a gap — add a slice or flag it. A slice that covers no ISC is either prefactoring/spike work (fine — say so) or scope the ISA doesn't ask for (flag it; the ISA wins, or the user adds a Decisions entry). Don't split an ISC across slices so finely that no single slice can run its eval.

**Prefer a spike when the plan rests on unverified assumptions.** If neither the plan nor the team has verified how an external system actually behaves (an undocumented API, a third-party app's real payloads, a retry policy nobody has observed), don't write implementation slices on top of the guess. The first slice manufactures the missing knowledge — stand up the smallest thing that lets you observe reality (a minimal server capturing real requests, a probe script) and write down what you learn. Downstream slices then build on evidence instead of assumed expertise.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change — rename a column, retype a shared symbol — whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own issue blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in an issue blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify issue — green is promised only there.

### 5. Check the breakdown with the user

Show the breakdown so it can be judged at a glance, then ask only about the calls that are really open.

**The breakdown.** One compact table, one row per slice, in dependency order:

```markdown
| # | Slice | Shape | Type | Blocked by | Covers |
| --- | --- | --- | --- | --- | --- |
| 1 | Capture real webhook payloads | Spike | AFK | | ISC-2 |
| 2 | Show "Needs EOB" on the work-order report | Task | AFK | 1 | ISC-1, ISC-2 |
```

**Shape** is Task / Bug / Spike (the templates below). **Type** is HITL / AFK. **Covers** holds the ISC IDs or user stories the slice satisfies. Drop a column that would be empty for every row. Proposed native-field values (estimate, priority, labels, parent Story — whatever step 3 found) go in one line under the table: state the default once, and name only the slices that differ.

When slices block each other in more than a straight line, add a small dependency diagram: a Mermaid flowchart where the surface draws it (claude.ai, desktop apps). In a terminal the **Blocked by** column is enough.

With an ISA source, follow the table with the coverage map. Lead each line with what the ISC says, in a few words, so the user doesn't have to look up what "ISC-4" means; then the slices that satisfy it. Call out any uncovered ISC or ISC-less slice.

```markdown
- **ISC-1** Finance user exports exactly the filtered invoices → slice 1
- **ISC-4** Over 10,000 invoices: no file, a clear message → slice 3
```

**The decisions.** A fixed checklist ("does the granularity feel right?") makes the user re-review the whole table to find what you were unsure about. Find those spots yourself — a slice you nearly split or merged, a dependency that could run either way, a slice marked HITL that might be AFK, something the plan doesn't say, a field value you guessed — and ask each one as a numbered question. Use plain Markdown, never a question widget: this skill runs in several harnesses and Markdown works in all of them.

Questions buried in prose get missed, and then your guesses ship as if they were agreed. So make them impossible to miss:

- Put them straight after the table and coverage, under a line that says how many there are in total and that nothing is created until they're answered.
- Send at most three in one message, simplest first, and say how many are left ("3 more after these"). A long list pushes the table off the screen, and in a terminal the user ends up scrolling back and forth to answer. Number them straight through across messages (Q4, Q5, Q6), and wait for answers before sending the next batch.
- Everything you need from the user is a numbered question. Never tuck a default into a bullet, a bracket, or an "I assumed…" sentence: if being wrong about it would change an issue, it is a question.
- Write each one in this order: the question as the title; then what you're unsure of, or what the plan leaves open; then your pick and why you'd do it that way, with what would change your mind. The user has to understand the question before a recommendation means anything.
- Keep it short: one or two sentences for each part. End the list by saying how to answer.

```markdown
**3 decisions before I create anything**

**Q1. Merge slices 3 and 4?**

Both change only the report filter, and I can't tell from the plan whether either one is useful without the other.

*My pick: **merge**.* You can't check one without the other, so two tickets would close on the same day anyway. Keep them apart only if two people will work on this at once.

**Q2. …**

Reply with the numbers, like "1 yes, 2 no".
```

If nothing is open, say so and ask the one question that remains: does this breakdown look right? Iterate until the user approves it.

**When the ISA doesn't answer a question, fix the ISA.** If you had to ask because an ISC is vague, silent, or can't be checked as written ("memory stays flat" — measured how?), the answer belongs in the ISA, not only in an issue. Otherwise the next person to read the ISA hits the same gap, and the issue and the ISA drift apart. Before publishing anything, show the user the ISA change — a dated Decisions entry, plus the sharpened ISC or a new one with the next number — and write it once they approve. Follow `rubber-duck`'s ISA-FORMAT rules: never renumber, and the Decisions entry comes first. For an ISA that lives outside the repo (Confluence, a Jira epic), show the draft and use the tracker tooling. If the gaps are more than a few answers can close, stop and offer `rubber-duck` to rework the ISA.

### 6. Publish the issues to the issue tracker

**Translate, don't transcribe.** Write for a capable person on the team who has never opened this part of the code and wasn't in the planning conversation: the developer who joined today, the tester who will close the issue, the product owner deciding its priority. They have not seen the source plan or any of its shorthand. Every issue must stand alone, and its body must make sense to all three.

- The plan supplies decisions and evidence — never sentences. Re-derive each issue in your own words, after checking the actual state of the repo.
- Concise beats complete. Self-contained doesn't mean exhaustive: 2–4 sentences of context, tight bullets, one explanation per fact. Every sentence must change what the assignee does or how they verify it — cut anything else.
- Explain every citation in one plain sentence instead of name-dropping it. "About 13% of workouts arrive with a corrupted heart-rate series (upstream bug HAE #60)" — never "HAE #60: …". This applies to upstream issue numbers, review findings, and ADRs alike.
- Technical detail lives in **Pointers**, not in the body. The other sections describe behavior a person can see: no file paths, function names, flags, or stack traces there. Paths, line numbers, and snippets go in **Pointers** at the bottom, and only for code that exists and that you verified while drafting — a concrete `dashboard.controller.js:56` saves the assignee rediscovery. For greenfield work there is nothing to point at yet: describe the end-to-end behavior and leave **Pointers** out. Never invent paths.
- If a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), put it in **Pointers** and note briefly that it came from a prototype. Trim to the decision-rich parts.

**Write plain English, like a teammate, not a spec.** Aim for the way you'd explain it to a smart friend who doesn't work in software: short sentences, one idea each, everyday words. If a sentence needs a second read, split it or cut it.

- Write for a person, not an agent: no instructions addressed to an AI, no prompt-style commands ("You must…"), no shorthand from this session.
- Name the real thing: the payer, the person, the screen, the report. Never abstract roles ("the Owner", "the target system", "the orchestration layer").
- One check per bullet, written as what happens. No noun piles ("verification, holds, selected claims, and closing are correct").
- Everyday words over spec jargon: "keep every run", not "preserve execution provenance"; "the call as it happened", not "first-pass qualification evidence". When a project term is unavoidable, link the project's glossary once.
- No unrequested clarifying asides ("code sends the digits; an AI never does"). They're often wrong and read as filler.
- If something is genuinely undecided, add an **Open question** section with the question, rather than vague wording around it.
- Project-wide rules (operating limits, data handling, approval rules) live on the epic or ISA. Don't repeat them in each issue.

**Every issue says how to tell it's ready to close.** The **Ready to close when** section is required in every shape. Each bullet is one short line that a person can check and tick off: "A user who is not in Finance does not see the Export CSV button", not "access control works". Say who or what, then what happens; leave out how it's built. Three to seven bullets is usual — past that, the slice is probably too big. When the check is a command, give the command. With an ISA source, the ISC's eval appears here, phrased as the check to run — don't restate the ISC in a section of its own.

**Make the sections render.** A heading that arrives as literal `## What` makes every issue look broken, so send each tracker the format it actually renders:

- **GitHub, Linear, Gitea / Forgejo, local files** — Markdown, as the templates are written.
- **Jira** — does not render Markdown unless told to. Send the templates as Markdown and name the format in the call: with the `twg` CLI, `--description-format markdown`. Fall back to HTML (`<h2>` section headings, `<ul><li>` bullets) only when the write command has no Markdown option. Never send Jira wiki markup (`h2. Heading`). The command's `--help` and the tracker tooling in `docs/agents/issue-tracker.md` say which formats it accepts.
- **Anything else** — check how the tracker takes rich text instead of assuming Markdown.

After creating the first issue, read it back (or open it) and confirm the headings, bullets, code, and links rendered. Fix the format before publishing the rest: one broken issue is a quick edit, twelve is a cleanup job.

Keep the sections in the template's order, and add no sections beyond the template's (an **Open question** section is the one exception).

For each approved slice, publish a new issue using the matching template below. Set metadata (type, estimate, priority, HITL/AFK, parent, dependencies) through the native fields found in step 3, or the status line for local files. Apply the `new` provenance label where the tracker has labels, so each issue is identifiable as agent-created. They enter the inbox state automatically (no state label means inbox).

Publish issues in dependency order (blockers first) so links point at real identifiers. Every issue ends with one footer line, after its last section, and only the parts that apply:

`Spec: <ISA link or path> (ISC-4) · Terms: <glossary link>`

<task-template>
## What

1–3 plain sentences: what this issue builds or changes, starting with a verb. For a Story, also list its sub-tasks here, one line each.

## Why

1–3 sentences: what's broken, missing, or manual today, and who it affects.

## Ready to close when

- One short, checkable line per bullet: who or what, then what happens
- …

## Not in this ticket

One line naming nearby work that belongs elsewhere, with its issue IDs. A sibling slice that isn't published yet has no ID: name it in words, and let the native link carry the relation. Omit if there's nothing worth naming.

## Pointers

Where to start in the code: `path/file:line` for the code in the way, a verified snippet, prototype code. Omit if there's nothing to point at.
</task-template>

<bug-template>
## What's broken

The defect in plain English: what the person sees, and what they should see instead.

## How to reproduce

1. Numbered steps from a clean start
2. …
3. Observed vs expected result

## Fix

The known or suspected remedy, and why it's safe for everything else that uses the same code.

## Ready to close when

- The steps above now give the expected result
- The tests that cover the touched code still pass (name the command)

## Pointers

The offending `path/file:line` (the code exists by definition), plus any error text or stack trace.
</bug-template>

<spike-template>
## Question

The specific unknown, and why guessing is riskier than finding out.

## How to find out

The concrete method: stand up a minimal server and capture real requests, run a probe against the live API, read the vendor's actual responses.

## Ready to close when

- The findings or decision are written down where downstream issues can cite them (say where)
- Small enabling code (such as the capture harness) may land; shipped features don't
</spike-template>

Do NOT close or modify any parent issue.

---

*Inspired by the `to-tickets` skill in [mattpocock/skills](https://github.com/mattpocock/skills); this version has diverged enough to be maintained independently. The question shape in step 5 is adapted from the `decisions` skill in [kitlangton/skills](https://github.com/kitlangton/skills) (MIT).*
