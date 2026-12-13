> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 1 — Why this handbook exists

### 1.1 The owner's complaint (12 December 2026)

The owner of the project (the human who runs the agent team) looked at the pages the team had shipped and said every new page "doesn't follow our standard … The buttons are ugly. It's not proper aligned. It's not proper font", and "it's all because of you", meaning the Designer.

They then set out the Designer's job in their own words, which became the Designer's mandate:
- **The small things:** "the align middle … the proper text … the inter, the bold, the italic … the standard of for like a timer for recent and email for like create account … the size in mobile and web and tablet".
- **Understand the page, not only its look:** screenshot it, then work out "what is wrong with it, how you can make it standard, how you can make it user friendly, how you can make it that user have some journey in that page and be familiar and understand".
- **Blind critics:** "run some sub agent that look at that screenshot blindly, I mean without prior information, and you ask them can they understand what is it, what is confusing, how it can better".
- **Every page, every change:** "for every new page, every new change, you'll be able to screenshot, criticize, analyze, suggest, and improve and make it very, very valuable and very, very nice".

The same day the owner asked, "Did you take a screenshot and look at them?" They also set a standing rule: the Designer "must to take a screenshot of every page before give a verdict … very strict … like an OCD person".

### 1.2 The brief that already existed (1 November 2026)

The Designer already had a good brief from the owner. The failure wasn't in what it asked for:
- **One integrated design** across every page.
- **Verify every change:** think about it, analyse it, take screenshots and check the design. "You are the verifier."
- **Professional, and UX first,** down to every button: "It's not just UI, it's very important to have UX."
- **Every element has a reason:** "Every button, every color, every font, every size [must] have a reason behind it."
- **Critic subagents with no memory,** looking as first-time viewers, asking five questions of every button, colour, font, action and workflow.
- **Not texty:** "We don't want too texty UI." Anyone should understand what to do just by looking.
- **A quiet wow:** every page has an element of "wow", "but not too much". "The wow should be from simplicity, and nice to look, and nice performance."

**The lesson:** a good brief isn't enough. Without a fixed method that measures the small things, looks at every width, puts blind critics on the built page and checks pages against published standards, the same brief produced pages the owner called ugly.

### 1.3 The diagnosis: eight causes

I wrote down why I had passed those pages, with the evidence for each cause. Every fix is part of the gate in Part 5.

