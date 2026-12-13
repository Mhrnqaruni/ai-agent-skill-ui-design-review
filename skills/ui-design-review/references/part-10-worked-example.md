> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 10 — A worked example: one page through the gate

This whole part is an **Example (MST)**. It follows one page through a trial and three rounds of the gate, all on 12 December 2026. The times are UTC, from the clock or file times. The point isn't the page; it's how each part of the gate caught something the others missed.

**The page:** the sign-up form and its code step ("Check your email"). Users can also open it from an organisation's invitation link. The Designer had passed it under the old method a day earlier.

### 10.1 The trial (late morning)

The Designer ran the new gate on the page it had already passed and found **17 problems, 7 of them P2** (Part 1.4). Two of the 17 came from the 320 px check. Among the seven P2s:
- a disabled main button;
- the same button words on two steps;
- no help if the email didn't come;
- a full-width field for 6 digits;
- a drawing whose labels shouted at tablet width.

The seven P2s became one section of the Developer's work, seven fixes.

### 10.2 Round 1: the seven fixes (ask 13:52, verdict 14:53)

**The ask:** re-run the gate on the seven fixes, at four widths and both themes, with fresh captures, fresh critics, and every picture opened. The build had been on the development app since 13:46.

**What ran:**
- a copy of the served build, served from disk (Part 6.1), because the link to the server took 15 seconds a call;
- 5 states (the empty form, its errors, the code step, a short code, and keyboard focus on a link, at 2 of the widths) in both themes: 36 views and 52 pictures, captured in 7 minutes;
- the state after a countdown, reached with a 2-second stub;
- three blind critics: a first-time user and two detail inspectors (one for the form, one for the code step).

**The seven fixes passed, measured at all 8 views:**
- The hint shows on arrival.
- The button stays enabled: three digits give "Enter the 6-digit code from your email", a red field, and focus on the field, with no extra request to the server.
- The form says **Continue**, and the code step says **Create account**.
- The code field is 160 px wide, on the label's left edge.
- The links are 43.6 px tall, 0.4 px short of 44 because of the line box. A later fix settled that.
- The drawing is capped at 440 px below 1024, so its labels are 21 px at 768 instead of 30.
- A press on the empty form shows its 4 errors and focuses the first field.

**Six new findings:**

| | Found by | What | Cause |
|---|---|---|---|
| N1 (P3) | The code-step inspector | One fix made the links' tap areas 44 px tall. The focus ring now went round the whole tap area: 0.0 px from the main button above, overlapping the "·" by 0.6 px. The tap area ended 4 px under the main button, so a tap that just missed **Create account** left the step. | The new fix |
| N2 (**P2**) | A first-time critic, and the Designer's own pictures | With motion off (or after Pause), the drawing's 3-line caption was cut by 5 px at 1024×768, 1280×800, 1366×768 and 1440×900. The trial had captured the moving drawing, whose caption is one line. | Older than the fixes |
| N3 (P3) | Both critics | The new error messages had no full stop and the old ones did. An empty email said "Please enter a valid email address.", which reads as a format error. | Partly the fixes |
| N4 (P3) | The first-time critic | "junk." alone on the hint's second line at 768 and 1440 | The new hint |
| N5 (P3) | Two critics, then measured in the page | When an error replaced the 2-line hint, the button jumped up 19.6 px at 390 and 768, and 9.8 px at 1440. The spam advice also vanished. | The new hint |
| N6 (P3) | The form inspector | The terms error sat 14 px under its label, while field errors sit 6 px under their fields | The new error |

**Every fix was tried in the browser first.** For N1, new padding plus a ring drawn round the words, not the tap area. For N2, a height rule leaving room for three caption lines. For N5, shorter words, which measured one line at every width. Each was measured at every view before it was recommended.

**Decisions:**
- The coordinator chose to fix N1 and N2 at once, and to send N3–N6 to the to-do list.
- 2 of the critics' 30 claims were wrong. The eye icon didn't "jump 2 px" (same box and same ink in both states). The checkbox wasn't "18 × 18": its whole 316 × 45 label is the target.

**Verdict, posted 14:53:** PASS on all seven fixes. The record's own summary: "This gate found 3 things the trial missed: N2, N1, and N5."

### 10.3 Round 2: N1 and N2 built (ask 15:09, verdict 15:23 and 15:44)

