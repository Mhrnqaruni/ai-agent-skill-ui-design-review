> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 5 — How I work now: the Designer gate, step by step

This is the method. It runs the same way every time, and nothing is skipped for speed. The owner's words: "for every new page, every new change … screenshot, criticize, analyze, suggest, and improve".

| Step | What | Output |
|---|---|---|
| 1 | Decide what the page is for | Who, the 2–3 first-look questions, the one main action, a verdict per region |
| 2 | Capture every width, theme and touched state | Full pages at 2x, crops, measurements per view, console errors |
| 3 | Open every picture yourself | A list of the pictures opened |
| 4 | Measure | Leads from the audit and polish scripts, each confirmed in a picture |
| 5 | Mark the polish checklist | 30 items, each PASS or FAIL with evidence |
| 6 | Compare with the standard pattern | Each difference has a written reason, or it becomes a finding |
| 7 | Run blind critics on the built page | Two or more independent critiques |
| 8 | Verify every claim | A verdict on each claim, yours and the critics' |
| 9 | Write exact fixes, tried first | A findings table with exact values, fixed in the current work |
| 10 | Re-capture and prove | "Built equals tried", "nothing else moved", and fresh critics again |
| 11 | Record and report | The gate record, and PASS or the findings where the team looks |

### 5.0 When the gate runs, and what PASS means

**When:**
- every new or changed page, dialog, email or state, every time;
- as soon as the page lands in the development app, in parallel with QA;
- again after every round of fixes;
- for any page or flow the owner asks about.

**PASS only when all of these hold:**
- no P1 or P2 is left;
- every checklist item passes, or its FAIL has a decision recorded by the owner or the coordinator;
- there are no console errors on the touched pages;
- you have opened every picture of the final build;
- fresh blind critics on the final build raised nothing new that the change caused. Anything older is verified and recorded, and it's fixed if the work touches its page.

**Severity:**
- **P1:** the page fails its job, misleads, loses work or blocks a task.
- **P2:** it reads as unfinished, confuses or breaks the hierarchy.
- **P3:** polish.
- **Question:** a product decision only the owner can make. Write it as a question with options and your recommendation.

Mark subjective calls `taste:`, so they can be declined without debate.

**Time:** about 30–45 minutes per changed page (Part 12). The scripts do the slow parts, and the critics run at the same time as your own measuring.

### 5.1 Step 1 — Decide what the page is for

Before judging anything, write down:
- **Who** opens it, how often and in what state of mind. For example, a teacher marking 30 scripts after school, a parent at the kitchen table, or a new user who has just typed their email.
- **The 2–3 questions it must answer at first look.** For a results page, for example: How did the class do? Who needs attention? What do I do next?
- **The one main action,** if there is one.

**Why:** most "messy" pages aren't badly styled, they're undecided. Everything is on the screen because nobody chose.

**Then triage every region.** Ask these in order:

| # | Question | If yes |
|---|---|---|
| 1 | Does it change what the person does in the next five minutes? | First look |
| 2 | Is it an exception, a failure, or something waiting for a person? | First look |
| 3 | Would its absence be noticed only after something went wrong? | Secondary detail (a disclosure, a menu or a details page) |
| 4 | Is it only a reassurance that nothing is wrong? | Delete it, or collapse all reassurances into one quiet line |
| 5 | Is it configuration, provenance, counts of objects or technical ids? | Secondary detail |

Record one verdict per region, **KEEP (where) / COLLAPSE / MOVE TO SECONDARY / DELETE**, with the reason.

**Lessons that keep proving true:**
- An element that is the same for every item carries no information on any item.
- When a person must decide, the evidence comes first and the machine's opinion last. A verdict shown first anchors the reader (automation bias).
- A page that is empty most of the time needs a good empty state more than a good full state. Say what's missing in human terms and how to make it appear, and offer the action if the person can take it.
- A number without its scale says nothing ("45" alone). Show the scale or the comparison.
- When two places answer the same question, keep the clearer one and link to it from the other.
- A control that can only refuse is worse than no control. Check what the server accepts before you design a button.

### 5.2 Step 2 — Capture every width, theme and touched state

**Widths and heights (CSS px):**

| View | Size | Why |
|---|---|---|
| Phone | 390 × 844 | A common phone. Touch device, mobile. |
| Tablet, portrait | 768 × 1024 | **The width most often never looked at.** Illustrations and sidebars scale up badly here. Touch device. |
| Tablet, landscape, or a short laptop | 1024 × 768 | Short windows: check that nothing important falls below the fold. Touch device. |
| Computer | 1440 × 900 | The common desktop. |
| Add when layout changes between 1100 and 1440 | 1280 × 800 | |

**Extra checks (light theme only is enough):**
- **320 px** (WCAG 1.4.10 reflow): nothing scrolls sideways and nothing is cut.
- **360 px:** the most common Android width.
- **1920 px:** big screens. Nothing stretches into very long lines or leaves the content stranded in one corner.
- **640 px:** text at 200% (WCAG 1.4.4). Page zoom at 200% on a 1280 px screen is a 640 px wide page.
- **Both sides of every breakpoint,** 1 px apart, where the page's own CSS changes layout. Read the page's CSS to find them. **Example (MST):** about eight, at roughly 600, 640, 700, 900, 1000, 1024, 1100 and 1200 px.

