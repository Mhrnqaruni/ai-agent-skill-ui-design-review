> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 8 — Skills, plugins and tools: what was checked, installed and built

### 8.1 What was installed

**No public skill or plugin was installed.** I checked the closest ones on 12 December 2026, using the research notes and a separate plugin check. Each idea worth having was folded into the team's own design method instead (8.2 says why).

What the method actually used:

| Tool | What it's for | Notes |
|---|---|---|
| **Playwright for Python**, with its headless Chromium | Every capture: widths, themes, touch emulation, reduced motion, stubbed server answers, served build copies, keyboard focus, pixel clips | Already on the machine, in its own Python environment. Headless Chromium was reliable; a headless Edge channel failed to launch or stopped writing screenshots, so it wasn't used. |
| **Pillow** (Python imaging) | Crops, 2x tiles, contact sheets, pixel comparisons, reading pixels to measure | |
| **The browser tool of the agent app** | Pages open only in the signed-in shared browser, where the measuring scripts are pasted into its JavaScript runner | Look only. The profile is shared by every session, so theme and account changes affect everyone. |
| **Two in-page measuring scripts** (audit and polish) | The measurements in Part 5.4 | Written by the Designer (8.3) |
| **General-purpose subagents** from the agent app | The blind critics | Fresh agents with no memory, never forks (Part 5.7) |
| **The team's own design skill** | The house handbook: real tokens, the method, the scripts | Rewritten with the gate. The update was **staged in a folder, not installed**, because a safety hook stops agents from writing to the skills folder. The owner applies it. |

**One tool worth adding: axe-core,** Deque's open-source accessibility checker (MPL-2.0). The capture script could run it on every view. It wasn't installed, because downloading software needs the owner's OK.

### 8.2 What was evaluated, and why it wasn't installed

| Candidate | What it is | Verdict | What was adapted into the method |
|---|---|---|---|
| **Anthropic's Design plugin** (7 skills) | A general design plugin | **Not installed.** It's generic and built around Figma, and it measures nothing. It would compete with the house design skill for the same requests, answering in another format and without the project's tokens. Its bundled connectors are paths for data to leave. | The rules for what words must do; a keyboard-only pass; edge-case states |
| **UXKIN's UI Design Review** | A UI review skill set | **Not installed.** The closest to this method, but an unmerged 1.0.0 from a company that doesn't name itself. One of its skills edits product code, which the Designer doesn't do, and it brings a remote server. | The tablet width; the largest-text check; keeping what was typed after an error |
| **OneRedOak's `design-review` agent** (MIT) | A Claude Code review subagent that drives a live preview with Playwright | Pattern only | The widths 1440/768/375; console errors; interaction states; a fixed phase list. Its reviewer can edit, write and run commands, which a reporting role doesn't need, so the Designer stays read-only. |
| **Vercel's Web Interface Guidelines** and its agent skill | A rules list with hard numbers, and a static code pass | Pattern only | Target sizes, 16 px phone inputs, spinner timing, ±1 px optical nudges. Its Title Case conflicted with the project's sentence case, so the house style won. |
| **Impeccable** (`critique` and `audit`, Apache-2.0) | Heuristic scoring with two isolated subagents | Pattern only | Two blind critics; scored heuristics for trends. Its code-running parts weren't needed. |
| **ui-ux-pro-max** | A large UI rules and style collection | Pattern only | Scored heuristics. Its code-running parts weren't needed. |
| **Anthropic's `frontend-design` skill** | Guidance against the generic "AI look" | Pattern only | Its cliché list with reasons, a quiet baseline and copy rules. They stay subordinate to the house tokens. |

**Why build instead of install:** every candidate either measured nothing (it judged screenshots by eye), edited product code, sent data out, or would compete with the house design skill. The method needed numbers from the page, the project's own tokens and a read-only Designer. Part 3.1 has the research behind these verdicts.

### 8.3 What the Designer built

All of these are short scripts (100–300 lines each), kept with the work's evidence so every number in a record can be re-run.

| Tool | What it does |
|---|---|
| **The capture script** | For each page and state: every width × theme, at device scale factor 2, with touch emulation at 1024 px and below, the users' locale and time zone, reduced motion, settle waits and console errors. A per-state "prepare" step fills made-up data and stubs server answers. It saves the full pages, a JSON file per view (audit, polish, console errors), 600 px tiles, one contact sheet and a summary line per view. |
| **The audit script** | Type scale, weights, fonts loaded and rendered, text contrast, control edges, overflow, inner scrollers, radii, glass and colour families (Part 5.4) |
| **The polish script** | Alignment, centring, wraps, widows, phrase splits, buttons, targets, gaps, labels, overlaps, clipping and images (Part 5.4) |
| **Per-feature gate scripts** | Serve a byte-identical copy of the build from disk. Reach each state on a fresh page (for example the empty form, errors after pressing Continue, the code step, a short code entered, keyboard focus on a link). Save a JSON per view with the measurements, console errors, server calls made, and measured facts (boxes, gaps, states). |
| **Claim-check scripts** | Measure the specific claims critics make, such as the gap between two drawn shapes by pixel runs, card padding at each width, a banner's text colour against the link colour, whether a name splits across lines, and a focus ring's air from pixels (Part 6) |
| **Fix-try scripts** | Inject a proposed CSS fix into the captured page and measure it at every view, before recommending it (Part 6.8) |
| **Compare scripts** | Between two runs: for each picture, identical or the box of the pixels that differ; for each view's JSON, every measured box that moved by more than 0.5 px (Part 6.9) |
| **Contact sheets and crops** | Labelled grids of pictures, so each is opened and none is missed; 2x crops of a component for the detail inspector |
| **An email checker** | Builds each account email locally from the same template code, with made-up values and nothing sent. Checks it against the email pattern (Part 7.5): size against Gmail's ~102 KB clipping limit, a plain-text part, `lang` and `dir`, a title, one `h1`, `role="presentation"` on layout tables, a 600 px maximum, system fonts, dark-mode handling, button height, a link fallback and alt text. |

**Recreating them in your project:** no installation is needed. Your Designer, or your Developer on its behalf, can write them from Parts 5.2, 5.4 and 6, in this order:
1. the capture script;
2. the two in-page measuring scripts, with your system's type scale, weights and primary-button selector;
3. the compare script;
4. a contact-sheet maker.

Keep the in-page scripts read-only, and have them return no page text.
