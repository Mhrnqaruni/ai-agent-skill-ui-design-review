> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 4 — Every mistake I made, and the rule it became

This is the honest list. Each row is something that happened, with its evidence, and the rule that now prevents it; the section that holds the rule is in brackets. "I" is the Designer agent. Rows marked *(team lesson)* happened to the wider team and changed how I work too.

The groups:
- **A.** Method: what I didn't do.
- **B.** My own design decisions.
- **C.** Verification and claims.
- **D.** Measuring.
- **E.** Records and reporting.
- **F.** Team and timing.
- **G.** Tools and safety.
- **H.** The account emails, found by critics on my mock-ups.

Part 10 tells the same story as one timeline.

### A. Method: what I didn't do

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| A1 | **I captured only two widths,** 1440 and 390 px. | Tablets were never seen. At 768 px an illustration's label boxes were 30 px tall, against 32 px for the card's title, so the explainer out-shouted the task. | Four widths and both themes on every page, plus the extra checks (5.2) |
| A2 | **I had no checks for the small things.** | A 2 px help-text indent, link buttons about 20 px tall and "Sign / in" split over two lines all passed. A script found the first two in seconds. | The polish script and the 30-item checklist (5.4, 5.5) |
| A3 | **Critics only saw mock-ups.** | No critic saw the built code step, Forgot password or the new-password page. The first-time questions were never asked: where's the code, what if it doesn't come, why does it say Create account again. A blind critic found them in one pass on the built page. | Blind critics on every built page, every round (5.7) |
| A4 | **I judged the diff, not the page.** | "Unchanged from before" counted as fine. The 2 px indent and the drawing's tablet scale predated the feature, which touched the page and left them. | The whole touched page is in scope (5.9) |
| A5 | **I deferred polish to the to-do list.** | A rule ("Polish rounds end") sent every P3 straight to the to-do list. 125 rows named the Designer, and 63 were open. The product got less polished with every release. | Fix in the work that touches the page; only untouched pages go to the to-do list (5.9) |
| A6 | **Nothing made the gate the same every time.** | Each check depended on what I remembered to look at. | One written gate, run the same way every time (Part 5) |
| A7 | **I captured page loads, not every state.** | A tap-area fix was safe on the normal page, but in the invitation state it covered the "Sign in" line below. Only the special entry route showed it. | Capture every touched state, including special entry routes, keyboard focus and time-based states (5.2) |
| A8 | **Motion was captured one way only.** | The trial captured the moving drawing, whose caption is one line. With motion off, or after Pause, the caption is 3 lines (73 px), and it was cut by 5 px at 1024×768, 1280×800, 1366×768 and 1440×900. That was a P2, found a round later. The next three rounds then captured the still state only. | Animated pages are captured both ways, motion on and off, at every width (5.2) |
| A9 | **The extra checks were skipped in every live round.** | 320 and 360 px, text at 200%, other browsers, real phones and screen readers were listed as "not checked" in all three rounds. Taps were tested by the browser's hit test, not a finger. | Run the extras (light theme is enough), or say in Limits which were skipped and why (5.2, 5.11) |
| A10 | **I didn't write the checklist down.** | None of the three live records contains the 30-item table, though my brief requires it. | The record holds the checklist marks, each with evidence (5.5, 11.4) |
| A11 | **Script leads weren't all given a verdict.** | The polish script reported, for example, 22 off-scale text leads per view at 390, and the records classify only some of them. One lead ("label off-centre", 8 px on a link) appeared with a fix and was never discussed. It was the deliberate effect of the link's uneven padding, but nobody said so. | Every lead gets a verdict in the record, like a critic's claim (5.4) |
| A12 | **Fixed mock-ups weren't shown to new critics.** | After the first critics, the emails were redrawn (version 2) and no new critic saw them. "One fresh critic on the built emails" was left for later. | After fixes, run new critics before closing, or write down when they'll run (5.10) |
| A13 | **The third critic was never used,** and the records don't say why. | No live round used the five-questions critic. | Record which critics ran, and why a third wasn't needed (5.7) |