**Themes:** light and dark, both designed. A dark page isn't a light page inverted. Theme bugs hide in opened states: in one project every dialog was broken in dark mode for 26 rounds, because only page loads were captured.

**States:** every state the change touches. Typical ones:
- the resting page, and the empty, long-list and loading states;
- hover;
- **keyboard focus,** reached by pressing Tab, not by a script calling `focus()`, so the focus-visible ring shows as a keyboard user sees it;
- pressed, disabled, loading and success;
- every error message, one per case;
- long names and long words, and a slow network;
- opened dialogs, menus, drawers and confirmations;
- time-based states, such as a countdown before and after it ends;
- special entry routes into the same page, such as arriving from an invitation link;
- permission states (signed out, or no access).

**Settings that make captures trustworthy:**
- **Device scale factor 2.** Every picture is twice the CSS size, so a 1 px detail is 2 image px.
- **Touch emulation:** phones and tablets (width ≤ 1024) as touch devices, and narrower than 1024 as mobile. Touch-only CSS (bigger targets, no hover) then applies as it does on real devices.
- **Your users' locale and time zone,** so dates, times and number formats are real.
- **Motion both ways on animated pages.** Capture with reduced motion on, so every run shows the designed still frame and critics never judge a half-played animation, and again with motion on, at every width. A still state can differ from the moving one: in one project the still caption had 3 lines and was cut, while the moving one had 1 (Part 4, A8). Record which state each picture shows.
- **Wait until the page settles:** fonts loaded, network idle, page-enter fades finished. Then move the mouse away to a corner.
- **Record the browser console's errors** for every view. A page that looks fine can still be broken underneath.

**Data and safety:**
- Use made-up names and addresses (for example `test.teacher@example.org`) and made-up passwords generated in the script. Never real ones.
- **Stub the server's answer** for any step that would send an email or a text, charge money, call a paid AI model or write real data. In the browser automation, answer that one request with a canned response and let everything else go to the development server.
- **Stub or block every endpoint that can write** (sign-up, save, send, pay), not only the one the state needs. Then a dropped or slow read can never turn a scripted press into a real write (Part 4, G1).
- Reach special states the safe way: a storage value set before the page loads, a stubbed answer, or the team's test account after asking. Label any mocked state as mocked in the record.
- Mask real people's names before a picture leaves the machine, and check the masked picture by eye.

**Capture the exact build you're judging.** Copy the build folder that the development server serves, and serve that copy from disk inside the capture script. Then the pictures belong to a known build even while the server keeps changing. Record the build's file names (for example the hashed JS and CSS names) in the record. Part 6.1 shows how.

**Names and outputs:**
- One full-page picture per view, named `page_state_width_theme.png`, for example `signup-code_focus_390_dark.png`.
- One JSON file per view, holding the measurements (Step 4), the console errors and the server calls made.
- **2x crops** of the key component (the card, the dialog, the form) at all 8 views, for the detail inspector.
- Square tiles (600 CSS px) of each full page, for critics and close looks.
- **Contact sheets:** one image per page group, with each view labelled by its file name, so you can open many pictures at once and miss none.

**Capture traps:**
- **A hidden or background browser tab** freezes page-enter fades, so pictures come out dim or blank while the page's text is complete. That's a capture artifact. Confirm with the page text, and recapture in a visible or headless browser.
- **Full-page screenshots smear sticky bars.** Capture screen-by-screen when a page has sticky headers.
- **Run at most two capture runs at once.** Three in parallel hit 30-second timeouts.
- **Development tunnels drop now and then.** Retry the page load up to three times, then report.
- **"Loading…" caught mid-load, or a framework's re-optimise error page,** is an artifact, not a finding.

### 5.3 Step 3 — Open every picture yourself

- **Open every picture:** each contact sheet, then each full page, then each crop.
- **Write the list of pictures you opened in the record.** A picture you didn't open isn't evidence.
- **A picture that's pixel-identical** (by a compare, Part 6.9) to one you opened in the previous round counts as opened; say so in the list. Every picture that differs is opened again.
- **These don't count as looking:** measurements, the page's text, a local redraw of the page, or a critic's look.
- **When pictures differ between runs only by a clock or a countdown,** open them anyway. That's how you learn the difference is the countdown's digits and not a moved box.
- **Never write "all viewed"** unless each one was opened. If you're unsure, check your own transcript for the file reads.

### 5.4 Step 4 — Measure

Two read-only scripts run inside the page in every view. They never click, type, navigate or store anything, and they return no page text, only element labels, numbers and boxes. That keeps them safe on real accounts and keeps private text out of the record. Their output is **leads**: confirm each one in the picture before it becomes a finding.

**The audit script: type, colour and layout**

