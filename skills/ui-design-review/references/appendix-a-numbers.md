> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Appendix A — The numbers

87 numbers from the research that can drive a design decision, each with the source that states it. Appendix B has the links. Treat vendor defaults as defaults, not measured optimums.

| Claim (with the number) | Source |
|---|---|
| Only 776 of 5,927 raw model critiques of UI screens were valid (13.1%). | UICrit study (arXiv 2407.08850) |
| Best few-shot critique pipeline: expert-rated quality rose from 0.31 to 0.48, against 0.75 for human designers; experts preferred the human critiques 81% of the time. | UICrit study (arXiv 2407.08850) |
| Where a critique points (overlap with the true region, IoU): numbered patches 0.222, edge coordinates 0.186, plain screenshot 0.004, grid overlay about 0. | UICrit study (arXiv 2407.08850) |
| GPT-4 reading a Figma layer tree: recall 0.380 and precision 0.603; a single expert: recall 0.336 and precision 0.829. | CHI 2024 study (arXiv 2403.13139) |
| Share of the model's critiques rated accurate fell from 52% to 39% over redesign rounds. | CHI 2024 study (arXiv 2403.13139) |
| Helpful violations found: 38 with specific guidelines in the prompt, 24 with a generic prompt, 14 with none. | CHI 2024 study (arXiv 2403.13139) |
| Picking the better of two pages: UIClip 75.12%, LLaVA-1.6-13B 54.59%, GPT-4V 51.58% (chance level). | UIClip (arXiv 2404.12500) |
| GPT-4 found 14.1% of the issues experts found on the live pages (25.5% of those visible in the screenshots). | Baymard, GPT UX audit (2023) |
| 19.9% of GPT-4's suggestions were valid and 80.1% were false positives (8.9% likely harmful, 71.1% time-wasting). | Baymard, GPT UX audit (2023) |
| Baymard automated only 154 of its 700-plus guidelines (about 20–25%), the ones where AI reached 95% accuracy. | Baymard research article; NN/g (both 2026) |
| AI audit tools tested in 2025 reached 50–75% accuracy; Baymard sets 95% as the minimum for commercial use, and the one tool at 75% missed 13 of the 16 issues an expert found on its example page (81%). | Baymard, AI heuristic evaluations (2026) |
| NN/g gives the Microsoft AI-audit range as 50–70% while Baymard says up to 75%; even about 70% accuracy is a poor deal because nobody can tell which 30% of the advice is harmful. | NN/g, Baymard's AI tool accuracy (Jan 2026) |
| On high-resolution professional screens the best grounding model found small targets 18.9% of the time; zooming into the region raised this to 48.1% without training (GPT-4o: 0.8%, secondary write-up). | ScreenSpot-Pro (arXiv 2504.07981) |
| Four vision-language models averaged 58.07% on simple shape tasks (such as whether two circles overlap); the best, Claude 3.5 Sonnet, reached 77.84%. | VLMs are blind (arXiv 2407.06581) |
| Models rated screens within one point of the crowd mean 77% (Claude), 72% (GPT-4o) and 74% (Llama) of the time, but chose the more usable of two screens only 47–52% of the time (chance). | MLLM as a UI Judge (arXiv 2510.08783) |
| Claude-4.5-Sonnet scored 0.655 on a mobile UX-reasoning benchmark; a specialised 4B model scored 0.796. | UXBench (arXiv 2606.13192) |
| GPT's first-click distributions differed significantly from people's in 53% of 12 tests (3,431 human participants); personas did not help. | What Would GPT Click (arXiv 2026 study) |
| Repeat runs of GPT-4o agreed only moderately on whether an issue exists (kappa 0.50) and not at all on severity (Krippendorff's alpha about 0). | VL/HCC 2025 study (arXiv 2512.04262) |
| A multimodal-LLM heuristic evaluation of two apps found 73% and 77% of the usability problems, against 57% and 63% for five human evaluators (measured against a pooled list). | Synthetic heuristic evaluation (arXiv 2507.02306) |
| Measured against experts' own findings on a real web system, GPT-4o reproduced 21.2% of the problems and raised 27 issues the experts did not. | INTERACT 2025 study (arXiv 2506.16345) |
| Panels of smaller models from different families beat one large judge on 6 datasets at over 7 times lower cost. | Replacing Judges with Juries (arXiv 2404.18796) |
| Iterative checker feedback cut WCAG violations from 5.34 to 0.211 per site. | WebAccessVL (arXiv 2602.03850) |
| Splitting an evaluation into smaller sub-judgments cut self-preference bias by 31.5% on average. | LLM-judge study (arXiv 2604.22891) |
| Claude image limits: 2,576 px on the long edge and 4,784 visual tokens on the high-resolution tier; 1,568 px and 1,568 tokens on the standard tier. | Anthropic, Claude vision documentation |
| A 1440×6000 full-page capture shrinks to about 43% (high-resolution tier) or about 26% (standard tier): 16 px body text renders about 7 px or 4 px tall, and a 2 px misalignment drops below 1 px. | Anthropic vision documentation (calculation in the notes) |
| Seven 1440×900 viewport tiles cost about 12,000 tokens, against about 2,100 for one squashed image (about 6 times more). | Anthropic vision documentation (calculation in the notes) |
| A 1920×1080 image is not resized on the high-resolution tier (2,691 tokens) but becomes 1456×819 on the standard tier; 3840×2160 becomes 2576×1449 or 1456×819. | Anthropic, Claude vision documentation |
| Heuristic evaluation: one evaluator finds about 35% of the problems, five find about 75%. | Cornell course notes (on Nielsen and Molich) |
| Nielsen and Molich (1990): each evaluator found 20–51% of the problems; in six case studies single evaluators averaged 42% of major and 32% of minor problems. | Nielsen and Molich 1990 paper; NN/g |
| Linear: more than 1,000 polish ("quality") fixes in about two years; each engineer shows one small fix a week, typically about 30 minutes of work and rarely more than an hour. | Linear, Quality Wednesdays (13 Aug 2025) |
| Linear zero-bugs policy: high-priority bugs fixed within 48 hours and the rest within 7 days; more than 2,000 bugs fixed in the previous year. | Linear, zero-bugs policy (24 Sep 2025) |
| GitLab bug-fix targets: S1 about 30 days, S2 about 60, S3 about 90, S4 more than 120 days; incorrect colours and misalignment are S4. | GitLab Handbook, Issue Triage |
| OneRedOak's design reviewer checks the live page at 1440, 768 and 375 px and triages findings into 4 levels (Blocker, High-Priority, Medium-Priority, Nitpick). | OneRedOak, claude-code-workflows (GitHub) |
| OneRedOak repository: 3,929 stars and 557 forks; its reviewer gets about 24 Playwright MCP tools. | OneRedOak, claude-code-workflows (GitHub) |
| Impeccable design skill: an anti-pattern detector with 63 rules, 26 commands and 125,609 GitHub stars. | pbakaus, impeccable (GitHub) |
| ui-ux-pro-max skill: 162,795 GitHub stars and 26 install targets. | nextlevelbuilder, ui-ux-pro-max-skill (GitHub) |
| The anthropics/skills repository has 207.2k stars and 24.3k forks. | Anthropic, skills repository (GitHub) |
| Vercel guidelines: enlarge any hit target under 24 px; 44 px minimum on mobile. | Vercel, Web Interface Guidelines |
| Mobile input text at least 16 px so iOS and mobile browsers do not zoom on focus (also asked for one-time-code fields). | Vercel guidelines; Chrome SMS OTP form guide |
| Loading states: wait about 150–300 ms before showing a spinner, then keep it visible 300–500 ms; POST, PATCH and DELETE should finish in under 500 ms. | Vercel, Web Interface Guidelines |
| Example principles file for a reviewer: 8 px base unit, 4/8/12/16/24/32 spacing, 32 px H1, 14–16 px body at line height 1.5–1.7, animation 150–300 ms. | OneRedOak, design principles example |
| Target sizes: WCAG 2.5.8 at least 24×24 CSS px (AA); WCAG 2.5.5 44×44 (AAA); Apple 44 pt; Google 48 dp with 8 dp gaps. | W3C WCAG 2.2; Apple HIG; Google accessibility help |
| Contrast: 4.5:1 for text; 3:1 for large text (18 pt, or 14 pt bold; 24 px regular or about 18.7 px bold), input borders and focus rings; 2.999:1 fails (ratios are never rounded up). | W3C, WCAG 2.2 and Understanding 1.4.11 |
| Apple asks for 4.5:1 contrast and 7:1 for small text in custom colours. | Apple Human Interface Guidelines, Dark Mode |
| WCAG 1.4.10 Reflow: content works at 320 CSS px wide (256 px tall for horizontal content) with no scrolling in two directions. | W3C, Understanding SC 1.4.10 |
| MUI default breakpoints are 600, 900, 1200 and 1536 px; test one pixel either side of each edge (599/600, 899/900, 1199/1200, 1535/1536). | MUI, breakpoints |
| Android window size classes: compact (under 600 dp) covers 99.96% of phones in portrait; 600–839 dp covers 93.73% of tablets in portrait; 840–1199 dp covers 97.22% of tablets in landscape. | Android Developers, window size classes |
| StatCounter, August 2025, worldwide: most common phone screen 360×800 (10.58%), tablet 768×1024 (14.78%), desktop 1920×1080 (19.69%). | StatCounter Global Stats, via Hobo Web |
| Material 3 type scale: 15 styles (a product probably needs about 5), only 2 weights; every default line height is a multiple of 4. | Material 3 (Android Developers) |
| Spacing scales: MUI unit 8 px; Atlassian 0–80 px; Carbon 2–160 px in 13 steps. | MUI; Atlassian; Carbon design systems |
| Butterick: web body text 15–25 px, line spacing 120–145%, 45–90 characters per line (WCAG AAA caps prose at 80). | Butterick's Practical Typography |
| NN/g severity scale runs 0 to 4 (4 is a catastrophe to fix before release); one rater is unreliable, so average three independent raters. | NN/g, Severity Ratings for Usability Problems |
| Deque: about 57% of accessibility issues by volume are found automatically (2,000+ audits, 13,000+ pages, nearly 300,000 issues; 2021). | Deque (10 Mar 2021) |
| GOV.UK's 2017 audit planted 142 barriers on one page; single tools caught 13–40% of them. | GOV.UK accessibility tool audit (2017) |
| ReDeCheck found layout failures in 16 of 26 real responsive pages by comparing each page with itself across widths. | ReDeCheck (ISSTA 2017) |
| UIS-Hunter flags Material guideline violations from screenshots with precision 0.81 and recall 0.90 (71 guidelines; 60,756 screens from 9,286 Android apps). | UIS-Hunter paper (ICSE 2021) |
| Playwright screenshot comparison: default per-pixel threshold 0.2; suggested maxDiffPixelRatio about 0.001–0.01 for full pages. | Playwright documentation |
| Lighthouse accessibility audits are weighted 10, 7 or 3; colour contrast is weighted 7. | Chrome, Lighthouse accessibility scoring |
| Pa11y defaults to a 1280×1024 viewport and is licensed LGPL-3.0. | Pa11y (GitHub) |
| Argos: free for 5,000 screenshots a month; Pro $100 a month for 35,000; overage $0.004 a screenshot. | Argos CI pricing |
| Chromatic: free for 5,000 snapshots (Chrome only); Starter $179 a month for 35,000; Pro $399 a month for 85,000. | Chromatic pricing |
| Percy free plan: 5,000 screenshots a month, and every browser × width combination counts as one screenshot. | BrowserStack, Percy plans and billing |
| Applitools Starter costs $667 a month billed yearly (100,000 component checkpoints or 1,000 page checkpoints). | Applitools pricing |
| One run of 30 pages × 3 widths × 2 colour schemes makes 180 captures, so a 5,000-a-month free tier covers about 27 full runs. | Calculation in the synthesis report and UI-tools note |
| First resend wait of about 30 seconds is the common convention (Twilio, Visa, Telnyx); Auth0 defaults to 10 seconds, Microsoft Entra External ID uses 90, and a shadcn example uses 60. | Twilio; Visa; Telnyx; Auth0; Microsoft; shadcn.io |
| Twilio's resend example: waits of 30, 40, 60, 90 and 120 seconds, then 10 minutes; Twilio Verify allows 5 sends per 10 minutes. | Twilio, retry logic for SMS 2FA |
| Code length: at least 6 decimal digits for out-of-band and recovery codes (NIST SP 800-63B-4), at least 20 bits of entropy (ASVS 5.0); GOV.UK uses 5 digits for SMS. | NIST SP 800-63B-4; OWASP ASVS 5.0; GOV.UK |
| Code lifetime: NIST and ASVS cap out-of-band sign-in codes at 10 minutes; GOV.UK and GOV.UK One Login use 15; Shopify 30; GitHub one hour; NIST allows emailed recovery codes up to 24 hours. | NIST; OWASP ASVS; GOV.UK; Shopify; GitHub |
| Attempt limits: GOV.UK allows 5–10 attempts before locking or adding checks; NIST's ceiling is 100 consecutive failures; Shopify locks an account for 30 minutes after more than 5 failed tries. | GOV.UK passwords pattern; NIST; Shopify |
| Reset links: Shopify's last 48 hours; no standard sets a reset-link lifetime (NIST allows emailed recovery codes up to 24 hours). | Shopify Help Center; NIST SP 800-63B-4 |
| NIST password length: at least 15 characters when the password is the only factor, 8 inside multi-factor sign-in; at least 64 must be allowed. | NIST SP 800-63B-4 |
| 18.75% of participants who had to recover a password abandoned checkout; one participant waited more than six minutes for a reset email. | Baymard, password requirements and password reset |
| 34% of benchmarked sites send signed-in users away from where they meant to go. | Baymard, account sign-in flows |
| Email delivery slower than about 20 seconds feels slow; the email note's target is under 20 seconds from request to inbox. | Postmark, password reset email best practices |
| Email width: Klaviyo defaults to 600 px (preview panes were 500–600 px); ZeptoMail 600–640; Salesforce 600–650; Mailchimp 600–800; Mailtrap 600–1200. | Klaviyo; ZeptoMail; Salesforce; Mailchimp; Mailtrap |
| Product email recreations are narrower than 600 px: Linear 560 px, Twitch 580 px, Plaid a 360 px card. | Resend, React Email community recreations |
| Gmail clips HTML beyond about 102 KB (102,000 bytes; images do not count); the email note aims for under 40 KB. | AWeber; Klaviyo (Gmail clipping) |
| Email Markup Consortium 2026: of 376,348 emails analysed, only 8 (0.002%) passed every accessibility check. | Email Markup Consortium, via Resend |
| In the same analysis 96% lacked lang and dir, 84% left layout tables unmarked, 74% had no h1, and more than half failed 4.5:1 contrast. | Email Markup Consortium, via Resend |
| caniemail (last tested 8 Mar 2023): prefers-color-scheme works in about 41.86% of clients and in no version of Gmail. | caniemail, prefers-color-scheme |
| Opens by client: Apple Mail about 45–54% and Gmail about 23–31% (SellCell Feb 2026: 45.5% and 23.5%; Clean Email: 48–53.67% and 27–30.7%); Litmus (July 2026): Apple and Gmail together close to 90%. | SellCell; Clean Email; Litmus market share |
| Code block size: AWS 36 px bold; Plaid 32 px bold with 6 px letter-spacing; Linear 21 px bold monospace; the email note's standard is 32 px (28–36) with 4–6 px letter-spacing. | Resend React Email recreations (AWS, Plaid, Linear) |
| Email button: the email note asks for at least 44 px tall, as a padded link; WCAG 2.5.8 (AA) sets a 24×24 px floor and 2.5.5 (AAA) asks for 44×44. | W3C, Understanding 2.5.5 and 2.5.8; the email note's own standard |
| Microsoft supports classic Outlook installs through at least 2029; no end date is set. | Microsoft Tech Community, new Outlook for Windows |
| Google sender rules (from 1 Feb 2024): spam rate under 0.3% (target under 0.1%); senders of more than 5,000 a day also need SPF, DKIM and DMARC. Microsoft (from 5 May 2025) asks the same of senders of more than 5,000 messages a day to Outlook.com. | Google email sender guidelines; Microsoft |
| NSW Government email toolkit: body text 16 px on a 24 px line; 12 px only for required footer or technical text. | NSW Government email toolkit |
| NSW Government email toolkit: line height 1.45–1.6 for body text and 1.25–1.35 for headings; body text never below 16 px on mobile. | NSW Government email toolkit |