### B. My own design decisions

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| B1 | **I disabled the main button until the 6-digit code was complete.** | In light theme it read as a pale button that works (about 2.8:1); in dark it read as switched off. Nothing said why. It was P2. GOV.UK's guidance says to avoid disabled buttons. | Keep the button enabled; a press with too few digits shows the field's error (7.6) |
| B2 | **I used the same button words on two steps** (**Create account**). | A first-time user read the second step as a repeat: "Didn't I already press that? Did it fail?" P2. | The step that only sends a code says **Continue**; the step that creates the account says **Create account** (7.1) |
| B3 | **I kept the spam and expiry hint off the first screen.** I'd even listed it under "What I would NOT do". | Nothing helped if the email didn't come. P2. The standards give this help from the start. | Help from the start: how long the code works, and check spam or junk (7.1) |
| B4 | **I put a 6-digit code in a full-width field.** | 310–360 px for 6 digits doesn't hint at what's expected. P2. | Size fields to their answer (7.1, 7.6) |
| B5 | **An illustration's still frame showed "–" placeholders.** | A first-time user read them as missing data, a remove button and a loading spinner. | A still frame shows example values; an illustration must be true and labelled (5.14) |
| B6 | **A hint and an error shared one slot with different line counts.** | When an error replaced the 2-line hint, the button jumped up 19.6 px at 390 and 768, and 9.8 px at 1440. The spam advice vanished just when it was needed. | A hint and an error that share a slot fit the same number of lines at every width; test candidate words in the page first (6.6) |
| B7 | **The form's errors came in two styles.** | New errors had no full stop, older ones did. An empty email field said "Please enter a valid email address.", which reads as a format error. The terms error sat 14 px under its label, while field errors sit 6 px under their fields. | One error style and one offset across a form; errors ask for something, they don't state a rule (7.6) |
| B8 | **A container was sized for one state.** | The drawing's height formula assumed a one-line caption, so the 3-line still caption was cut on laptop screens (A8). | Size a container for the largest content any state can show, and check each state at laptop sizes |
| B9 | **A button's words depended on a server answer.** | The form said "Create account" until an options call answered, then "Continue". If the call failed, it kept saying "Create account" though a code step followed. | Default to the words that are right when the call fails |

**Why B1–B5 happened:** I had no pattern library, so I designed from my own reasoning, and my checks compared the build only with my own design. When the design was wrong, the check passed the wrong thing.

### C. Verification and claims

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| C1 | **I wrote "40 pictures, all viewed"** when 8 hadn't been opened: 3 email sheets and 5 page pictures. | The owner asked, "Did you take a screenshot and look at them?" The pictures were fine when opened, but the report had to be corrected. | Open every picture before any verdict, and list them in the record (5.3) |
| C2 | **I wrote that ideas were "filed under" a to-do item** when they were only in my own record. | I corrected it on the team's board. The coordinator then added them properly. | Say "proposed (not added)" unless you added it and checked (5.9) |
| C3 | **Critic claims were taken on trust.** | In the trial, 6 of the detail inspector's 10 rows were rejected on checking. | Verify every claim by measuring; you set the severity (5.8) |
| C4 | **Critics' pixel numbers were wrong,** because they only see pictures. | Examples: <br>• "The eye icon jumps 2 px when errors show": same box and same ink in both states. <br>• "The checkbox is 18 × 18": the whole label is the target, 316 × 45 px. <br>• "The links are under 44 px tall, 14 px apart" and "about 20 px tall": they're 44.0 px tall and 17.8 px apart. <br>• "The countdown may shift every second": it uses fixed-width digits. <br>• "The banner sits 31.5 px below the subtitle and 20.5 above the field": right in direction, but measured 24 and 16. | Check in the page every critic number that could change a verdict. Hit areas are invisible in pictures: always measure them (5.8, 6.4) |
| C5 | **One fix led to the next problem, three times.** | The chain: <br>1. A fix for my trial finding made two links' tap areas 44 px. <br>2. Their focus ring then touched the main button (0.0 px gap), the tap area ended 4 px under it, and the ring covered a "·" (N1). <br>3. N1's fix then reached 3.4 px into a "Sign in" line in the invitation state, so a tap 1–3 px into its top hit the wrong link (N7). <br>4. The same fix left the ring reading like a double underline: 7 px above the letters, 3 px below the underline (N8). <br>5. It also made the whole card 1 px taller (D3). <br>Each was found only by the next round. | Every fix is a change that needs the gate. Try each fix in every state the component appears in, and probe its neighbours (taps, rings, boxes) before recommending it (5.10, 6.4, 6.5, 6.8) |
| C6 | **Critics kept raising the same older points.** | Of 69 critic claims across three rounds, 38 (55%) were older points already known. The same ones came back every round: the drawing's "–" marks, a dark seam under the card on tablets, a widow, the 2 px hint inset. | Keep a known-points list with to-do numbers; answer repeats "already in #N", and spend the time on new angles (5.8) |
| C7 | **A critic doubted a deliberate element,** and the reason had to be dug out. | A first-time critic said a "Sign in" line under an invitation's code step "makes me doubt my path". It was deliberate: an invitee who already has an account would otherwise lose the invitation. | Write the reason for anything unusual in `design.md`, so a doubt is answered in a minute (11.6) |

