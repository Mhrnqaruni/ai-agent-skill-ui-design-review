> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Appendix C — Glossary

| Term | Meaning here |
|---|---|
| **Owner** | The human who runs the agent team, sets direction and taste, and judges what's finished. |
| **Coordinator, Manager** | The agent that plans the work, hands out tasks and relays results between agents. |
| **Designer agent** | The agent that writes the design before the build and verifies every built page with the gate. It doesn't write product code. |
| **The gate** | The fixed method every new or changed page passes before a PASS (Part 5). |
| **Touched page** | Any page the current work changes, in any way. The whole page is in scope, not only the changed lines. |
| **State** | One situation of a page: resting, focused, error, loading, empty, a dialog open, arriving from an invitation, after a countdown, and so on. |
| **View** | One width × one theme × one state, captured once. |
| **Development app** | The non-production copy of the product where the team builds and checks. |
| **Build copy** | A byte-identical copy of the build folder the development server serves, served from disk during capture so every picture belongs to a known build (Part 6.1). |
| **Stub** | A canned answer to one server request, given inside the capture script, so no real email, payment, AI call or data write happens. |
| **Made-up data** | Names, addresses and passwords invented for the capture, such as `test.teacher@example.org`. Never real ones. |
| **Device scale factor (DSF) 2** | Pictures saved at twice the CSS size: 1 CSS px = 2 image px. |
| **Touch emulation** | Capturing phones and tablets as touch devices, so touch-only CSS applies. |
| **Reduced motion** | The operating system setting the capture emulates, so animations show their designed still frame. |
| **Crop, tile** | A cut-out of a picture: a crop around one component (for the detail inspector), or a square tile of a full page. |
| **Contact sheet** | One image holding many labelled pictures, for opening many at once (Part 6.10). |
| **Lead** | Something a measuring script flags. It becomes a finding only when the picture confirms it. |
| **Finding** | A verified problem, with severity, evidence and an exact fix. |
| **P1, P2, P3** | Severity. P1: fails its job, misleads, loses work or blocks a task. P2: reads unfinished, confuses or breaks the hierarchy. P3: polish. |
| **taste:** | A label on a finding that is a preference rather than a defect, so it can be declined without debate. |
| **Exact fix** | A fix an engineer can apply without a question: a token, a px value, a weight, the new words, or "delete". |
| **Blind critic** | A fresh subagent with no memory and no context, given only pictures and a brief. |
| **First-time user critic** | A blind critic who does a five-second test, then the page's task, and lists what confuses (Part 5.7). |
| **Detail inspector** | A blind critic who checks 2x crops for alignment, spacing, type and polish (Part 5.7). |
| **Five questions** | Reason, first look, emphasis, consistency, simpler and better: asked of every element (Part 5.7). |
| **Five-second test** | Looking at a page for five seconds, then saying what it's for and what to do first. |
| **Verdict on a claim** | Real (new or older), understated, stale build, artifact, by design, wrong, taste, reasonable disagreement, or a question (Part 5.8). |
| **Built equals tried** | The built page's pictures are pixel-identical to the pictures of the fix you tried before recommending it (Part 6.9). |
| **Nothing else moved** | Between two runs, every difference in pictures and measured boxes is an expected one (Part 6.9). |
| **Tap area** | The area that responds to a tap or click, which can be bigger than what's drawn. |
| **Tap probe** | Asking the page which element is under a point, to test where a tap lands (Part 6.4). |
| **Focus ring air** | The space between a keyboard focus ring and the text or underline inside it, measured from pixels (Part 6.5). |
| **Near-miss edge** | An element 0.75–4 px off a line its neighbours share: invisible at full size, obvious at 2x. |
| **Widow** | A heading or short paragraph whose last line is one word. |
| **Phrase split** | A line break inside a phrase that belongs together ("Sign / in", "4 / more tries"). |
| **Token** | A named design value (a colour, a size, a space) defined once and used everywhere. |
| **Standard pattern** | The way standards and big products solve a page's job, written down with sources (Part 7). |
| **`design.md`** | The Designer's design document for a piece of work, written before the build (Part 11.6). |
| **Record** | The written result of one gate round, in the work's folder (Part 11.4). |
| **WCAG 2.2 AA** | The web accessibility standard most products target; the rule numbers in this handbook (1.4.10, 2.5.8 and so on) refer to it. |
