> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 7 — The standard patterns library

People should recognise how a page works from products they already use. Read the pattern for a page's job **before writing `design.md`**, and compare the built page with it at every gate (Part 5.6). A page may differ from a pattern only for a reason written in `design.md`.

The sources are standards and the big design systems: GOV.UK Design System, WCAG 2.2, NIST SP 800-63B-4, OWASP, web.dev and Chrome, Apple HIG, Material, NN/g and Baymard. They were collected on 12 December 2026; Part 3 summarises the research and Appendix B lists every source. Most numbers here (30 s, 10–15 min, 5 tries) are defaults from standards and vendors, not measured optimums.

Each pattern has three parts:
- **The standard:** the rules, each with its sources in brackets.
- **Words:** wording that works.
- **Mistakes:** the usual errors.

Where the original project shows a pattern broken or followed, a short **Example (MST)** follows.

This library covers the jobs the research covered: sign-up with an emailed code, the resend timer, password reset, account emails, and buttons, fields and dialogs. **Add your own:** when a page has a job that isn't here (checkout, search, onboarding, settings, data tables), research the standards and two or three big products, then write the pattern down in the same three parts, with sources.

### 7.1 Sign-up with an emailed code ("Check your email")

**The standard**
1. **Say what happened, where, and for how long:** "Enter the 6-digit code we sent to **name@example.com**. It works for 10 minutes." [GOV.UK, Confirm an email address]
2. **One code field, never per-digit boxes.** Boxes break autofill, paste and screen readers. A split field that pastes only one digit counts as forcing retyping (WCAG 3.3.8). [Chrome; WCAG 3.3.8; GOV.UK]
3. **The field's attributes:**
   - `type="text"`, `inputmode="numeric"`, `autocomplete="one-time-code"`, `spellcheck="false"`;
   - a visible label;
   - a hint linked with `aria-describedby`;
   - no `maxlength` or `pattern` that would reject "123 456".
   [web.dev; MDN; GOV.UK]
4. **Accept codes pasted with spaces or dashes,** and strip them out. Never block paste or autofill. [GOV.UK, Confirm a phone number; WCAG 3.3.8; OWASP]
5. **Size the field to the code.** It's as wide as 6 digits plus padding, with text at least 16 px, extra letter-spacing and a monospace font or tabular digits. GOV.UK's code field uses its `width-4` class with extra letter-spacing. [GOV.UK, Text input and Confirm a phone number; Chrome]
6. **A visible submit button, and Enter submits.** Never submit on the last digit without warning: that's WCAG failure F36 (SC 3.2.2). [W3C F36]
7. **Help from the start,** under the field or a "Didn't get the code?" line:
   - it can take a few minutes;
   - check spam or junk;
   - check or change the address;
   - send a new code.
   [GOV.UK phone; GOV.UK One Login; Google; Shopify]
8. **"Use a different email"** goes back to the form with the address filled in. [GOV.UK]
9. **Errors appear on the field, in words,** for each case: no code, wrong length, wrong code, expired, used, too many tries. They never say whether an account exists. [GOV.UK; OWASP]
10. **Behind the screen:**
    - 6 random digits;
    - a 10–15 minute life;
    - single use;
    - about 5 wrong tries per code;
    - resends don't reset the count;
    - one stated rule for older codes (GOV.UK keeps them working; GOV.UK One Login uses only the newest).
    [NIST; OWASP ASVS 5.0; GOV.UK]

**Words:** title "Check your email". Hint: "It works for 10 minutes. Not there? Check spam or junk." Button: **Create account** when this step creates the account, otherwise **Continue**. The step before it says **Continue**, never the same words as this step.

**Mistakes**
- Six boxes.
- Auto-submit.
- A full-width field for 6 digits.
- Help only after a resend.
- A button disabled until the code is complete (see §6).
- The same button words on the step before.

**Example (MST):** the page followed rules 2, 3, 4, 6, 8 and 9, but broke rules 1, 5 and 7. It also disabled the button and said **Create account** on both steps. Three of those breaks were the Designer's own design decisions (Part 1.4). After the fixes, the code field is 160 px wide, the expiry and the spam hint show from the start, the form's button says **Continue**, and the code step's button stays enabled and answers an early press with an error on the field.

### 7.2 Resend timer

**The standard**
1. **Show the wait in the control's own words** ("Send again in 0:27"), never as a grey link with no reason. When the wait ends, the words become "Send again". [Twilio; Microsoft Entra; Equalify example]
2. **Wait about 30 seconds after the first send,** and longer after later sends (Twilio: 30, 40, 60, 90, 120 s, then 10 min). Waits of 10 s (Auth0) to 90 s (Entra) are also in use. A 60 s first wait is within that range. [Twilio; Auth0; Entra]
3. **Cap sends per hour,** and say how long to wait: "Too many codes. Try again in 12 minutes." [NIST; OWASP]
4. **Screen readers hear "ready" once,** in a polite live region, not every second. [inferred from WCAG 4.1.3]
5. **The countdown uses tabular digits,** so the line doesn't jitter.
6. **After a resend,** confirm it beside the field ("New code sent") and empty the field.