### D. Measuring

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| D1 | **I measured a focus ring's air from the DOM's boxes.** | The DOM said the ring sat "5 px under the words"; the pixels showed 7.0 px above the letters and 3.0 px under the underline, because the underline sits low in its line. My first pixel script then gave 0.5 px and 0 px at 1440, impossible because a 2 px border can straddle device pixels. | Measure air round text from the pixels, with a per-column background, and say which measure each number comes from (6.5) |
| D2 | **I assumed a ring's insets were equal.** | The ring's insets were 0 at the top, −4 px at the sides and 16 px at the bottom. | Measure each side on its own: to the element above, to the one beside it, and under the words (6.5) |
| D3 | **My own one-line fix moved the whole page by 1 px.** | `line-height: 20px` on inline blocks made their line box 19.59 → 20.59 px, so the card was 1.0 px taller at every width. Only the box diff found it. | Treat any line-height, padding or margin change as a change to the page; diff every box against the last run (6.9) |
| D4 | **The polish script missed a cut caption.** | Its clipped-text check didn't look at a parent's `overflow: hidden`, so it reported 0 for the caption cut by 5 px. | A script's lead list isn't coverage. Add the check you were missing, and keep opening every picture (5.4) |
| D5 | **Gaps were measured two ways and didn't match.** | A critic measured a banner's gaps from the text (31.5 and 20.5 px); the boxes said 24 and 16 px. | Say whether you measured boxes or ink, and give fixes in the box numbers the CSS uses (6.7) |
| D6 | **Pictures differed between runs with nothing wrong.** | 13 code-step pictures differed only in a countdown's digits ("0:58" against "0:59"). In other crops a button looked lighter because the mouse rested on it (its hover colour). | Expect time-based differences, open every differing picture, and park the mouse in a corner before every picture (5.2, 6.9) |

### E. Records and reporting

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| E1 | **A note for a table cell contained newlines,** and it broke the team board's row. | My check caught it only after the file was written. | No newlines inside a table cell; use `<br>`. Count the note's lines and the file's lines before writing, not after (11.5) |
| E2 | **A scripted board edit failed its own check,** because another agent had changed the row in the meantime. | The edit was redone against the current row. | Re-read a shared file just before editing it, and edit the cell you mean (6.11) |
| E3 | **Two rows of a table in my own records started at the wrong indentation.** | Inside a list, two rows started at column 0 while their neighbours were indented, so they may fall out of the table when it's rendered. | Check how the record renders, not only its text |
| E4 | **Times were estimated, not read from the clock** *(team lesson)*. | Estimates ran 15–25 minutes ahead, and the coordinator's progress checks rely on them. | `date -u` before writing any time (2.6) |

