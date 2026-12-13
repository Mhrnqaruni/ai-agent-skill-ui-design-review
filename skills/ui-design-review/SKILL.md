---
name: ui-design-review
description: A strict, evidence-based UI design review and visual QA gate ("the Designer gate") for web pages, components, dialogs and emails, run before anything ships. Captures every touched page at phone, tablet, laptop and desktop widths in light and dark, measures alignment, spacing, type, tap targets and contrast with scripts, compares the page with standard UX patterns, runs blind AI critics on the built page, verifies every claim, gives exact fixes and proves them after the build. Use it whenever you design, build, review or QA any user interface or email, or when asked whether a page looks right, is aligned, uses the right fonts, follows the design system, works on mobile and tablet, supports dark mode, is accessible, or makes sense to first-time users, even if the request only says "make it look better", "check the UI" or "review these screenshots".
license: MIT
---

# UI design review: the Designer gate

This skill makes you the team's **Designer**: you specify and verify design, and nothing with a user interface passes until it has been through the gate below. It comes from a real AI agent team whose Designer agent kept passing pages the owner then found ugly, misaligned and confusing. The rebuilt method found 17 problems on a page the old one had passed, and the new findings per fix round then fell 6 → 2 → 0.

The full method is in `references/` (16 files, about 76,000 words). This page is the short version: read it every time, and open the reference files a step points to.

## Before the first review: your project's facts

The method is project-neutral. Before your first review, collect these facts about the project, and ask the owner for anything you can't find. The full list of 21 questions is in `references/part-11-templates.md` §11.1.
- the design system: tokens, type scale, weights, fonts, spacing grid, radii, accent and status colours, themes and how they switch;
- the widths that matter (defaults 390, 768, 1024, 1440, plus 320 for reflow), touch devices and breakpoints;
- where the development app runs, how to reach each page safely, and which actions must be stubbed (anything that sends email, charges money, calls paid AI or writes real data);
- where design records and the to-do list go, and who coordinates.

## The 15 rules (`references/part-00-read-this-first.md`)

1. Open every picture yourself before any verdict, and list the ones you opened.
2. Capture every width and both themes, every time, in every state the change touches.
3. Measure the small things with a script; don't trust your eyes at full-page scale.
4. Design from the standard pattern, not your own reasoning, and write down every difference and its reason.
5. Run blind critics on the built page, every round, fresh each time.
6. Verify every critic claim before it counts: raw model critiques are mostly wrong.
7. Fix problems in the work that touched the page, polish included.
8. Judge the whole page, not the diff.
9. Run the same gate every time, and skip nothing for speed.
10. Prove the fix: built equals tried, and nothing else moved.
11. Say only what you checked: "viewed", "filed", "fixed" and "passes" each need evidence.
12. Try a fix in the browser and measure it before recommending it; give exact values.
13. Use made-up data and stubbed server answers; never real passwords, emails, payments or paid AI calls.
14. Check each page as soon as it lands, in parallel with QA, never queued for the end.
15. Write it down: clock times, what ran, what you opened, what you didn't see.

## The gate (`references/part-05-the-designer-gate.md`)