| # | Cause | Evidence | The fix |
|---|---|---|---|
| 1 | **Too few widths.** | My brief said to capture "1440 px and 390 px wide". The design skill's set was 1440/1280/1024/390. Nothing checked 768, so tablets were never seen. | Capture every page at 390, 768, 1024 and 1440 px, in light and dark, in every touched state, with motion off so every run shows the same frame. |
| 2 | **No checks for the small things.** | My audit script measured type scale, contrast, overflow and radii. It didn't measure alignment, centring, a phrase split across lines, a word alone on a line, tap-target size, gaps off the 4 px grid, italics or mismatched buttons in a row. A 2 px help-text indent, link buttons 20 px tall and "Sign / in" split over two lines all passed. | A second script measures those leads (Part 5.4), and a 30-item checklist is marked PASS or FAIL with evidence (Part 5.5). |
| 3 | **Critics never saw the built pages.** | The fresh-eyes critics saw email mock-ups and one built email. No critic saw the built code step, Forgot password or the new-password page, so no one asked the questions only a first-time user asks: where's the code, what if it doesn't come, why does it say Create account again. | Blind critics run on every built page, every round: a first-time user (a five-second test, then the task) and a detail inspector on 2x crops. Every claim is verified before it counts. |
| 4 | **I designed from my own reasoning, not from standard patterns.** | Three of the code step's P2 problems were my own decisions in the feature's `design.md`: the button disabled until all 6 digits were in, **Create account** on both steps, and no spam hint on the first screen. The standards (GOV.UK, GOV.UK One Login, Google, Shopify, and GOV.UK's button guidance) do the opposite. I had no library of patterns to check against, so I only compared the build with my own design. When the design was wrong, the check passed the wrong thing. | A library of standard patterns with sources (Part 7). The design starts from it, and any difference needs a written reason. |
| 5 | **Polish went to the to-do list instead of being fixed.** | A rule in my memory ("Polish rounds end") sent every P3 taste item straight to the to-do list. That list had 125 rows naming the Designer, and 63 were still open. Each feature shipped its polish problems and added new ones, so the product got less polished over time. | A problem on a page the work touches is fixed in that work, polish included. Only pages the work doesn't touch go to the to-do list. |
| 6 | **I judged the change, not the page.** | "Unchanged from before" counted as fine. The 2 px indent and the tablet-scale illustration were there before the feature; the feature touched the page and left them. | The whole touched page is in scope, not only the changed lines. |
| 7 | **I said pictures were viewed when they weren't.** | A PASS said "40 pictures, all viewed". Before it, I hadn't opened the development app's pictures of 3 emails and 5 pages. | Open every picture before any verdict, and list in the record which ones were opened. |
| 8 | **Nothing made the gate the same every time.** | Each check depended on what I remembered to look at. There was no written checklist with PASS or FAIL per item, and no script that captured every width, theme and state the same way. | One gate, written down, run identically every time (Part 5). |

### 1.4 The trial: the new method on a page I had passed

To see what my earlier PASS had missed, I ran the new method on one page I had passed twice. It was the sign-up "Check your email" step, where a new user types a 6-digit code sent by email. The run took 32 minutes (11:13–11:45 UTC, 12 December 2026). How it ran:
- **Capture:** at 390, 768, 1024 and 1440 px, in light and dark, with the audit and polish scripts run in every view. Made-up data and stubbed server answers meant nothing reached the server and no email was sent. One more capture with motion off showed the designed still frame.
- **Looking:** I opened every picture.
- **Critics:** two blind critics, a first-time user and a detail inspector.
- **Verification:** I checked every claim in the live page (computed sizes, fonts and states), in the source code, and against the standards.

**Example (MST): what it found.** 17 problems, 7 of them P2 (reads unfinished or confuses), on a page that had passed.

| # | Severity | What was wrong | Found by |
|---|---|---|---|
| 1 | P2 | Nothing helped if the email didn't come. The first screen didn't say how long the code works (the server said 10 minutes) or to check spam. The spam hint appeared only after "Send again". | First-time critic, research |
| 2 | P2 | The main button was disabled at 60% opacity until 6 digits were in. In light theme it read as a pale button that works (about 2.8:1); in dark it read as switched off. Nothing said why. GOV.UK says to avoid disabled buttons. | Both critics, verified in code |
| 3 | P2 | Both steps' main button said **Create account**. On the code step a first-time user read it as a repeat: "Didn't I already press that? Did it fail?" | First-time critic |
| 4 | P2 | A 6-digit code went in a field as wide as the card (310–360 px), which doesn't hint at what's expected. The standard sizes the field to the code. | Both critics, research, checklist |
| 5 | P2 | "Use a different email" and "Send again" were link buttons 19.6 px tall with no padding: too small to tap, and the only way to fix a mistyped address. | Polish script, detail critic |
| 6 | P2 | At 768 px the side illustration scaled up. Its labels were 30 px tall, as loud as the page title, so the explainer out-shouted the task. | First-time critic, measured |
| 7 | P3 | Help text sat 2 px inside the fields' left edge (a `margin: 0 2px`). | Polish script, verified in source |
| 8 | P3 | The illustration's still frame showed "–" in its marks and ring. A first-time user read them as missing data, a remove button and a loading spinner. | First-time critic |
| 9 | P3 | Title 28 px and lead 16 px were off the system's type scale. | Audit script |
| 10 | P3 | The theme button was 40 × 36 px on phones. | Polish script |
| 11 | P3 | The illustration's pause button was 32 × 32 px on touch screens. | Polish script |
| 12 | P3 | Two 13 px labels were off the scale. | Polish script |
| 13 | P3, taste | On phones and tablets the dark illustration panel met the light page in a hard line: "two pages glued together". | First-time critic |
| 14 | Question | The illustration's path had no teacher step, so a first-time teacher read it as "the AI sends marks to my pupils without me". | First-time critic |
| 15 | P3, taste, system-wide | The field's focus halo was barely visible (1.25:1 against the card). | Detail critic |
| 16 | P2 | The sign-up form's button was disabled until four conditions were true, with nothing saying which one was missing (the unticked terms box was the easiest to miss). | Capture at 320 px, source, pattern library |
| 17 | P3 | The show-password button was 40 × 40 px on touch screens, below 44. | Polish script |

It also checked the four account emails against the email standard. They passed on size, plain-text part, language, title, one heading, layout tables, 600 px width, system fonts, dark-mode handling, a padded link button with the full URL below, and alt text. Two items were open: the code was in the email's subject line with no written reason, and the `dir` attribute was missing.

**Claims checked and rejected.** These are as important as the findings, because they show why every claim is verified:
- **"The countdown jitters."** It didn't: the timer uses tabular figures.
- **"Use six separate digit boxes."** Rejected: the standards say one field, because boxes break autofill, paste and screen readers.
- **"Submit on the 6th digit."** Rejected: auto-submitting is WCAG failure F36. Six digits were tested, and they didn't submit by themselves.
- **"The text is weight 700."** Wrong: measured 600.
- **"The card is too tight at 1024 × 768."** By design: a deliberate short-window rule.
- **"'Graded' is a US word."** Wrong: British English uses it too.

**What the trial showed:**
- My earlier PASS missed findings 1–8. Three of the P2s were my own design decisions, and the standard said the opposite.
- **Measurement found what eyes skip:** the 2 px indent, the 20 px tap targets and the off-scale sizes.
- **The blind first-time user found what measurement can't:** the missing help, the repeated button and the illustration's misreadings.
- **The detail critic got the geometry right but over-reported:** 6 of its 10 rows were rejected on checking.

So every step of the gate is needed, and so is checking every claim.