**Example (MST):** passes rules 1, 3, 4, 5 and 6, with a first wait of 60 s. The countdown's digits are fixed-width (tabular figures), so the links beside it don't shift as the seconds change.

### 7.3 Forgot password: request and confirmation

**The standard**
1. **One field:** the email address (`type="email"`, `autocomplete="username"`, `spellcheck="false"`). **One action:** "Send reset link". Plus a link back to sign in. [GOV.UK, Email addresses; web.dev]
2. **The confirmation reads the same whether or not the account exists:** "If an account exists for **name@example.com**, we've sent a link to reset your password."
   - It says how long the link lasts;
   - gives the few-minutes and spam help;
   - offers a resend with a wait, and "Use a different email".
   [OWASP Forgot Password; ASVS 6.3.8]
3. **Never say "No account found"** anywhere in the flow. Keep timing the same either way, rate-limit, and never lock the account. [OWASP; ASVS]

### 7.4 New password, after the reset, and expired links

**The standard**
1. **The new-password page:**
   - one "New password" field with a **Show** / **Hide** button (`type="button"`, named "Show password");
   - `autocomplete="new-password"`, no `maxlength`, paste allowed;
   - a hidden username field for password managers;
   - the rule shown before typing, as a length only (at least 8, or 15 if the password is the only factor), with no composition rules; common or breached passwords refused with a specific error.
   [GOV.UK Password input; web.dev; NIST]
   OWASP asks for the password twice, and GOV.UK and web.dev say one field with Show. Pick one, write down why, and use it everywhere. (Example (MST): one field with Show, following GOV.UK.)
2. **After the reset:**
   - a screen says the password was changed (and that other devices were signed out, if they were);
   - the person goes to sign in with the email filled in, or is signed in. The choice is written down, and either way they end up where they were going;
   - a "Your password was changed" email goes out at once, with the time and a "This wasn't me" route;
   - every other reset link stops working.
   [OWASP; NIST §4.6; ASVS 6.3.7; Baymard]
3. **Expired, used or replaced links:**
   - name the case and the reason: "This link has expired. Links work for 1 hour.";
   - the main action is "Send a new link", with "Back to sign in" secondary;
   - no dead end and no error code.
   [GOV.UK, Confirm an email address; Shopify]

### 7.5 Account emails (sign-up code, reset, password changed, "you already have an account")