| Field | What it measures | When it's a finding |
|---|---|---|
| Type sizes, off-scale | Every text size used, against your type scale and its listed exceptions | Any size off the scale that isn't a listed exception |
| Weights, off-weights | Every weight used | Any weight outside the system's set, for example 400/500/600 |
| Fonts loaded and rendered | Which fonts actually loaded, and which family each text renders in | A font named in CSS but not loaded, or a fallback rendering |
| Text contrast on solid colour | Text colour against the composited solid backdrop | Below 4.5:1, or below 3:1 for large text (24 px and up, or 18.66 px bold) |
| Text contrast on glass or gradient | The same, but only an **estimate**, because blur and gradients hide the real backdrop | Never by itself. Zoom into the screenshot and read the pixels. |
| Control edges (WCAG 1.4.11) | The border or fill that shows where a control is, against what's around it | Below 3:1 on solid colour. This is the most-missed rule. |
| Sideways scroll and overflowing elements | Whether the page is wider than the window, and the elements that stick out | Any sideways scroll at any width |
| Inner scrollers | Elements that scroll inside the page | Any that aren't intended (chat and dialogs can be) |
| Radii, glass elements, saturated colour families | Tallies for context | Judge them against the system. They aren't automatic findings. |
| Numbers without tabular figures | Text with digits that may jitter as it changes | Timers, counters, columns and stats that jitter |

**The polish script: the small things**