### F. Team and timing

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| F1 | **The Designer sat idle while finished pages waited in one queue** *(team lesson)*. | About 11 hours in one feature, from the design document to the final look. The owner called it "poor management". | Gate each page as soon as it lands, in parallel with QA (2.6) |
| F2 | **A coordinator first asked only to "measure the two fixes"** for a small round, and corrected it a minute later to the full gate with fresh critics. | The fresh critics then found nothing new, which is the evidence a PASS needs. | The owner's rule wins over a shortcut: every round runs the whole gate (Part 0 rule 9) |
| F3 | **Polish on a touched page was deferred anyway.** | The coordinator sent four P3s on the touched page (words and spacing) and the critics' older points to to-do items, against the rule to fix them in the work. My record didn't show the conflict. | When the coordinator defers a finding on a touched page, record it as their decision with the to-do number, and say so in the report so the owner sees it (5.9) |
| F4 | **Things only the owner could do were left hanging.** | A safety hook blocks agents from writing the skills folder, so the new design skill needs the owner's copy command. The download of an accessibility checker needs their OK. And there was the question of gating the whole feature. All three were still open at the end of a round. | Keep an "Open" list in your notes. Ask once, with one command or one question for each item (2.6) |
| F5 | **Dim or blank pictures from a hidden browser pane** were nearly reported as defects. | The page's text was complete and every request had succeeded; the pane's fade animation hadn't run in the background. | Check the page text before calling a screen blank; capture headless, or with the pane visible (5.2) |

### G. Tools and safety

| # | What happened | Evidence and cost | The rule now |
|---|---|---|---|
| G1 | **A dropped read turned into a real request.** | My own request forwarder dropped calls over a slow link, giving console errors in 5 views. In 2 of them the dropped call was the one the form needed for its button words, so the scripted press went on to the development server's real sign-up endpoint. It refused with a 400 and no account was made, but it could have been a real write. | Treat console errors as leads and find the request that failed. Stub or block every endpoint that can write, so a dropped read can never become a real write (5.2, 6.2) |
| G2 | **The link to the development server was too slow to load the app** (15 seconds a call). | Pictures would have mixed builds or timed out. | Serve a byte-identical copy of the build from disk, and prove it byte for byte (6.1) |
| G3 | **Files written on a Windows laptop for a Linux server picked up CRLF line endings,** and a shell turned backslash escapes into real characters *(team lesson)*. | Whole-file diffs, and a hidden control character in a test. | Write files with an editor tool or as bytes; check line endings from the bytes (6.11) |
| G4 | **The local `tar` read a Windows drive letter as a remote host** when extracting a build copy. | The copy failed until the command ran from inside the target folder. | Run archive tools from inside the target folder, with relative paths |

### H. The account emails: what critics found on my mock-ups

Five fresh critics looked at my five account-email mock-ups. Each saw 8 pictures: computer and phone, light and dark, colours inverted, images blocked, and styles stripped. They made 39 findings. I fixed 29 and decided the rest with a reason. These were my mistakes:

| # | What was wrong | The fix, and the rule |
|---|---|---|
| H1 | **The logo went muddy on dark backgrounds** (its text about 2:1). All four first critics flagged it as major. | Reuse the product's own logo with its light edge. Check every image on light, dark and inverted grounds, and measure the contrast of its text. |
| H2 | **The code's digits sat 4 px left of centre,** because letter spacing also follows the last digit. The code also shrank on phones, which wasn't needed (36 px fits in 222 of 320 px). | Compensate for trailing letter spacing when centring; test the smallest width before adding responsive shrinking. |
| H3 | **The logo and footer were 5–6 px off the card's text line.** Two greys sat 1.3:1 apart. | Logo, text and footer on one left line; one ink colour and one small-print colour. |
| H4 | **Gmail and iOS turned the bold email address into a blue link.** | Add the standard `format-detection` meta, plus rules that keep a detected link in the text's own style; test for auto-linked addresses. |
| H5 | **Words that mis-signal:** <br>• "Someone used {email} to make an account" sounded as if the account already existed. <br>• One step had four different names. <br>• Nothing said where to type the code. <br>• The written link broke mid-word. <br>• The product's name wasn't on the account, a phishing pattern. | Say what happened, where to act and what to ignore; one name per step; name the account. |
| H6 | **In the "password changed" email,** a big reset button was the loudest thing, though most readers made the change themselves. The date split across lines. | No button; "If you did this, there's nothing to do."; no line breaks inside dates and times. |
| H7 | **The invitation** didn't say what the product is, and showed the inviter only as a display name. "Works once, until 18 December" sounded as if opening it used it up, and had no time zone. The email said "Join" while the page said "Accept". | Say who, what and for how long ("It works for 7 days."); show the inviter's address; one verb for one action. |
| H8 | **The "you already have an account" email** never said which password works. Its footer wrapped badly on phones, as did all five emails'. | "Sign in with the password you already have."; fix a shared problem in every email of the family. |