**The standard** (the main sources are GOV.UK's service manual, Postmark, Good Email Code, Litmus, the Email Markup Consortium, and recreations of Linear, Slack, Notion, Dropbox and AWS emails)
1. **One job per email.** The product's name is in the From name and the subject. The action and its expiry come first. It ends with a calm "If this wasn't you…" line and a way to get help. No marketing, no passwords, no link shorteners or tracking redirects.
2. **Layout:**
   - one fluid column, at most **600 px**;
   - text **left-aligned**, with only the code block (and sometimes the button) centred;
   - a small logo at the top, with alt text;
   - a short footer: help, why you got this, and who sent it;
   - a one-sentence preheader that adds to the subject;
   - the HTML well under Gmail's ~102 KB clipping limit;
   - a card around the content is optional.
3. **Type:**
   - a **system font stack** with an Outlook-only Arial fallback, because web fonts don't load in Gmail or Outlook;
   - body 16/24, secondary 14/20, footer 12–13, headings 20–24.

   A product's web fonts can't be relied on in email, so the email's look comes from colour, spacing and the logo, not the font.
4. **The code:**
   - **live text**, once, in its own labelled block: 28–36 px bold with 4–6 px letter-spacing, and the expiry right beside it;
   - never an image, a link, one cell per digit, or hidden characters (they get copied with the code);
   - **out of the subject and preheader by default,** because those show on lock screens.

   Gmail's "Copy code" card and Apple's Mail-to-Safari autofill give the speed without that exposure. Putting the code in the subject (Slack does) is a choice that needs a reason written in `design.md`, such as a short life and single use.
5. **The button:**
   - a real padded link (`<a>`), at least **44 px tall**, with one verb-first label;
   - padding that works in classic Outlook (mso padding or VML);
   - **a plain link or the code below it** as a fallback, and the full URL shown, on your own domain.
6. **Dark mode:**
   - Some clients leave the email alone (Apple Mail when the email sets its own colours, and Gmail web). Some partly invert it (Outlook.com, new Outlook, Outlook apps). Some fully invert it (Gmail iOS, classic Outlook on Windows).
   - Design the light version to survive inversion. Add a `color-scheme` meta tag, `prefers-color-scheme` and `[data-ogsc]` styles.
   - **A transparent logo needs a backing plate or a dark version.**
7. **Accessibility:**
   - `lang` and `dir` on `html` and on the wrapper;
   - `role="presentation"` on layout tables;
   - a `<title>` and one `h1`;
   - alt text, and live text, never text in pictures;
   - 4.5:1 contrast;
   - source order equal to reading order;
   - **a plain-text part.**
8. **"You already have an account"** exists so the sign-up page looks the same for new and existing addresses. It says someone tried to sign up with this address, and offers **Sign in** and **Reset password**.
9. **Check it** with screenshots of the built email:
   - at 600 px and phone width;
   - light and dark;
   - images off;
   - with a screen reader if possible;
   - and its size against the 102 KB limit.

   Apple Mail (about half of opens) and Gmail (about a quarter) matter most.

**Mistakes**
- A web font with no fallback.
- The code as an image or in cells.
- A button built from `<button>` or an image.
- No plain-text part.
- A transparent logo that disappears in dark mode.
- The code in the subject with no stated reason.
- Centred body text.

**Example (MST):** a script checked the four built account emails against these rules. They passed rules 1–3, 5–7 and 9, and rule 4 except the subject. Two items were open: the sign-up code was in the subject with no written reason, and `dir` was missing.

### 7.6 Buttons, fields and dialogs

The sources are Carbon, Atlassian, Shopify Polaris, Apple HIG, Material, GOV.UK, WCAG 2.2 and the WAI-ARIA Authoring Practices.

**Buttons**
1. **One primary (filled) button per page or section.** A dialog has its own. Apple allows one or two prominent buttons per view. Two filled buttons that compete is a finding. [Carbon; Atlassian; Polaris; Apple HIG]
2. **Labels:**
   - a verb first ("Create account", "Send reset link"), in sentence case;
   - no filler words and no full stop;
   - never cut off;
   - a dialog's primary repeats the title's verb ("Delete assessment"). [Carbon; Atlassian; Polaris; Apple]
3. **Same height and radius within a row**, never mixed sizes in a group. A button on a row with a field matches the field's height. [Carbon]
4. **Avoid disabled buttons,** especially in forms.
   - Keep the button pressable, and say what's missing with the field's error. Disabled buttons have poor contrast, are skipped by the keyboard and don't explain themselves.
   - While working, show a loading state instead: a spinner or "Checking…", the same width, and no double submit.
   - If one must be disabled, show the reason as visible text, never a tooltip.
   [GOV.UK, Button; Atlassian; Polaris; Apple]
5. **A destructive action** uses the danger colour, is never the default-focused button, and is never the primary. [Apple; APG]
6. **Icons in buttons:** one size (16–20 px), one gap (about 8 px) and one side across the app. The icon's and the label's centres line up within 1 px. An icon-only button has an accessible name and a tooltip. [Carbon; Polaris]
7. **Targets:** at least 24 × 24 CSS px (WCAG 2.5.8 AA). On touch screens, 44 × 44 (Apple) to 48 × 48 (Google), with about 8 px between targets. Padding counts toward the target. [WCAG; Apple; Google]

**Fields**
8. **The label above the field:** visible, in sentence case, with no colon. Never a placeholder used as a label. [GOV.UK, Text input]
9. **Hint and error in one consistent place, attached to their field.**
   - GOV.UK puts them between the label and the field. Many component libraries put them under the field. Either is fine if it's the same everywhere.
   - The field's border turns the error colour.
   - Long forms get an error summary at the top, using the same words.
   - Keep what the person typed. [GOV.UK, Error message]
10. **Error words** say what went wrong and how to fix it, in plain language, reusing the field's label. Never "invalid", "please", "sorry" or "oops". [GOV.UK]
11. **Size fields to their answer** when its length is known. Codes, postcodes and years get fixed widths; GOV.UK's width classes are 2, 3, 4, 5, 10 and 20 characters. A 6-character code never stretches across the card. [GOV.UK, Text input]
12. **Attributes:**
    - `autocomplete` where the purpose matches (WCAG 1.3.5);
    - no `maxlength`;
    - 16 px or more in phone fields, so iPhones don't zoom;
    - the field's edge at least 3:1 against its background (WCAG 1.4.11).
    [GOV.UK; WCAG]

**Dialogs**
13. **Every dialog has:**
    - a visible title (`aria-labelledby`) and a close (×) button;
    - **Esc** to close;
    - focus kept inside (Tab wraps) and returned to the button that opened it;
    - actions at the bottom right, the secondary on the left and the primary on the right.
    [Atlassian; WAI-ARIA APG]
14. **Long content** scrolls inside the dialog, with the title and actions staying visible, and nothing scrolls sideways at 320 px. For a destructive step, focus starts on the safest option. [APG; Atlassian]
15. **Use dialogs sparingly:** for short, urgent tasks, never for complex tasks or big tables. [Atlassian]

**Example (MST):** the trial found three breaks on the sign-up pages:
- both steps disabled **Create account** until the input was complete (rule 4);
- the code field was full width (rule 11);
- the show-password button was 40 px on touch screens (rule 7).