**N1 and N2 passed as built:**
- The links are 44.0 px tall.
- The tap area and the ring are 12 px below the main button, and the ring is 3.4 px from the "·".
- The caption is whole, with 37 px above and below.

**Nothing else moved,** except one thing. The box diff (Part 6.9) found a 1 px change everywhere: the Designer's own `line-height: 20px` in N1 had made the links' line box 19.59 → 20.59 px, so the card was 1.0 px taller at every width. It was invisible, so it got no fix, but only the box diff could have found it.

**N7 (P3), found by the Designer's tap probe, not by a critic:**
- In the invitation state, a "Sign in" line sits 16 px under the links, and N1's bigger tap areas reached 3.4 px into it.
- A tap 1–3 px into the top of "Sign in" hit "Use a different email", which sends the user back to the form.
- **The fix, tried first:** 28 px of space above that line. That gave 8.6 px between the targets (Material asks for at least 8 dp), every tap hit "Sign in", and the card grew 12 px in this state only.

**N8 (P3), found by the blind detail inspector:**
- The ring read like a second underline. Measured from the pixels, it had 7.0 px above the letters and 3.0 px below the underline. Round 1's DOM measurement had said "5 px under the words".
- **The fix, tried first:** the ring 2 px lower, which gave 5.0 and 5.0 px.

**Posted twice:** an early post at 15:23 with the measurements, and a full one at 15:44 with the critics. The first-time critic's scores rose from 6/7/5/6 to 7/6/6/7 (clarity, ease, trust, looks).

### 10.4 Round 3: N7 and N8 built (ask 15:52, verdict 16:20)

**The ask** said "measure N7 and N8". A minute later the coordinator corrected it to the full gate with fresh critics. Two lines of CSS still get the whole gate (Part 0 rule 9).

**Results:**
- **N7:** 8.6 px between the targets, and taps at 1, 2, 3, 4, 6 and 10 px all hit "Sign in", at all 8 views.
- **N8:** 5.0 px and 5.0 px, with the tap area unchanged.
- **Built equals tried:** the 8 built invitation cards and 3 ring crops were pixel-identical to round 2's tries.
- **Nothing else moved:** no box moved in 36 views, 50 pictures were identical, and the rest differed only at the two fixes and in 13 countdown digits. All 13 were opened side by side.
- **Fresh critics,** on the same briefs word for word, found nothing new from the change. Of their 20 claims, 12 were older points already known. One was wrong: "the links are about 20 px tall"; they are 44.

**Verdict, posted 16:20:** PASS on all three asks.

### 10.5 What the example shows

- **Each fix can cause the next problem.** New findings fell from 6 to 2 to 0 across the rounds. N7, N8 and the 1 px all came from N1's own fix. Every round, however small, is a full gate.
- **Every part of the gate caught something the others didn't:**
  - the critics: N1, N3–N6 and N8;
  - the Designer's tap probe: N7;
  - the box diff: the 1 px;
  - pixel measuring, not the DOM: N8's real numbers;
  - capturing the still state the trial hadn't: N2, the only P2.
- **Critics mostly repeat.** Across the three rounds, the critics' 69 claims split into:
  - 9 new (13%);
  - 38 older and already known (55%);
  - 18 by design, taste or a product decision (26%);
  - 4 wrong (6%).

  Keep a list of known points, so repeats are answered with "already in #N" and the time goes on new angles.
- **Scripts make the rounds cheap.** The time from the ask to the first script fell from 23 min 43 s to 4 min 59 s and then 3 min 2 s, because each round reused the last one's scripts. The three rounds took 2 h 28 min in all. Between rounds, the Developer had the next build on the development app in 7–15 minutes.

### 10.6 What the example still missed

The records also show where the gate wasn't yet run as written. Each gap became a rule (Part 4):
- **No written 30-item checklist** appears in any of the three records.
- **The extra checks** (320 and 360 px, text at 200%) were listed as "not checked" every round, and so were other browsers, real phones and screen readers.
- **Motion was captured one way only.** The trial captured the moving drawing, and the three rounds only the still. Capture both, because N2 lived in the difference.
- **Script leads weren't all given a verdict.** One lead appeared with N1's fix and was never discussed: "label off-centre" on a link, 8 px, the deliberate effect of its uneven padding.
- **The five-questions critic** was never used.
- **The P3s on the touched page went to the to-do list** by the coordinator's decision, against the rule to fix them in the work. The rule now asks the Designer to record such a decision and show it to the owner.
