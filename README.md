<div align="center">

# AI Agent Skill: UI Design Review & Visual QA

### The Designer gate: stop AI coding agents from shipping ugly, misaligned, off-standard and confusing pages

An **Agent Skill**, a **Claude Code plugin** and a **76,000-word handbook** that turn any AI agent into a strict UI and UX reviewer. It checks every width and both themes, measures the pixels, compares with standard patterns, runs blind AI critics, verifies every claim and proves every fix.

Works with **Claude Code · OpenAI Codex · Cursor · Windsurf · Gemini CLI · GitHub Copilot** · any agent that reads Markdown

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8A2BE2)](skills/ui-design-review/SKILL.md)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](#install)
[![Built on 423 sources](https://img.shields.io/badge/research-423%20sources-2ea44f)](skills/ui-design-review/references/appendix-b-references.md)
[![WCAG 2.2](https://img.shields.io/badge/WCAG-2.2%20AA-005a9c)](skills/ui-design-review/references/part-05-the-designer-gate.md)

<img src="assets/before-after.png" alt="Before and after the Designer gate. Before, a sign-up code page the AI designer agent had passed: a 6-digit code in a full-width box, no help if the email does not come, a disabled button that says Create account again, and links only 20 px tall. After, the same page after the gate: everything on one centre line, a code field sized for 6 digits, an expiry and check-spam hint, an enabled button with a clear error, and Use a different email on its own line with a 44 px tap area. 17 problems found, 7 serious, new findings per fix round 6 to 2 to 0, 423 sources." width="100%">

</div>

## Why this exists

AI agents write UI fast. Left alone, an AI "designer" agent will happily pass pages that a person finds ugly: a label 2 px off its field, the wrong weight, a tablet layout nobody looked at, a button that reads as a repeat, a flow that confuses first-time users.

This happened to us. Our AI agent team's Designer agent kept passing pages the owner then called "not proper aligned … not proper font". So we:
1. **diagnosed** why it missed them (8 causes: too few widths, no checks for small things, critics only on mock-ups, judging the diff, deferring polish, and more);
2. **researched** how strong design teams and published AI review agents catch these problems, across 423 sources;
3. **rebuilt** the Designer's method as a fixed gate, and **ran it** on real pages.

On a page the old method had passed, the gate found **17 problems, 7 of them serious**. After the fixes, three rounds of the gate found **6, then 2, then 0** new problems. This repo is that method, written so any agent on any project can use it.

## Results from one real project

| | Before | After the gate |
|---|---|---|
| Widths checked | 2 (1440 and 390 px) | 4 (390, 768, 1024, 1440), plus 320, 360, 1920 and text at 200% |
| Themes | Often one | Light and dark at every width |
| Problems found on a page the agent had passed | 0 | **17** (7 serious), each with an exact fix |
| Small details (alignment, centring, wraps, tap targets, gaps) | By eye, on shrunken screenshots | 30+ measured checks per view, confirmed at 2x |
| AI critic claims | Passed on | Every claim verified (6 of 10 rejected in the trial) |
| Fixes | Described in words | Exact values, tried in the browser, proven pixel-identical once built |
| Side effects of fixes | Unseen | Every picture and box diffed; a 1 px change caught |
| New findings per fix round | – | **6 → 2 → 0** |
| Time per page | – | 30–45 minutes, mostly scripted |

## What a review looks like

The agent ends every review with a findings table: verified problems only, each with an exact fix that was tried in the browser first. Here are five real findings from the trial on the page in the picture, with the fixes that were built:

| # | Severity | Where | What is wrong (evidence) | Exact fix |
|---|---|---|---|---|
| 1 | P2 | Code step · all widths · both themes | Nothing helps if the email doesn't arrive; the standards give this help from the start | Under the field from the start: "It works for 10 minutes. Not there? Check spam or junk." |
| 2 | P2 | Code step · all widths · light vs dark | "Create account" is disabled at 60% opacity until 6 digits are in: in light it reads as a pale button that works (about 2.8:1), in dark as switched off, and nothing says why | Keep it enabled; a press with fewer than 6 digits shows "Enter the 6-digit code from your email" on the field |
| 3 | P2 | Form → code step | Both steps say "Create account", so the second reads as a repeat ("Did it fail?") | The form says **Continue**; only the code step says **Create account** |
| 4 | P2 | Code step · all widths | A 6-digit code in a 310–360 px box doesn't hint at what's expected | `width: 160px`, sized to the answer |
| 5 | P2 | Code step · all widths | "Send again" and "Use a different email" are link buttons 19.6 px tall with no padding: too small to tap, and the only way to fix a mistyped address | Pad both to a 44 px tap area, then re-check what's around them (the next round found the new focus ring touching the button) |

After the table come: **What I would NOT do**, **backend needs**, **PASS or FAIL against each ask**, and **limits**, meaning what wasn't seen.

## Install

### Claude Code (plugin)

```text
/plugin marketplace add Mhrnqaruni/ai-agent-skill-ui-design-review
/plugin install ui-design-review@ai-agent-skill-ui-design-review
```

### Any agent that supports Agent Skills (Claude Code, OpenAI Codex and others)

Copy the skill folder into your agent's skills folder:

```bash
git clone https://github.com/Mhrnqaruni/ai-agent-skill-ui-design-review.git
# Claude Code, for all projects (or .claude/skills/ inside one project)
cp -r ai-agent-skill-ui-design-review/skills/ui-design-review ~/.claude/skills/
# OpenAI Codex
cp -r ai-agent-skill-ui-design-review/skills/ui-design-review ~/.codex/skills/
```

### Any other agent (Cursor, Windsurf, GitHub Copilot, Gemini CLI, Aider and others)

Give the agent [`HANDBOOK.md`](HANDBOOK.md), or add this line to your `AGENTS.md` or rules file:

> Before any UI change is marked done, run the Designer gate in `HANDBOOK.md`. Read Part 0 and Part 5 first.

**Then, once per project:** answer the 21 questions in [Part 11.1](skills/ui-design-review/references/part-11-templates.md): your design system, widths, themes, where the app runs, and what must be stubbed. The method is project-neutral; your facts make it exact.

## Use it

Ask your agent in plain words, for example:
- "Review the sign-up page with the ui-design-review skill. The app runs at http://localhost:3000."
- "Run the Designer gate on the pages this branch changes."
- "Write `design.md` for the new settings page, then check the built page with the gate."
- "A critic says the button is 2 px off the field. Verify it."

On the first review the agent collects your project's facts and asks you for anything it can't find ([Part 11.1](skills/ui-design-review/references/part-11-templates.md)).

## How the Designer gate works

<img src="assets/designer-gate.png" alt="The Designer gate in 11 steps, in three phases. Look: 1 decide what the page is for; 2 capture every view: 390, 768, 1024 and 1440 px, light and dark, every state; 3 open every picture. Check: 4 measure with scripts; 5 the 30-item polish checklist; 6 compare with standard patterns; 7 blind AI critics; 8 verify every claim. Fix and prove: 9 exact fixes, tried first; 10 re-capture and prove; 11 record and report. Repeat 9 and 10 until nothing new is found: 6, then 2, then 0 new findings in the example. PASS only with no P1 or P2 left." width="100%">

<details>
<summary><b>The 11 steps as text</b></summary>

1. **Decide what the page is for:** who uses it, the 2–3 questions it must answer at first look, and its one main action.
2. **Capture** 390, 768, 1024 and 1440 px, light and dark, in every state the change touches, at device scale 2, with made-up data and stubbed writes.
3. **Open every picture** and list them. No verdict on a view nobody opened.
4. **Measure** with two read-only in-page scripts: alignment, spacing, type, contrast, tap targets and line breaks.
5. **Mark the 30-item polish checklist,** each item PASS or FAIL with evidence.
6. **Compare with the standard pattern** for the page's job: GOV.UK, WCAG 2.2, Apple, Material, Baymard and others.
7. **Run blind AI critics:** a first-time user on full pages and a detail inspector on 2x crops, both with no context.
8. **Verify every claim,** yours and the critics', by measuring it before it counts.
9. **Write exact fixes, tried first** in the captured page.
10. **Re-capture and prove:** what was built matches what was tried, pixel for pixel; nothing else moved; new critics look.
11. **Record and report:** the verdict against each ask, the evidence and the limits. PASS only with no P1 or P2 left.

</details>

**What makes it different from "look at a screenshot and give feedback":**
- **Measure the pixels, verify the critics.** Scripts measure the facts (alignment, spacing, type scale, contrast, tap targets, line breaks). AI critics find what scripts can't (confusion, missing help, misleading words). Every critic claim is checked before it counts.
- **Every width, every theme, every state:** focus, errors, empty, loading, dialogs, time-based states and special entry routes. Most UI bugs hide in a state nobody captured.
- **Standard patterns first.** Sign-up codes, resend timers, password reset, account emails, buttons, fields and dialogs follow GOV.UK, WCAG 2.2, NIST, OWASP, Apple, Material and Baymard, with sources.
- **Proof, not "looks fixed".** Every fix is tried in the browser before it's recommended, built, then shown to be pixel-identical to what was tried, and nothing else may move.

## What the research found

A few of the 87 numbers in [Appendix A](skills/ui-design-review/references/appendix-a-numbers.md):
- **Raw AI critiques of UI screens are mostly wrong:** only 13% of 5,927 model critiques were valid ([UICrit, 2024](https://arxiv.org/abs/2407.08850)). So every claim is verified.
- **Models miss small details on full screenshots.** Zooming into the region raised small-target accuracy from 18.9% to 48.1% ([ScreenSpot-Pro](https://arxiv.org/abs/2504.07981)). So the detail critic gets 2x crops.
- **Grid overlays don't help models locate problems:** about 0 overlap with the true region, against 0.222 for numbered patches ([UICrit](https://arxiv.org/abs/2407.08850)).
- **Simulated users aren't users:** a model's first clicks differed significantly from people's in 53% of tests, and personas didn't help ([What Would GPT Click](https://arxiv.org/abs/2605.18302)).
- **Polish needs a habit, not a phase:** Linear shipped more than 1,000 small quality fixes in about two years ([Linear](https://linear.app/blog/quality-wednesdays)), while misalignment ranks lowest in GitLab's bug triage ([GitLab](https://handbook.gitlab.com/handbook/product-development/how-we-work/issue-triage/)). Deferred polish never gets fixed.
- **Automated accessibility checks find about 57% of issues by volume** ([Deque](https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues)): necessary, not sufficient.

## What's inside

```text
.
├── README.md
├── HANDBOOK.md                          # the full handbook, one file (give it to any agent)
├── skills/ui-design-review/
│   ├── SKILL.md                         # the skill: rules, the gate, PASS, findings format, reference map
│   └── references/                      # the handbook split by part, loaded only when needed
├── .claude-plugin/                      # Claude Code plugin and marketplace manifests
└── assets/                           # the pictures in this README
```

| Part | What it covers |
|---|---|
| [0. Read this first](skills/ui-design-review/references/part-00-read-this-first.md) | 15 rules, each learned from a real mistake |
| [1. Why this exists](skills/ui-design-review/references/part-01-why-this-exists.md) | The owner's complaint, the eight causes, the trial that found 17 problems |
| [2. The Designer role](skills/ui-design-review/references/part-02-the-designer-role.md) | Role, task, never-do list, truth order, design bar, teamwork |
| [3. Research findings](skills/ui-design-review/references/part-03-research-findings.md) | Published review agents, design QA practice, polish thresholds, model-critic accuracy, tools |
| [4. Mistakes and rules](skills/ui-design-review/references/part-04-mistakes-and-rules.md) | 56 mistakes, with evidence and the rule each became |
| [5. The Designer gate](skills/ui-design-review/references/part-05-the-designer-gate.md) | The 11 steps, the 30-item checklist, critic briefs word for word, verification, words, motion, CSS traps |
| [6. Measuring recipes](skills/ui-design-review/references/part-06-measuring-recipes.md) | Build copies, stubs, keyboard focus, tap probes, focus-ring air from pixels, diffs (Playwright and Pillow code) |
| [7. Standard patterns](skills/ui-design-review/references/part-07-standard-patterns.md) | Emailed codes, resend timers, password reset, account emails, buttons, fields and dialogs |
| [8. Skills, plugins and tools](skills/ui-design-review/references/part-08-skills-plugins-tools.md) | What was evaluated, rejected and built, and why |
| [9. Before and after](skills/ui-design-review/references/part-09-before-and-after.md) | The behaviour change, row by row |
| [10. Worked example](skills/ui-design-review/references/part-10-worked-example.md) | One page through a trial and three gate rounds, with times |
| [11. Templates](skills/ui-design-review/references/part-11-templates.md) | Project facts, Designer brief, memory rules, gate record, `design.md` |
| [12. Costs](skills/ui-design-review/references/part-12-costs.md) | Time and tokens, and how to stay fast without skipping steps |
| [Appendices](skills/ui-design-review/references/) | 87 numbers with sources, 423 references, glossary |

## FAQ

**How do I make my AI coding agent produce better-looking UI?**
Don't ask it to "look harder". Give it a fixed gate: capture every width and theme, measure the details with scripts, compare with standard patterns, have blind critics look, and verify everything. This skill is that gate.

**Can an AI agent review UI design reliably?**
Only with help. Raw model critiques are often wrong, and models miss pixel detail on full screenshots. This method pairs scripts, which measure, with critics, which judge meaning, and verifies every claim. The research is in [Part 3](skills/ui-design-review/references/part-03-research-findings.md).

**Does it need Figma or a design tool?**
No. It reviews the real built page in a browser (Playwright), plus emails rendered locally.

**Does it work with my design system and stack?**
Yes. The method is project-neutral. You give it your tokens, type scale, widths and themes once (Part 11.1). The examples come from one React web app and are labelled `Example (MST)`.

**Is it only for web?**
The capture and measuring recipes are for web pages and HTML emails. The gate, the checklist, the critics and the patterns apply to any UI.

**Is it safe to run?**
The measuring scripts are read-only, every write is stubbed, data is made up, and no password is ever typed. Screenshots go only to your own agent's subagents unless you allow otherwise.

**How long does it take?**
About 30–45 minutes per changed page once the scripts exist. In the example, fix rounds took 28–35 minutes from ask to verdict.

## Origin

This was written by the Designer agent of an AI agent team (Manager, Researcher, Designer, Developer and QA) that builds [MySmartTeach](https://mysmartteach.com), an AI marking app for teachers. Every number in it comes from that team's records or from the cited research. Examples from the project are labelled **Example (MST)**.

## Contributing

Issues and pull requests are welcome, especially:
- new standard patterns with sources (checkout, search, onboarding, settings, data tables);
- measuring recipes for other stacks (native mobile, desktop);
- results from running the gate on your project.

## License

[MIT](LICENSE). Use it, adapt it, ship better pages.

<sub>Keywords: AI agent skill, Agent Skills, Claude Code skill, Claude Code plugin, Codex skill, Cursor rules, AI designer agent, UI design review, UX review, design QA, visual QA, UI polish, design system compliance, responsive design testing, dark mode testing, accessibility, WCAG 2.2, Playwright screenshots, LLM UI critique, multimodal UI evaluation.</sub>
