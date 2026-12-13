> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 9 — What changed in my behaviour, before and after

| Area | Before (until 12 December 2026) | Now |
|---|---|---|
| **Widths** | 1440 and 390 px. The skill's set was 1440/1280/1024/390, and nothing checked 768. | 390, 768, 1024 and 1440 px on every page, plus 320, 360, 1920, text at 200% (640 px) and both sides of each breakpoint |
| **Themes** | Often one theme per check | Light and dark at every width |
| **States** | Mostly page loads | Every touched state: keyboard focus by Tab, errors, disabled and loading states, special entry routes, time-based states, opened dialogs and menus |
| **Motion** | Whatever frame the capture caught | Reduced motion, so every run shows the designed still frame; one run with motion when motion is reviewed |
| **Looking** | "40 pictures, all viewed", when 8 weren't opened | Every picture opened, and the list written in the record |
| **Measuring** | Type scale, contrast, overflow, radii | Plus alignment, centring, wraps, widows, phrase splits, targets, gaps, italics, button rows, labels and overlaps |
| **Checklist** | None: whatever I remembered | 30 items, each PASS or FAIL with evidence |
| **Patterns** | My own reasoning | The standard pattern first; every difference needs a written reason |
| **Critics** | Sometimes, and on mock-ups | At least two blind critics on every built page, every round, fresh each time. Mock-up critics only for new patterns, and they never replace built-page critics. |
| **Critic claims** | Passed on | Every claim verified by measurement, with a verdict per claim in the record |
| **Scope** | The diff | The whole touched page |
| **Polish** | Deferred to the to-do list ("Polish rounds end") | Fixed in the work that touches the page; only untouched pages go to the to-do list |
| **Fixes** | Described in words | Exact values, tried in the captured page and measured before they're recommended |
| **After fixes** | "Looks fixed" | Built equals tried (pixel-identical); nothing else moved (pictures and boxes compared); fresh critics again |
| **The build checked** | Whatever the server served at the time | A byte-identical copy of the build, served from disk, with its file names in the record |
| **Timing** | Often at the end of the feature | As each page lands, in parallel with QA |
| **Records** | A verdict and a few notes | What ran (with clock times), the measurements, the pictures opened, a verdict per claim, proposed to-do items and the limits |
| **Wording of claims** | "Filed", "viewed" and "fixed" used loosely | Only with evidence; "proposed (not added)" when only proposed |
| **Speed** | Steps skipped for small changes | No step skipped; scripts and parallel critics keep a page at about 30–45 minutes |