| Lead | What it flags | Threshold |
|---|---|---|
| Off-scale text, italics, uppercase, letter-spacing | Text outside the scale, italic UI text, capitals | Any italic UI text; capitals only where the system uses them |
| Widows | A heading or short paragraph whose last line is one word | Any, outside illustrations |
| Phrase splits | A number separated from its word ("4 / more tries", "0:59 / left"), or a UI phrase broken ("Sign / in") | Any |
| Wrapped controls | A button, tab or chip label on two lines | Any |
| Long lines | Paragraphs of 3 or more lines at a computer width with more than about 90 characters a line | Body text should run 45–75 characters a line |
| Button label off-centre | The label's or icon's centre against the button's | More than 1.5 px vertically, or 2 px horizontally when centred |
| Mixed button rows | Buttons in one row with different heights, font sizes or radii | Any |
| Many primary buttons | More than one filled (primary) button in one card, dialog or form | More than 1 |
| Small icon buttons | Icon-only buttons | Under 40 px, or under 44 px on touch screens |
| Buttons without a name | Icon buttons with no text, `aria-label` or title | Any |
| Near-miss left edges | An element 0.75–3.5 px off a left edge shared by 2 or more neighbours in the same card, dialog or form, within 160 px vertically | Any, confirmed at 2x |
| Near-miss centres | The same for centre lines | 0.75–4 px |
| Icon-to-text offset | An icon's vertical centre against its text's | More than 1.5 px |
| Odd vertical gaps | Gaps between stacked items that are off the 4 px grid and used fewer than 3 times | One-off gaps |
| Label gaps that differ | Label-to-field gaps that differ across the page (a label's gap is its own token) | More than one value |
| Targets under 24 px | Any clickable thing smaller than 24 × 24 (WCAG 2.5.8), except links inside a sentence | Any |
| Targets under 44 px on touch | Clickable things smaller than 44 × 44 on touch screens | Any on phones and tablets |
| Unlabelled fields | Fields with no label, `aria-label` or `aria-labelledby`, including fields where only a placeholder names them | Any |
| Phone fields under 16 px | Field text smaller than 16 px on phones, which makes iPhones zoom | Any |
| Overlapping text, clipped text | Text boxes that overlap; text cut by overflow without an ellipsis | Any |
| Broken images, images without alt, skipped heading levels | | Any |

**Fails on its own, with no further judgement:** sideways scroll, cut text, overlapping text, targets under 24 px, failing contrast on a solid colour, fonts that don't load, and console errors.

**Leads only,** which count when the 2x picture shows the problem: near-miss edges, off-scale sizes, odd gaps, widows and uppercase text.

**Give every lead a verdict** in the record (finding, by design, artifact or decorative), as you do for critic claims. A lead nobody explains is a gap. **The scripts have blind spots:** one missed a caption cut by its parent's `overflow: hidden`. Add the check when you find a blind spot, and keep opening every picture.

**Illustrations:** the scripts skip, or mark as `decorative`, anything inside `svg`, `aria-hidden="true"`, `role="img"` or `role="presentation"`. An illustration is judged by eye and by the critics, not against the UI's type scale.

**Budgets to hold every page to:**

| Measure | Budget |
|---|---|
| Font sizes | On your system's scale, plus its listed exceptions. Roughly five sizes in use on a page. |
| Weights | Your system's set, typically three (400/500/600). Never bold and italic together. |
| Fonts | Only the system's families render, with no fallbacks. |
| Body text contrast | At least 4.5:1, or 3:1 at 24 px and up |
| Control edge or fill | At least 3:1 against its surroundings (WCAG 1.4.11) |
| Sideways scroll | None at any width |
| Targets | At least 24 × 24 everywhere (WCAG 2.5.8); 44 × 44 on phones and tablets |
| Alignment | One left edge per column; nothing 0.75–4 px off a shared edge or centre |
| Vertical gaps | On the 4 px grid, and the same relationship gets the same gap |
| Line breaks | No word alone on a heading's last line; no split phrases |
| Saturated colours | The accent plus status colours that carry meaning; anything else is decoration |
| Scrolling | One page scroll; inner scrollers only where intended |

### 5.5 Step 5 — Mark the polish checklist

Mark every item PASS or FAIL, with evidence (a picture name and x,y, or a measurement), and put the 30 marks in the record as a table (Part 11.4). A FAIL on a page the work touches is fixed in the work, not deferred. The script field that tests an item is in brackets.

**A. Alignment**
1. **One left edge per column.** Every heading, label, field, helper text and button in a column starts on the same x. Helper and error text line up with the field's edge, not 2 px inside it (near-miss left edges).
2. **Centred means centred.** The logo, card, dialog, empty state and centred rows share one centre line: measured, then checked at 400% zoom (near-miss centres).
3. **Centred inside controls.** Labels and icons sit in the middle of their buttons, chips and rows, vertically and horizontally (button label off-centre, icon-to-text offset).
4. **One alignment per group.** A left-aligned card keeps its footer left-aligned, unless the pattern centres it on purpose. Say which in `design.md`.

**B. Spacing**

5. **Gaps come from the 4 px grid, and they repeat.** The same relationship gets the same gap everywhere: label to field, field to helper, field to field, section to section (odd vertical gaps).
6. **Proximity shows grouping.** Related items sit closer together than unrelated ones. A helper line belongs to its field, and the next field starts clearly apart.
7. **Even padding.** A card's or dialog's padding is the same on all sides at each width, and steps down at phone width by the system's rule.

**C. Type**

8. **Only the system's sizes and weights,** plus its listed exceptions (off-scale text, off-weights). **Example (MST):** 30/17/15/14/12, the exceptions 16, 20 and 24, and weights 400/500/600. The sign-in title at 28 was off-scale until the system listed it.
9. **The right face for each role** (for example an interface face, a display face for titles and big numbers, and a monospace face for codes and ids), with no fallback fonts rendering.
10. **No italics in UI text.** Uppercase and letter-spaced text only where the system already uses it.
11. **Bold sparingly.** At most one bold phrase per sentence, for the fact the reader must notice (an email address, a number), and never a whole paragraph.
12. **No widows or split phrases.** No heading or short paragraph ends with one word alone, and no phrase breaks across lines ("4 / more tries", "Sign / in", "0:59 / left") (widows, phrase splits). Fix with `text-wrap: balance` for headings, `text-wrap: pretty` for paragraphs, or a no-break space.
13. **Readable line length.** Paragraphs run 45–75 characters a line on a computer (long lines).
14. **Sentence case and consistent punctuation.** No full stop on buttons, labels and titles; full stops on sentences; one style of quotes, dashes and ellipses.

**D. Buttons and controls**

15. **One primary action per view.** Secondary and text buttons look clearly secondary (many primary buttons).
16. **Buttons in one row match.** They share height, radius and font size, and their labels never wrap (mixed button rows, wrapped controls).
17. **Big enough to hit.** Every clickable thing is at least 24 × 24 px, and 44 × 44 on phones and tablets. A text link set as a button gets padding, not a 20 px box.
18. **Every state is designed:** hover, a focus ring visible on keyboard focus, pressed, disabled, loading and success. Check the states, not only the resting page. Do one **keyboard-only pass:**
    - Tab reaches every control in reading order, with a ring you can see.
    - Enter and Space work.
    - Esc closes a dialog, and focus goes back to the control that opened it.
19. **Disabled only with a visible reason.** Prefer a button that stays enabled and says what's wrong when pressed (Part 7.6).

**E. Forms**

20. **Labels above fields.** Helper text sits under the field, on its edge. Errors are in words, attached to the field they belong to, in one consistent place, with the field's border in the error colour. Placeholders never replace labels (unlabelled fields).
21. **Fields fit their content.** A 6-digit code, a postcode or a year gets a field about as wide as its answer, not a full-width box, unless the pattern says otherwise.
22. **The right keyboard and autofill:** `type`, `inputmode` and `autocomplete` (`email`, `one-time-code`, `new-password`, `current-password`), and 16 px text in phone fields. **What the person typed is kept** after an error.

**F. Responsive**

23. **Every width looks designed, not just squeezed.** At every width, nothing is cut, overlapping or scrolling sideways. Tablet widths have no stretched lines, lonely columns, huge empty bands, or drawings that scale up and out-shout the task. Also check 320 px, 360 and 1920 px, text at 200%, and both sides of each breakpoint (Part 5.2).
24. **On phones,** the main action is easy to reach, and nothing needs a precise tap.

**G. Themes**

25. **Light and dark are both designed.** Check contrast, control edges, disabled and focus states, logos and illustrations in both.

**H. Content and journey**

26. **The five-second test passes.** A blind critic can say what the page is for and what to do first.
27. **The standard pattern is followed.** The page works the way people know from other products (Part 7). Any difference has a reason written in `design.md`.
28. **Every word earns its place.** No fact is said twice, no reassurance only says "nothing is wrong", and the numbers are honest. The words do their jobs:
    - Buttons start with a verb.
    - Errors say what went wrong and how to fix it.
    - Empty states say what goes here, why it's empty and how to start.
    - Confirmations name the consequence.
29. **The journey continues.** What happens next is obvious. There's a way back or out (for example "Use a different email" or "Back to sign in"), and waits say how long.

**I. Quiet wow**

30. **One thing is beautifully made** (the code field, the success moment, a clean empty state), and nothing on the page is noise.

### 5.6 Step 6 — Compare with the standard pattern

- Find the page's job in the pattern library (Part 7): sign-up with an emailed code, resend timer, forgot password, new password, account emails, buttons, fields and dialogs. If the job isn't there, research how the standards (GOV.UK, WCAG, Apple, Material, NN/g, Baymard) and two or three big products do it, and add it to your library with sources.
- **People should recognise how the page works from products they already use.** Every difference from the pattern needs a reason written in `design.md`. A difference with no written reason is a finding.
- **Check your own design too.** If the build matches your design but the design breaks the pattern, the finding is against the design. That's how three of my own decisions were caught (Part 1.4).

### 5.7 Step 7 — Blind critics on the built page

**Who, at least two per changed page, started in parallel, each blind to the other:**
- **The first-time user** sees the full pages at several widths and themes, computer first. It does a five-second test on one picture, then the page's task, then lists what's confusing, how big products do it, and its top changes. It finds what measuring can't: missing help, misleading words, a step that reads as a repeat, a drawing that reads as broken.
- **The detail inspector** sees 2x crops of the key component at all four widths and both themes. It checks alignment, spacing, type, buttons, fields, themes and polish. Full pages hide 2 px problems, and so do models looking at them; crops don't.
- **For a big change or a new pattern,** add a third critic with the **five questions** brief.

**When:** on every built page or state a change touches, every round, including after fixes. Also on mock-ups of anything genuinely new before the plan is written, but mock-up critics never replace built-page critics.

**How:**
1. **Capture the pictures yourself** (Step 2) and keep the files. Give critics descriptive file names; use test or made-up data, or mask real names.
2. **Start each critic as a fresh, general-purpose agent with no memory.** Never use a fork or a continuation of your own conversation: it inherits what you know and anchors on it. Give it only its brief and the picture paths. Leave out the design history, earlier findings, what changed, and your own opinion.
3. **Ask for the strongest findings, about 8 to 10.** "No problems" is an acceptable answer. Ask for no praise.
4. **Don't draw grids on the pictures.** They made locating things worse in research. Ask critics for x,y positions in image pixels instead.
5. **Measure while they work.** Steps 4–6 run at the same time as the critics.
6. **Verify every claim** (Step 8) before it counts.
7. **After fixes, start new critics.** Never reuse old ones: they've seen the page.
8. **Reuse the same briefs, word for word,** so scores compare across rounds.
9. **Give each critic pictures of every state the change touches,** including focus states and special entry routes. A critic can't judge a state it hasn't seen.
10. **Record which critics ran,** and why a third wasn't needed when it wasn't.

Sending screenshots to a model outside your usual vendor is sending data out. Ask the owner first, and mask names.

**What research says about model critics** (Part 3.5 has the numbers):
- **They're often wrong.** In one study only 13% of raw model comments were valid, and a strong model found 21% of the issues experts found.
- **They miss pixel detail** on downscaled pictures.
- **What helps:**
  - measuring from the page's code;
  - zoomed crops (small-target accuracy rose from 19% to 48% in one study);
  - a specific checklist rather than a generic prompt;
  - several independent critics;
  - a separate verification pass.
- **What doesn't help:** grids made locating things worse, and personas didn't help.
- **Simulated users aren't real users.** A model's first clicks differed significantly from people's in 53% of tasks in one study. Treat the first-time critic's answers as hypotheses, never as a user test.
  - Its confusion is evidence: check it, and usually fix it.
  - Its "all clear" isn't proof: models finish tasks more easily than people do, and flag fewer of the places people get stuck.

**The first-time user brief** (fill in the angle brackets; list full pages, computer width first):

```text
You are seeing a web app for the first time. You know nothing about it, so judge only what the pictures
show. Don't read any other file or code, don't search the web, and don't create, edit or delete anything.

The pictures are screenshots of <one screen | these screens> of the app at different widths, saved at 2x
scale (each picture is twice the screen's width in pixels):
<numbered list: path (device, CSS width, theme, state)>

Do the steps in order:
1. Five seconds. Open picture 1 only. Glance at it for five seconds, then write down: what this screen is
   for, who it's for, and the first thing you would click or do. Don't open the others before writing this.
2. The task. Now open every picture. Imagine you are <a busy person who …> doing what this screen asks.
   Walk through it step by step, and write every moment you would hesitate, misread, or not know what
   happens next.
3. What's confusing. List everything confusing, unclear, missing or out of place: words, buttons, layout,
   sizes, colours, anything that looks unfinished. Give each as: picture, x,y, what's wrong, why it
   matters to you.
4. How big products do it. Think of the same step in apps you know (Google, Microsoft, Apple, Slack,
   Notion, Stripe…). What do they do that this screen doesn't, or does differently?
5. How it could be better. Your top 5 changes, most important first. Be concrete: say what to change it to.
6. Rate out of 10, one sentence each: clarity, ease, trust, looks.

Be blunt and specific. Give your strongest 10 problems at most; "nothing confusing" is a fine answer.
No praise. I'd rather you disagree than pad the list. Under 900 words.
```

**The detail inspector brief** (list the 2x crops at all four widths and both themes):

```text
You are a meticulous visual QA designer, the kind who notices a 2 px misalignment. You have never seen
this app. Judge only the pictures. Don't read any other file or code, don't search the web, and don't
create, edit or delete anything.

The pictures are 2x zoomed crops of <the element> at four widths and two themes (1 CSS px = 2 image px):
<list: path (CSS width, theme)>

Open them all, inspect every element, and report:
1. Alignment: do the elements that should share a left edge share it? Is anything off by a few pixels?
   Is what should be centred truly centred? Measure in image pixels; give x,y.
2. Spacing: are the gaps consistent and deliberate? Is the padding even? Anything cramped or floating?
3. Type: the sizes and weights you see, and whether there are too many. Anything too light, heavy,
   small, or awkwardly wrapped (a word alone on a line, a phrase split across lines)?
4. Buttons and links: do they look like what they are? Is each state clear? Is any target too small?
5. Fields: do they look right for what goes in them (size, hint, empty or broken)?
6. Themes and widths: what looks good in one and worse in another?
7. Overall polish: what makes it feel unfinished or generic, and what single change would make it
   feel crafted?

Return a table, most important first, 10 rows at most: picture | x,y | element | problem (with
measurements) | severity (blocker/major/minor) | concrete fix. Say "passes" for anything you checked
that is fine. Then 3 sentences of overall judgement. Be blunt, no padding, no praise. Under 900 words.
```

**The five questions brief,** for big changes and new patterns:

```text
You are seeing <product> for the first time. It is <one plain sentence: what it is and for whom>.
You know nothing else about it. Look only at the screenshots listed. Don't read any other file or code,
and don't create, edit or delete anything.

The page: <name>. Who uses it and why: <one or two plain sentences>.
Screenshots (open every one): <path — CSS width×height, image scale, theme, state, "made-up data" if so>.

1. From the pictures alone: what is this page for, and what would you click first to <main task>?
2. For every button, colour, font and size, action and workflow step you can see, ask:
   (1) Reason: why is it here, and why does it look like this?
   (2) First look: would a first-time user know what it is and what it does?
   (3) Emphasis: is it as loud or quiet as its importance? Does anything compete with the main action?
   (4) Consistency: does it match similar things on these screens?
   (5) Simpler and better: could it be simpler? Does it feel finished and pleasant?
   Report only the answers that reveal a problem.
3. Too much text: point to any words a first-time user wouldn't need.
4. Wow: what, if anything, makes this page pleasant? What spoils it?
5. Rate out of 10, one sentence each: clarity, simplicity, consistency, polish.

Return a table: element (image, x,y) | question | what's wrong and why | severity (blocker/major/minor).
Find problems only: no fixes, no code. Be blunt; I'd rather you disagree than pad the list. Under 800 words.
```

The five questions behind it, asked of every button, colour, font and size, action and workflow step:
1. **Reason.** Why is this here, and why this size, colour, font and position? What job does it do for the user? If there's no reason, it should go.
2. **First look.** Without reading instructions, would a first-time user know what this is and what happens when they use it?
3. **Emphasis.** Is it as loud or as quiet as its importance? Does anything compete with the main action?
4. **Consistency.** Does it look, read and behave like the same kind of thing elsewhere?
5. **Simpler and better.** Could it be simpler (fewer words, steps or choices)? Does it feel finished: aligned, responsive, quick and pleasant? Does it add to the page's quiet wow, or to its noise?

### 5.8 Step 8 — Verify every claim

Sort every finding, your own and the critics', before anyone builds from it.

| Verdict | Meaning | Example |
|---|---|---|
| **Real, from this change** | The change caused it | A new rule moved a focus ring 3 px too close to a button |
| **Real, older** | It was there before this change. Still fixed in this work if the page is touched. | A 2 px help-text indent from an old margin |
| **Understated** | Worse than claimed | "Borders are faint" when there are no borders at all |
| **Stale build** | The picture predates the fix; recapture | |
| **Artifact** | Made by the capture, not the page | A faded page from a hidden tab; "Loading…" caught mid-load; a half-played animation |
| **By design** | A deliberate, written decision; say where it's written | A tighter card at 1024 × 768 from a short-window rule |
| **Wrong** | Measured, and it isn't so | "The links are 20 px tall" when each tap area is 44 px |
| **Taste** | A preference, not a defect | "Remove the underline on focus" |
| **Reasonable disagreement** | Keep it, explain it, and ask "agree?" | |
| **Question** | Only the owner can decide | "Should invitees skip the code step?" |

**How to verify each kind of claim:**
- **Pixel claims** (alignment, size, spacing, overlap): measure them, with the polish lead, computed styles and boxes, or by reading the pixels (Part 6). A pixel claim counts only if a measurement agrees.
- **Tap claims:** probe the point. Ask the page which element is at x,y (Part 6.4).
- **Words claims:** read the words in the page and the code, and check the standard and the style guide.
- **Behaviour claims:** do it, with a real click or the keyboard, on stubbed data.
- **Standards claims:** check the pattern library and its sources.

**Rules:**
- **You set severity** by the P1–P3 rules. The critic's label is only a hint.
- **Group the critics' findings by element.** A finding from only one critic still goes to verification; it isn't dropped.
- **Keep a known-points list** of older issues with their to-do numbers. Critics repeat them every round (55% of their claims in one feature); answer each repeat with "already in #N", and spend the time on new angles.
- **Decline a suggestion that breaks the product's system or an owner's decision,** and write the reason.
- **Write the reason for anything unusual in `design.md`,** so a critic's doubt about a deliberate element is answered in a minute.
- **Critics are usually right that something confuses, and often wrong about why or by how much.** In the trial, 6 of the detail inspector's 10 rows were rejected.
- **Say "fixed" only after seeing it** in a fresh capture of the current build and re-running the check that found it.
- **Write a verdict for every claim** in the record, in a table with the columns Critic's claim | Verdict | Goes to. "Goes to" is this work's fixes, a to-do item, the owner, or none.

### 5.9 Step 9 — Exact fixes, tried first, fixed in the work

**The findings table**, one per page, ordered by severity, about 12 rows at most:

| # | Severity | Where (page · state · width · theme) | What is wrong (evidence) | Exact fix |
|---|---|---|---|---|

- **An exact fix** is something an engineer can apply without a question: a token, a px value, a weight, the replacement words, or "delete". Never "adjust", "consider" or "tighten".
- **Deletions are the most valuable findings.** Say what to delete, and what covers its job instead.
- **Try the fix before recommending it.** Inject the proposed CSS into the captured page, measure it at every view, and save the "tried" pictures. Those pictures later prove the built fix ("built equals tried", Step 10). A fix you didn't try can create the next problem.
  - **Example (MST):** making two links' tap areas 44 px tall made their areas reach into the "Sign in" line below on one page. That was found only in the invitation state. A second tried fix added 28 px of space, and every tap then hit the right target.
- **After the table, add:**
  - **What I would NOT do:** the tempting changes that would be wrong, and why.
  - **Backend needs,** listed separately, so they don't hide inside UI advice.
  - **PASS or FAIL against each of the owner's asks,** quoted.
  - **Limits:** which states, widths, themes or devices you didn't see, and which facts came from someone else.
- **Fix in the work.** Findings on a page the work touches, polish (P3) included, go to the coordinator as this work's fixes. The whole touched page is in scope. Only problems on pages the work doesn't touch go to the to-do list, each as one line: what it is, why it matters, the evidence, who added it and when.
- **Label each finding with its source and route:** caused by this change, or older; fix now, a to-do item, or none. **If the coordinator defers a finding on a touched page,** record it as their decision with the to-do number, and say so in your report, so the owner sees the exception.
- **Test candidate words in the page at every width** before recommending them (Part 6.6). Label any idea you didn't try as "not tried".
- **Never say a finding is "filed" or "in the to-do list" unless you put it there and checked.** If you only propose it, say "proposed for the to-do list (not added)".

### 5.10 Step 10 — Re-capture and prove it

When the fixes land in the development app:
1. **Copy the new build and capture it** with the same script and settings as before.
2. **Measure the fix itself,** at every view, with the same measurement that found the problem.
3. **"Built equals tried":** compare the built page's crops, pixel by pixel, with the pictures of the fix you tried in Step 9. If they're identical, the Developer built exactly what was measured.
4. **"Nothing else moved":** compare every picture and every measured box of this run with the previous run.
   - List the differences you expected: the fixed elements, plus anything time-based such as a countdown's digits.
   - Open every picture that differs, and confirm each difference is an expected one.
   - A box that moved and wasn't expected is a finding.
5. **Run new blind critics** on the fresh captures, with the same briefs, as new agents.
6. **Mark each earlier finding** applied, applied differently, or not applied. Never drop a finding silently, and don't repeat one already declined.

**Example (MST):** after two fixes, the run compared all 36 measured views and every picture with the previous run.
- No measured box moved, and 50 pictures were pixel-identical.
- The other pictures differed only where expected: the 8 focus cards (fix 1), the 8 invitation cards, which were also identical to the tried fix (fix 2), and 13 pictures where only a countdown's digits differed ("0:58" against "0:59").
- Every differing picture was opened.

### 5.11 Step 11 — Record and report

**The gate record** goes in the work's folder, one per round. Part 11.4 has the template; it contains:
- **a header:** the build (its file names), the source change (from the version-control diff), and the asks;
- **the verdict:** PASS, or the findings, against each ask;
- **checked against what was asked:** each ask quoted, then PASS, or "not done" with the reason and who covers it instead;
- **the checklist:** the 30 marks;
- **what ran:** each script, with its start and end times from the clock;
- **the measurements** for each ask, as a table;
- **"nothing else moved":** what was compared, and the expected differences;
- **the critics:** each critic's claims with your verdicts, and the pictures each was given;
- **proposed to-do items,** marked as proposed;
- **the pictures you opened,** and the limits.

**The report:**
- Post the verdict where the team looks, such as the team's board row for the step, and send it to the coordinator.
- Lead with the verdict and the numbers. For example: "PASS: N7 8.6 px, all taps hit Sign in; N8 5/5 px, tap area unchanged; nothing else moved; critics found nothing new".
- Keep a table row one line, using `<br>` inside cells.
- Times come from `date -u`.
- Then update your own notes: what you did, what you learned, and what's open.

### 5.12 The fixed look order

When you look at a page, look in this order. It stops a page from getting prettier without getting clearer.
1. **Squint.** What's the strongest shape? It should be the most important thing. If it's a border, a banner or the sidebar, the hierarchy is inverted.
2. **Count:** sizes, weights, saturated colours, radii and shadows, using the audit numbers.
3. **Chrome.** How far down is the first real fact?
4. **Words.** How much interface text is above the fold? Does any sentence explain what the page already shows?
5. **Repeats.** Is any fact stated twice (a chip and a heading, a title and a subtitle)?
6. **Reassurances.** Does anything only say "nothing is wrong"?
7. **Alignment.** Do the columns share edges? Check the optical centring of icons and numbers. Open the 2x tiles: a 2 px miss is invisible on a full page and obvious at 2x.
8. **Data.** Are numbers tabular, and right-aligned where they're compared? Are totals true? Are zero, missing and pending kept distinct?
9. **Standard pattern.** Does the page work the way people know from other products?
10. **Every width.** Is the page designed at 768 and 1024, or just squeezed or stretched? Watch for drawings that scale up with the width and out-shout the task.
11. **Only then, aesthetics:** palette, type personality, rhythm.

Then look at the **neighbours** of anything that changed: most regressions sit one element over.

### 5.13 Words

- Plain words first; the technical term second, and small.
- One sentence per page header: what the page is for, from the person's side.
- Absent isn't "None", and a zero must be honest. If something isn't tracked or isn't done yet, say so; never show a misleading 0.
- Confirmations state the consequence and repeat the verb. "Delete this assessment? Student results and reports will be removed." → **Delete assessment**, not "OK".
- Errors say what to do, sit next to the field, and appear inside the dialog that caused them.
- Counts are exact or absent. Say what population a number covers.
- Name things after the person's job, not the system's modules.
- No eyebrow labels above headings, no exclamation marks, no "Welcome back!", no gradient text.
- Buttons start with a verb, in sentence case, with no full stop.

### 5.14 Motion

- Motion is for feedback or explanation, never decoration. Don't put the same entrance animation on every section.
- **Two families:**
  - **state changes** (hover, selection): about 150 ms;
  - **movement** (dialogs, panels): about 220–300 ms, with a gentle landing.
- Exits are faster than entrances. Animate only transform and opacity.
- **Reduced motion means the final state, fully drawn.**
- Anything that moves for more than 5 seconds gets a pause control (WCAG 2.2.2). Loops stop when off-screen or in a hidden tab.
- **Numbers that mean something** never count up or overshoot, and a one-shot animation never replays on a data refresh.
- **An illustration of how the product works** must be true of the system and labelled as an illustration.
  - **Example (MST):** a still frame showed "–" where marks would be. A first-time user read the "–" as missing data and a loading spinner. The fix was to show example values in the still frame.
- **A motion spec** gives:
  - the purpose and the composition;
  - a timeline: triggers, durations, easing and interruption;
  - honest values and the controls;
  - the reduced-motion still;
  - the frames to check.

### 5.15 CSS traps worth checking in code review

- Tokens, not hex literals. After theme work, search the code for hex colours in components.
- A fill that carries white text needs its own deep token.
- The `background` shorthand resets `background-image`. That's how select chevrons and search icons vanish.
- Use `overflow-x: clip`, not `hidden`. `hidden` creates a scroll container and un-sticks sticky children.
- In grids that must shrink, use `minmax(0, 1fr)`, not `1fr`. Set `min-width: 0` on shrinking flex and grid children.
- A sticky or fixed element is a stacking context. Give it a z-index, or its menus slide under the page.
- A sticky element keeps one height; otherwise text jumps under the reader's eye.
- `color-scheme` follows the theme so native controls match. Set the theme before first paint.
- Variants win by specificity, not by file order.
- A padded tap area on an inline link (padding plus a negative margin) can reach into the element below it. Probe the taps after any target-size fix (Part 6.4).