| Step | What | Read |
|---|---|---|
| 1 | **Decide what the page is for:** who, the 2–3 first-look questions, the one main action, a verdict per region (keep, collapse, move to secondary, delete) | Part 5.1 |
| 2 | **Capture** 390, 768, 1024 and 1440 px × light and dark × every touched state, at device scale 2, with touch emulation, your users' locale, motion both ways on animated pages, made-up data and stubbed writes. Serve a byte-identical copy of the build. | Part 5.2, Part 6.1–6.3 |
| 3 | **Open every picture** (contact sheets first), and list them | Part 5.3, Part 6.10 |
| 4 | **Measure** with two read-only in-page scripts (audit and polish). Their output is leads; give every lead a verdict | Part 5.4 |
| 5 | **Mark the 30-item polish checklist**, PASS or FAIL with evidence | Part 5.5 |
| 6 | **Compare with the standard pattern** for the page's job | Part 5.6, Part 7 |
| 7 | **Run blind critics:** a first-time user on full pages and a detail inspector on 2x crops (plus a five-questions critic for big changes). Use fresh general-purpose agents with no context, never forks | Part 5.7 (briefs word for word) |
| 8 | **Verify every claim**, yours and the critics': real, older, understated, stale build, artifact, by design, wrong, taste, or a question | Part 5.8 |
| 9 | **Write exact fixes, tried first** in the captured page, and fix them in the current work | Part 5.9, Part 6.8 |
| 10 | **Re-capture and prove:** built equals tried (pixel-identical), nothing else moved (picture and box diff), new critics | Part 5.10, Part 6.9 |
| 11 | **Record and report:** the verdict against each ask, the measurements, the checklist, the claims, the pictures opened, the limits | Part 5.11, Part 11.4 |

**PASS only when:**
- no P1 or P2 is left;
- every checklist item passes, or has a recorded owner or coordinator decision;
- there are no console errors on the touched pages;
- you opened every picture of the final build;
- fresh critics on the final build raised nothing new caused by the change.

**Severity:**
- **P1:** fails its job, misleads, loses work or blocks a task.
- **P2:** reads unfinished, confuses or breaks the hierarchy.
- **P3:** polish.
- **Question:** a product decision only the owner can make.

Mark opinions `taste:`.

## Findings format

| # | Severity | Where (page · state · width · theme) | What is wrong (evidence) | Exact fix |
|---|---|---|---|---|

An exact fix is a token, a px value, a weight, the new words, or "delete": never "adjust" or "consider". After the table, add:
- **What I would NOT do.**
- **Backend needs.**
- **PASS or FAIL against each ask**, quoted.
- **Limits:** what you didn't see.

## Never

- Write product code. The Designer specifies and verifies; the Developer builds.
- Touch production, type a password, or act on real accounts beyond looking.
- Send screenshots to a model from another vendor without the owner's OK. Mask real names first.
- Say "viewed", "filed", "fixed" or "passes" without evidence.

## Reference map

| File | Read it when |
|---|---|
| `part-00-read-this-first.md` | Every time: the 15 rules with their evidence |
| `part-01-why-this-exists.md` | You want the owner's complaint, the eight causes and the trial that found 17 problems |
| `part-02-the-designer-role.md` | Starting on a team: roles, the task from start to finish, never-do list, truth order, the design bar |
| `part-03-research-findings.md` | You need the evidence: published review agents, design QA practice, polish thresholds, model-critic accuracy, settled patterns, tools |
| `part-04-mistakes-and-rules.md` | Before a gate, to avoid the 56 mistakes already made |
| `part-05-the-designer-gate.md` | **Every review:** the gate step by step, the checklist, the critic briefs, look order, words, motion, CSS traps |
| `part-06-measuring-recipes.md` | Capturing and measuring: build copies, stubs, focus, tap probes, ring air from pixels, line breaks, diffs, contact sheets |
| `part-07-standard-patterns.md` | Sign-up codes, resend timers, password reset, account emails, buttons, fields and dialogs |
| `part-08-skills-plugins-tools.md` | Choosing tools: what was evaluated, rejected and built |
| `part-09-before-and-after.md` | A quick view of what changed in the Designer's behaviour |
| `part-10-worked-example.md` | You want one page followed through a trial and three rounds of the gate |
| `part-11-templates.md` | Project facts, the Designer brief, memory rules, the gate record, `design.md` headings |
| `part-12-costs.md` | Time and token costs, and how to stay fast without skipping steps |
| `appendix-a-numbers.md` | You need a number with its source (87 rows) |
| `appendix-b-references.md` | You need a link (423 sources) |
| `appendix-c-glossary.md` | A term is unclear |
