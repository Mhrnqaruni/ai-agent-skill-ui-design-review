> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Appendix B — References

Every source the research used, collected on 12 December 2026 and grouped by topic: **423 sources**, 181 of them marked ★ because the research's synthesis report cites them. Each source appears once, with what it supports. Different pages on one site are separate entries. Links were copied as found; a few looked malformed and were kept as written.

### A. AI design-review agents, skills and plugins

62 sources, 23 starred.

- ★ **Anthropic (blog)**: Improving frontend design through skills. 12 Nov 2025. https://www.claude.com/blog/improving-frontend-design-through-skills
  Used for: Blames distributional convergence (safe, common patterns dominate training data); typography guidance alone gave a large improvement; the model drifted back to favourites such as Space Grotesk, so an instruction to vary choices was added; evidence is side-by-side screenshots only, with no metrics. Cited in: synthesis report; AI-agents note.
- ★ **Anthropic (GitHub raw file)**: frontend-design SKILL.md (after the Sep 2026 update). https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md
  Used for: One font family, or two that clearly contrast, chosen on purpose (no typefaces named any more); line length under about 80 characters; no all-caps labels; remove one ornament before finishing; copy in the user's words with errors that say what went wrong and how to fix it; sentence case, which conflicts with Vercel's Title Case. Cited in: synthesis report; AI-agents note.
- ★ **Ben Shumaker (Repaint CEO) on dev.to**: A Picture Is Worth a Thousand Tokens. 14 Apr 2026. https://dev.to/benshumaker/a-picture-is-worth-a-thousand-tokens-lif
  Used for: Reference images were the first input to break a model's default layouts; examples beat vague adjectives. A screenshot self-critique loop ran about 20 minutes, cost about $10, plateaued quickly and missed an unreadable button. Cited in: synthesis report; AI-agents note.
- ★ **claudeskills.info (secondsky/claude-skills directory)**: design-review skill, a derivative of the OneRedOak method. Directory shows 25 Jul 2026; SKILL.md says 20 Nov 2025. https://claudeskills.info/skills/secondsky/claude-skills/design-review/
  Used for: Copies the phases (numbered 0-7) and the 1440 / 768 / 375 px viewports; Playwright MCP first with a Puppeteer fallback; contrast 4.5:1 for text and 3:1 for UI; Blocker / High / Medium / Nitpick. MIT; 259 stars (probably the whole repo). Cited in: synthesis report; AI-agents note.
- ★ **Figma**: Figma MCP server: add custom rules. https://developers.figma.com/docs/figma-mcp-server/add-custom-rules/
  Used for: Keep UI components in the design-system folder and avoid inline styles; treat MCP output (usually React and Tailwind) as a reference; reuse tokens and components; validate 1:1 against Figma before calling work done; a create_design_system_rules tool drafts a first rules file. Cited in: synthesis report; AI-agents note.
- ★ **GitHub API**: Repo facts for Impeccable. Read 12 Dec 2026. https://api.github.com/repos/pbakaus/impeccable
  Used for: Apache-2.0; 125,609 stars; 7,643 forks; 114 open issues; created 16 Nov 2025; last push 12 Dec 2026. Evidence that it changes almost daily. Cited in: synthesis report; AI-agents note.
- ★ **GitHub API**: Repo facts for OneRedOak/claude-code-workflows. Read 12 Dec 2026. https://api.github.com/repos/OneRedOak/claude-code-workflows
  Used for: MIT; 3,929 stars (report: about 3,900); 557 forks; 10 open issues; created 12 Aug 2025; last push 9 Oct 2026; not archived. Cited in: synthesis report; AI-agents note.
- ★ **Hacker News**: LLM UI smells gist thread. About 7 Dec 2026; 1,159 points, 368 comments. https://news.ycombinator.com/item?id=50783703
  Used for: A terse list stopped only the listed items; adding the reasoning behind each rule let agents catch related problems; generic "avoid AI-isms" instructions did little; a "taste" prompt reportedly worked; nothing yet replaces human taste. Cited in: synthesis report; AI-agents note.
- ★ **Hacker News**: Practitioners' thread on AI front-end quality (item 47738864). https://news.ycombinator.com/item?id=47738864
  Used for: "AI is a floor raiser, not a ceiling raiser"; screenshot loops help but plateau and miss defects; generic "avoid slop" instructions do little and can backfire; MUI and Mantine output still came out rough; humans keep the final polish. Cited in: synthesis report; AI-agents note.
- ★ **Hacker News**: Tells of a Slop UI. About late Sep 2026; 386 points, 244 comments. https://news.ycombinator.com/item?id=49867038
  Used for: Commenters added all-caps labels, middle-dot dividers, emoji and badges, scroll fade-ins, carousels, cards inside cards and pointless dashboards. Fixes were an explicit palette, banned gradients, drafting copy before UI code and short positive examples; a ban on purple elephants backfired by making the model mention them. Cited in: synthesis report; AI-agents note.
- ★ **Impeccable (GitHub raw file)**: audit.md. https://raw.githubusercontent.com/pbakaus/impeccable/main/skill/reference/audit.md
  Used for: Health score out of 20 (18-20 excellent, 14-17 good, 10-13 acceptable, 6-9 poor, 0-5 critical); severities P0 blocking, P1 major (including WCAG AA failures; fix before ship), P2 minor, P3 polish; seven report sections. Cited in: synthesis report; AI-agents note.
- ★ **Impeccable (GitHub raw file)**: critique.md. https://raw.githubusercontent.com/pbakaus/impeccable/main/skill/reference/critique.md
  Used for: Runs two isolated subagents so the assessments are independent (a sequential run is flagged as degraded); uses browser inspection and screenshots when available; report has a Design Health Score, Priority Issues, Persona Red Flags and a Since Last Run section. Cited in: synthesis report; AI-agents note.
- ★ **Impeccable (project site)**: Impeccable skill: commands, detector and tiers. https://impeccable.style
  Used for: 26 commands (critique, audit, polish and more); a 63-rule anti-pattern detector (for example italic serif display type, nested cards) that runs as a CLI with exit codes, a Chrome extension and an agent hook with no model call; PRODUCT.md and DESIGN.md context files; paid Pro tier; works with Claude Code, Codex CLI, Copilot, Gemini CLI and others. Cited in: synthesis report; AI-agents note.
- ★ **Latent Space**: Skill engineering and design (page slug skill-engineering-design; title not given in the notes). https://latent.space/p/skill-engineering-design
  Used for: Paul Bakaus, Impeccable's author, puts AI at roughly four-fifths of the design work with humans owning the last fifth; Impeccable began as an add-on to Anthropic's frontend-design skill; designers got better results than engineers with the same model; unguided "bolder" requests produce gradients, neon and glass. Cited in: synthesis report; AI-agents note.
- ★ **nextlevelbuilder (GitHub)**: ui-ux-pro-max-skill. https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
  Used for: 80 styles, 194 palettes, 74 font pairings, 141 UX guidelines and 34 landing patterns; npm CLI installs for 26 targets; paid Premium tier; MIT; pushed 12 Dec 2026. Built to pick a style from scratch, so an app with an existing design system gains little and takes on a Python and npm runtime. Cited in: synthesis report; AI-agents note.
- ★ **OneRedOak (GitHub raw file)**: design-principles-example.md. https://raw.githubusercontent.com/OneRedOak/claude-code-workflows/main/design-review/design-principles-example.md
  Used for: Seven sections; values: 8 px base unit, spacing scale 4/8/12/16/24/32, H1 32 px, body 14-16 px at line height 1.5-1.7, radii 4-6 px (small) and 8-12 px (medium), animation 150-300 ms. It states no contrast ratio. Cited in: synthesis report; AI-agents note.
- ★ **OneRedOak (GitHub raw file)**: design-review CLAUDE.md snippet. https://raw.githubusercontent.com/OneRedOak/claude-code-workflows/main/design-review/design-review-claude-md-snippet.md
  Used for: Two tiers: a quick visual check after every front-end change (open each affected page with Playwright, compare with the principles, save a 1440 px full-page screenshot, read the console) and the full design-review subagent after major UI features and before pre-merge review. Cited in: synthesis report; AI-agents note.
- ★ **OneRedOak (GitHub raw file)**: design-review-agent.md. https://raw.githubusercontent.com/OneRedOak/claude-code-workflows/main/design-review/design-review-agent.md
  Used for: Agent named design-review on the sonnet model; triggers on PRs that change UI and needs a live preview; about 24 Playwright MCP tools plus Edit, Write and Bash; "Live Environment First"; says to describe the user effect, not the CSS fix; triage [Blocker], [High-Priority], [Medium-Priority], [Nitpick]; checks include 4.5:1 contrast. Cited in: synthesis report; AI-agents note.
- ★ **OpenAI**: Designing delightful frontends with GPT-5.4. No date shown. https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4
  Used for: Set tokens first, give a reference screenshot or mood board, use real copy, verify with Playwright on desktop and mobile, and iterate. Same recipe as the community sources. Cited in: synthesis report; AI-agents note.
- ★ **Vercel**: Web Interface Guidelines (web page). No date shown. https://vercel.com/design/guidelines
  Used for: Rules with explicit numbers: hit targets at least 24 px (44 px on mobile); mobile input font at least 16 px; wait about 150-300 ms before a spinner and keep it 300-500 ms; motion over 5 s needs a pause control; nudge +-1 px when geometry is right but looks off; POST, PATCH and DELETE under 500 ms; layered shadows use at least two layers. Cited in: synthesis report; AI-agents note.
- ★ **Vercel Labs (GitHub raw file)**: web-design-guidelines command.md (bundled rules). https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/references/command.md
  Used for: Checklist groups with rules such as tabular-nums for figures, text-wrap: balance on headings, min-width: 0 on flex children, reduced motion and color-scheme for dark mode; output as file:line findings under file headings, terse, clean files marked pass; requires Title Case for headings and buttons, which conflicts with Anthropic's sentence case. Cited in: synthesis report; AI-agents note.
- ★ **Vercel Labs (GitHub raw file)**: web-design-guidelines SKILL.md (v1.1.0). https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md
  Used for: Reads a bundled rules snapshot pinned to one upstream commit with a SHA-256 checksum, is told not to fetch rules from the network and returns terse file:line findings; maintainers update the snapshot by hand. Cited in: synthesis report; AI-agents note.
- ★ **wmedia.es**: Claude Code frontend-design skill (tip). 20 May 2026, updated 25 Aug 2026. https://wmedia.es/en/tips/claude-code-frontend-design-skill
  Used for: A generic prompt still produced Inter on a purple gradient with identical cards; with the skill and a generic prompt typography improved but the output stayed forgettable. The main lever is a specific brief (audience, aesthetic, things to avoid, technical limits). Cited in: synthesis report; AI-agents note.
- **Anthropic (GitHub raw file)**: frontend-design LICENSE.txt. https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/LICENSE.txt
  Used for: Apache License 2.0 for skills/frontend-design; the skill is markdown only. Cited in: AI-agents note.
- **Anthropic (GitHub)**: anthropics/skills repository. https://github.com/anthropics/skills
  Used for: 207.2k stars and 24.3k forks; warns that the skills are demonstration and education material, that Claude's behaviour may differ, and to test them before relying on them. frontend-design is Apache-2.0 and markdown-only, changed in Jun and Sep 2026, and installs with /plugin marketplace add anthropics/skills. Cited in: AI-agents note.
- **birep (GitHub gist)**: LLM UI smells and how to avoid them. Shown dated 12 Dec 2026; HN thread 50783703 about 5 days old (1,159 points, 368 comments). https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb
  Used for: Groups tell-tale smells: fake technical signals (monospace eyebrow tags, pulsing badges, fake telemetry), decorative chrome (cards inside cards, emoji), colour defaults (purple, aurora) and copy that leaks build context. Fixes: labels only for real machine output, badges only for errors or live sync, a spacing and type scale instead of boxes, a neutral palette with one accent, and reading every string as the end user would. Cited in: AI-agents note.
- **Brian Greenbaum (Substack)**: Portable design systems (seen via search summary). https://briangreenbaum.substack.com/p/portable-design-systems
  Used for: One markdown file with colour, type, spacing and radius tokens, components and copy rules, usable across code-generation tools; good for tokens and common components, poor for bespoke ones. Cited in: AI-agents note.
- **claudepluginhub (technickai)**: ai-coding-config design-reviewer agent (seen via search summary). https://www.claudepluginhub.com/agents/technickai-core-plugins-core/agents/design-reviewer
  Used for: Returns findings to an orchestrating model that removes duplicates across several reviewers. Cited in: AI-agents note.
- **Cursor**: Rules docs (seen via search summary). https://cursor.com/docs/rules
  Used for: Rules are .mdc files in .cursor/rules with YAML headers (globs, alwaysApply); globs can load token rules only when .tsx UI files are edited; keep them in version control. Cited in: AI-agents note.
- **DEV (turingsoracle)**: Mastering Impeccable: AI skill design for frontend architecture (seen via search summary). https://dev.to/turingsoracle/mastering-impeccable-ai-skill-design-for-frontend-architecture-lbe
  Used for: An earlier write-up counted 58 rules and 23 commands; a later count is 63 rules and 26 commands, so Impeccable's counts change often. Cited in: AI-agents note.
- **dev.to (alanwest)**: How to fix the AI-generated look in your frontend (seen via search summary). https://dev.to/alanwest/how-to-fix-the-ai-generated-look-in-your-frontend-1ahh
  Used for: Give example screens plus a settled type scale, spacing and corner rules, real copy and one focal point per view. Cited in: AI-agents note.
- **envs.net (volpe)**: Slightly reducing the sloppiness of AI generated front end (blog post behind HN thread 48504912). About Jun 2026. https://envs.net/~volpe/blog/posts/reduce-slop.html
  Used for: The author prompted with named UI styles (Qt, GTK, Windows 11, macOS HIG, Material) and found that naming a style changed the feel. Cited in: AI-agents note.
- **Figma**: Skill: create design-system rules (seen via search summary). https://developers.figma.com/docs/figma-mcp-server/skill-create-design-system-rules
  Used for: Rule-file targets per tool: CLAUDE.md (or .claude/rules/) for Claude Code, AGENTS.md for Codex, .cursor/rules/figma-design-system.mdc for Cursor. Cited in: AI-agents note.
- **Figma (blog)**: The benefits of Code Connect in MCP (seen via search summary). https://figma.com/blog/the-benefits-of-code-connect-in-mcp
  Used for: Code Connect maps Figma components to code counterparts so the agent inserts a real library snippet instead of improvising; benchmarked on two React design systems (figures not captured). Cited in: AI-agents note.
- **GitHub API**: Commit history of anthropics/skills, frontend-design SKILL.md. Read 12 Dec 2026. https://api.github.com/repos/anthropics/skills/commits?path=skills/frontend-design/SKILL.md&per_page=6
  Used for: Change dates: moved 1 Dec 2025; updated 4 Dec 2025; "Update frontend-design skill" (#1293) 9 Jun 2026; update to avoid generic design defaults (#1713) 3 Sep 2026. Shows the skill changed in 2026 and names no fonts now. Cited in: AI-agents note.
- **GitHub API**: Repo facts for google-labs-code/design.md. Read 12 Dec 2026. https://api.github.com/repos/google-labs-code/design.md
  Used for: Apache-2.0; 29,926 stars; 47 open issues; created 10 Apr 2026; last push 10 Dec 2026. Cited in: AI-agents note.
- **GitHub API**: Repo facts for microsoft/playwright-mcp. Read 12 Dec 2026. https://api.github.com/repos/microsoft/playwright-mcp
  Used for: Apache-2.0; 40,937 stars; created 21 Mar 2025; last push 11 Dec 2026; not archived. Supports keeping Playwright MCP as the capture layer for review agents. Cited in: AI-agents note.
- **GitHub API**: Repo facts for ui-ux-pro-max-skill. Read 12 Dec 2026. https://api.github.com/repos/nextlevelbuilder/ui-ux-pro-max-skill
  Used for: MIT; 162,795 stars; 17,088 forks; 90 open issues; created 30 Nov 2025; last push 12 Dec 2026. Star count signals a fast-moving dependency, not fit. Cited in: AI-agents note.
- **GitHub API**: Repo facts for vercel-labs/agent-skills. Read 12 Dec 2026. https://api.github.com/repos/vercel-labs/agent-skills
  Used for: 35,836 stars; 3,142 forks; 217 open issues; created 8 Dec 2025; last push 11 Dec 2026; licence field null, so no licence detected. Cited in: AI-agents note.
- **GitHub API**: Repo facts for vercel-labs/web-interface-guidelines. Read 12 Dec 2026. https://api.github.com/repos/vercel-labs/web-interface-guidelines
  Used for: MIT; 1,390 stars; 94 forks; 4 open issues; created 10 Sep 2025; last push 5 Oct 2026. Cited in: AI-agents note.
- **Google Labs (GitHub raw file)**: DESIGN.md specification (seen via search summary). https://raw.githubusercontent.com/google-labs-code/design.md/main/docs/spec.md
  Used for: Came from Google's Stitch tool; tokens in YAML front matter are authoritative and the Markdown body holds the rationale; a lint command (npx @google/design.md) reports dangling token references and colour pairs that fail WCAG contrast; exports a Tailwind theme or W3C DTCG JSON. Cited in: AI-agents note.
- **Hacker News**: Slightly reducing the sloppiness of AI generated front end. About Jun 2026; 219 points, 136 comments. https://news.ycombinator.com/item?id=48504912
  Used for: Naming a UI style changed the feel; help came from anchoring to Apple's guidelines, specific prompts, a fixed component library and reference screenshots; some said the frontend-design skill with Opus helped, sceptics called it unproven marketing. Failures: overflowing text and pages that broke on mobile. Cited in: AI-agents note.
- **Hacker News (user comments, dweldon)**: One commenter's tips on frontend-design (seen via search summary). No date shown. https://news.ycombinator.com/threads?id=dweldon
  Used for: Main tip: install the frontend-design plugin and ask for about five design variants. Cited in: AI-agents note.
- **hereticpleb (blog)**: 10 tells of slop (article behind the "Tells of a Slop UI" HN thread 49867038). About late Sep 2026 (HN thread: 386 points, 244 comments). https://hereticpleb.vercel.app/blog/10-tells-of-slop
  Used for: Tells: leftover development context in UI copy, double-slash separators, gratuitous gradients and font swaps, glass effects, "fingernail" edges and coloured boxes. Fixes reported: explicit style rules, drafting copy before UI code, short positive examples instead of long bans; banning a thing made models mention it. Cited in: AI-agents note.
- **morphllm.com**: Cursor rules best practices (seen via search summary). https://www.morphllm.com/cursor-rules-best-practices
  Used for: Cursor rules are .mdc files in .cursor/rules with YAML headers (globs, alwaysApply); globs can load token rules only when .tsx UI files are edited; keep rules in version control. Cited in: AI-agents note.
- **MUI**: MUI MCP docs (seen via search summary). https://mui.com/material-ui/getting-started/mcp/
  Used for: The official @mui/mcp server grounds answers in current MUI docs; add it with claude mcp add mui-mcp -- npx -y @mui/mcp@latest (an unpinned npx install); its useMuiDocs tool returns doc links and summaries for named packages. Cited in: AI-agents note.
- **nerdy.dev**: Why AI sucks at front end. https://nerdy.dev/why-ai-sucks-at-front-end
  Used for: Five causes: dated training data, no real visual feedback (it predicts rather than renders), missing design intent, an environment it cannot control, and weak custom animation, ARIA and performance. Mitigations: AI for standard patterns, hand-build bespoke work, specify up front, ask for modern CSS, distrust "done" claims. Cited in: AI-agents note.
- **OneRedOak (GitHub raw file)**: design-review slash command. https://raw.githubusercontent.com/OneRedOak/claude-code-workflows/main/design-review/design-review-slash-command.md
  Used for: Inlines git status, changed file names and the diff against the merge base, then hands the change set to the design-review agent; the report is the whole reply and no file is saved. Reported frontmatter quirks were not verified. Cited in: AI-agents note.
- **OneRedOak / Patrick Ellis (GitHub)**: claude-code-workflows repository. https://github.com/OneRedOak/claude-code-workflows
  Used for: MIT; 3,929 stars, 557 forks, 10 open issues; created 12 Aug 2025; last push 9 Oct 2026; not archived. Also holds code-review and security-review workflows and links a design-review video tutorial. Cited in: AI-agents note.
- **OneRedOak / Patrick Ellis (GitHub)**: design-review folder. Last push 9 Oct 2026. https://github.com/OneRedOak/claude-code-workflows/tree/main/design-review
  Used for: Markdown only: README, design-principles-example, design-review-agent, CLAUDE.md snippet and slash command. Reviews run on PRs or via /design-review, test the live UI through Playwright MCP, judge against WCAG AA+, and expect principles in CLAUDE.md. Cited in: AI-agents note.
- **OpenAI**: Codex use case: frontend designs (seen via search summary). https://developers.openai.com/codex/use-cases/frontend-designs
  Used for: Tells users to enable a Playwright skill and resize the browser to check layouts at different breakpoints. Cited in: AI-agents note.
- **Recapio (video digest)**: Turn Claude Code into your own UI designer with Playwright MCP subagents (digest of a Patrick Ellis video). https://recapio.com/digest/turn-claude-code-into-your-own-incredible-ui-designer-using-playwright-mcp-subagents-by-patrick-elli
  Used for: Secondhand: a main design reviewer calls specialist reviewers, for example a mobile designer, and merges their feedback into one report. Cited in: AI-agents note.
- **recca0120 (blog)**: Walkthrough of the web-design-skill (seen via search summary). 25 Apr 2026. https://recca0120.github.io/en/2026/04/25/web-design-skill-claude-design/
  Used for: ConardLi's web-design-skill carries an anti-cliche blocklist that names purple-pink-blue gradient backgrounds. Cited in: AI-agents note.
- **SaaSUI**: SaaS UI looks AI-generated (title taken from the address). https://www.saasui.design/blog/saas-ui-looks-ai-generated
  Used for: Uniform card grids blur the difference between key metrics and vanity stats. Cited in: AI-agents note.
- **samsen-knowledge**: Automated design review with Playwright MCP (seen via search summary). https://samsen-knowledge.pages.dev/external/claude-code/automated-design-review-playwright-mcp
  Used for: Three prerequisites for a screenshot-critique loop: Playwright MCP started with --isolated, a hook that keeps the agent on localhost, and a running dev server. Cited in: AI-agents note.
- **sharedcontext.ai (oyusypenko)**: creo-design-review subagent (seen via search summary). https://sharedcontext.ai/agents/external/oyusypenko/creo-design-review
  Used for: Covers responsive testing and needs a dev server already running. Cited in: AI-agents note.
- **skills.sh (directory)**: frontend-design listing in the claude-plugins-official marketplace. https://www.skills.sh/anthropics/claude-plugins-official/frontend-design
  Used for: A directory lists the frontend-design plugin in the claude-plugins-official marketplace; the same guidance ships as a Claude Code plugin at anthropics/claude-code plugins/frontend-design. Cited in: AI-agents note.
- **skills.sh (directory)**: Impeccable audit command listing (seen via search summary). https://www.skills.sh/pbakaus/impeccable/audit
  Used for: Some third-party copies of these commands use Critical / High / Medium / Low instead of P0-P3, so severity labels differ between forks. Cited in: AI-agents note.
- **Trilogy AI (Substack)**: Fixing visual AI slop. https://trilogyai.substack.com/p/fixing-visual-ai-slop
  Used for: Symptoms: purple gradients, glass panels, repeated card grids, big empty heroes. What worked: agent skills, a DESIGN.md with tokens plus rationale (linted), OKLCH colours and a mandatory critique-and-revise cycle; no controlled comparison, and taste and review are still needed. Cited in: AI-agents note.
- **Vercel Labs (GitHub)**: agent-skills repository. https://github.com/vercel-labs/agent-skills
  Used for: Named in the install command for the web-design-guidelines skill (npx skills add ... --skill web-design-guidelines); described as Vercel's official skill collection. Installing through npx skills add runs an npm package. Cited in: AI-agents note.
- **Vercel Labs (GitHub)**: web-interface-guidelines repository. https://github.com/vercel-labs/web-interface-guidelines
  Used for: MIT; files are README (the guidelines), AGENTS.md (copied into a project so agents follow the rules), command.md, install.sh and LICENSE. Its "Vercel-specific" section reflects Vercel's brand and is not universal; no individual author is named. Cited in: AI-agents note.
- **YouTube (video tutorial linked from the OneRedOak repo)**: Design-review video tutorial by Patrick Ellis. Video date not verified. youtube.com/watch?v=xOO8Wt_i72s
  Used for: Linked from the OneRedOak repo page; a secondhand digest says a main design reviewer calls specialist reviewers and merges their feedback. Written in the notes without https:// (kept as written). Cited in: AI-agents note.

### B. Design QA practice and design systems (checklists, spacing, type, buttons, forms, dialogs, responsive, dark mode)

56 sources, 36 starred.

- ★ **Android Developers (Google)**: Material Design 3 in Compose. https://developer.android.com/develop/ui/compose/designsystems/material3
  Used for: 15 type styles (its example keeps five) and two weights, Regular and Medium; every default line height is a multiple of 4 (64, 52, 44, 40, 36, 32, 28, 24, 20, 16); emphasis runs from extended FAB to filled to text button; five corner sizes (4, 8, 12, 16, 24 dp in the example); elevation shown with tonal colour. Cited in: synthesis report; design-QA note.
- ★ **Android Developers (Google)**: Use window size classes. https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes
  Used for: Widths of 600-839 dp hold 93.73% of tablets in portrait and 840-1199 dp hold 97.22% of tablets in landscape; test especially at compact, medium and expanded and optimise expanded first. Phones in landscape are medium width but compact height (under 480 dp), so two-pane layouts are impractical there. Cited in: synthesis report; design-QA note.
- ★ **Apple**: Human Interface Guidelines: Buttons. https://developer.apple.com/design/human-interface-guidelines/buttons
  Used for: Title-style capitals for button labels (web systems use sentence case); one or two prominent buttons per view; show the preferred choice by style, not size; about 10 px padding on macOS image buttons; a changed label such as "Checking out..." for slow actions; 44x44 pt touch target; custom backgrounds can hide the hierarchy. Cited in: synthesis report; design-QA note.
- ★ **Apple**: Human Interface Guidelines: Dark Mode. https://developer.apple.com/design/human-interface-guidelines/dark-mode
  Used for: Both modes must look good, tested with Increase Contrast and Reduce Transparency; contrast at least 4.5:1 and 7:1 for small text in custom colours; brighter surfaces for elevated content such as sheets and popovers; follow the system instead of an app-specific appearance setting. Cited in: synthesis report; design-QA note.
- ★ **Atlassian Design System**: Button usage. https://atlassian.design/components/button/usage
  Used for: One primary button per page or section; sentence case and verb first; avoid disabled buttons, especially in forms (keyboards skip them, they do not explain themselves, never add tooltips); main action far right in right-aligned groups such as dialogs. Cited in: synthesis report; design-QA note.
- ★ **Atlassian Design System**: Elevation foundations. https://atlassian.design/foundations/elevation
  Used for: Levels sunken, default, raised, overlay. The dark theme shows elevation with lighter surfaces because shadows are hard to see; check UI contrast on overlay surfaces in dark mode and do not assume light-mode accessibility carries over. Cited in: synthesis report; design-QA note.
- ★ **Atlassian Design System**: Modal dialog usage. https://atlassian.design/components/modal-dialog/usage
  Used for: Use sparingly for urgent tasks; title set as an h1; primary button repeats the title's verb and sits bottom right; header close button; Esc and backdrop click close; focus starts on the close button or title and returns to the trigger. Cited in: synthesis report; design-QA note.
- ★ **Atlassian Design System**: Spacing foundations. https://atlassian.design/foundations/spacing
  Used for: 8 px base unit; tokens 0, 2, 4, 6, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80 px. Principles: like items get uniform spacing, nearness implies relatedness, small optical deviations are allowed. Cited in: synthesis report; design-QA note.
- ★ **Butterick's Practical Typography**: Summary of key rules. https://practicaltypography.com/summary-of-key-rules.html
  Used for: Web body text 15-25 px, line spacing 120-145% of the size, 45-90 characters a line; bold and italic rare and never combined; all caps under one line with 5-12% letterspacing; centre text rarely; indent or space between paragraphs, not both. Cited in: synthesis report; design-QA note.
- ★ **caniuse**: text-wrap: pretty support. Dec 2026. https://caniuse.com/wf-text-wrap-pretty
  Used for: Chrome and Edge 117+, Safari 26.0+, no Firefox version, so a widow check must inspect rendered lines rather than the stylesheet. Cited in: synthesis report; design-QA note.
- ★ **Chrome for Developers**: Precise text alignment. https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/precise-text-alignment
  Used for: Text in buttons and badges sits low or high because fonts carry half-leading; text-box: trim-both cap alphabetic removes it so equal padding looks equal (optical centring, with +-1 px icon nudges allowed). Cited in: synthesis report; design-QA note.
- ★ **Creator Economy (interview with Stripe's head of design, Katie Dill)**: How Stripe crafts quality products. 6 Oct 2024. https://creatoreconomy.so/p/how-stripe-crafts-quality-products-katie-dill
  Used for: Quality = utility, usability and craft or beauty; "minimum viable quality"; about 15 essential journeys walked each quarter and rated red to green on a company scoreboard; friction logs that cover emails and links; leaders will delay a launch. Cited in: synthesis report; design-QA note.
- ★ **DEV (railsdesigner)**: Mathematical and optical alignment in visual UI design. 12 Nov 2024. https://dev.to/railsdesigner/mathematical-and-optically-alignment-in-visualui-design-16j7
  Used for: Asymmetric icons such as a play triangle look off-centre when mathematically centred and need a nudge against their visual weight. Cited in: synthesis report; design-QA note.
- ★ **GitLab Docs**: Design and user interface changes. https://docs.gitlab.com/development/contributing/design/
  Used for: The author adds before-and-after screenshots or videos and the UX label; a product designer reviews. The checklist covers states (hover, focus, selected, disabled, loading, error, empty, sparse, data-heavy), the same content and actions at every breakpoint, dark mode and WCAG 2.1 AA; deliberate departures are filed as "Deferred UX" issues. Cited in: synthesis report; design-QA note.
- ★ **GitLab Handbook**: Issue Triage. https://handbook.gitlab.com/handbook/product-development/how-we-work/issue-triage/
  Used for: Severity S1-S4: unclear UI instructions that lead to irreversible changes are S1; poor usability is S1 and a small cosmetic issue S4, with incorrect colours and misalignment as S4 examples. Bug targets: S1 about 30 days, S2 about 60, S3 about 90, S4 more than 120 days (beyond three releases). Cited in: synthesis report; design-QA note.
- ★ **Google Accessibility Help**: Touch target size. https://support.google.com/accessibility/android/answer/7101858
  Used for: Touch targets of at least 48x48 dp (about 9 mm), separated by 8 dp or more; padding around a small icon counts toward the target. Cited in: synthesis report; design-QA note.
- ★ **GOV.UK (content style guide)**: A to Z style guide (seen via search summary). https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/
  Used for: Bans italics and keeps bold rare, using it for on-screen labels in instructions rather than general emphasis; the Design System allows sparing bold for critical information in transactional services. Cited in: synthesis report; design-QA note.
- ★ **GOV.UK Design System**: Error message component. https://design-system.service.gov.uk/components/error-message/
  Used for: Red border on the field; an error summary at the top with the same wording; keep what the user typed; say exactly what went wrong and how to fix it; avoid "valid/invalid", "please", "sorry" and "oops"; reuse the label's words. Cited in: synthesis report; design-QA note.
- ★ **GOV.UK Design System**: Text input component. https://design-system.service.gov.uk/components/text-input/
  Used for: Label above the input in sentence case with no colon; hint between label and input (aria-describedby); error directly above the input; fixed-width classes of 2, 3, 4, 5, 10 and 20 characters; no maxlength; never use placeholder as label; extra letter-spacing for codes; spellcheck off for codes. Cited in: synthesis report; design-QA note; OTP note.
- ★ **Hobo Web (aggregator citing StatCounter)**: Best screen size. StatCounter Aug 2025. https://www.hobo-web.co.uk/best-screen-size
  Used for: Worldwide: 360x800 first among phones (10.58%), 768x1024 first among tablets (14.78%), 1920x1080 first among desktops (19.69%), with 375, 390, 393 and 412 px close behind for phones; in US data 390x844 ranks first (13.0%) and 393x852 third (9.62%). Basis for the report's capture widths of 360 or 390, 768, 1024, 1440 and 1920 px. Cited in: synthesis report; design-QA note.
- ★ **HubSpot (product blog)**: Avoid design debt with better design QA. 29 Oct 2019. https://product.hubspot.com/blog/avoid-design-debt-with-better-design-qa
  Used for: Separates design review (during design) from design QA (final pre-release, on a staging build); a clean check ships, problems go back to development; the designer makes one last pass on the live site. Engineers attach a recording, each issue goes on a "Design QA" board with a severity, and the checklist covers devices, browsers, localisation and accessibility. Cited in: synthesis report; design-QA note.
- ★ **IBM Carbon Design System**: Button usage. https://carbondesignsystem.com/components/button/usage/
  Used for: One primary button per page (header, dialogs and side panels excepted); never two high-emphasis buttons in a group; one shared width and no mixed sizes in a group; sentence-case verb-plus-noun labels that wrap instead of truncating; sizes XS to 2XL (small pairs with 32 px inputs, medium with 40 px); groups of 2-3 actions. Cited in: synthesis report; design-QA note.
- ★ **IBM Carbon Design System**: Overflow content pattern. https://carbondesignsystem.com/patterns/overflow-content/
  Used for: Never truncate headers, page titles, labels, or error, validation and notification messages; an ellipsis should hide at least 3 characters and the full text should show on hover; use "Show more" for large overflow. Cited in: synthesis report; design-QA note.
- ★ **IBM Carbon Design System**: Spacing overview. https://carbondesignsystem.com/elements/spacing/overview/
  Used for: 13 tokens: 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160 px. Avoid values off the scale; spacing may step down at smaller breakpoints (16 px at 1440 to 8 px at 768); dense areas are fine but a whole page should not feel crowded. Cited in: synthesis report; design-QA note.
- ★ **Laws of UX**: Laws of UX (site). https://lawsofux.com/
  Used for: Aesthetic-usability effect: attractive interfaces are perceived as easier to use. Also the Von Restorff effect (emphasise only one thing), the Law of Prägnanz and the peak-end rule. Cited in: synthesis report; design-QA note.
- ★ **Linear**: Quality Wednesdays. 13 Aug 2025. https://linear.app/blog/quality-wednesdays
  Used for: More than 1,000 such polish fixes in about two years: same-size adjacent buttons, no composer height jumps while typing, a hover that eases out over about 150 ms. Narrowing the browser window exposed controls that did not fit; engineers learned to spot defects before shipping. Cited in: synthesis report; design-QA note.
- ★ **Linear**: Zero-bugs policy. 24 Sep 2025. https://linear.app/blog/zero-bugs-policy
  Used for: Every incoming bug is fixed or explicitly marked won't-fix and nothing is parked in a backlog; triage duty rotates weekly; high-priority bugs within 48 hours and the rest within 7 days; more than 2,000 bugs fixed in the previous year. Cited in: synthesis report; design-QA note.
- ★ **MDN Web Docs**: font-variant-numeric. https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric
  Used for: tabular-nums (OpenType tnum) gives every digit the same width, so figures in tables, columns, stats and timers line up; proportional-nums suits running text; both need the font to include the feature. Cited in: synthesis report; design-QA note.
- ★ **MDN Web Docs**: text-wrap. https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap
  Used for: Baseline "widely available" (across browsers since March 2024, some parts vary); balance evens line lengths in blocks of up to six lines in Chromium; pretty for body text has no Firefox support. Cited in: synthesis report; design-QA note.
- ★ **MUI**: Breakpoints. https://mui.com/material-ui/customization/breakpoints/
  Used for: Defaults xs 0, sm 600, md 900, lg 1200, xl 1536; up() is an inclusive min-width and down() an exclusive max-width (down('md') is max-width: 899.95px). Cited in: synthesis report; design-QA note.
- ★ **MUI**: Spacing. https://mui.com/material-ui/customization/spacing/
  Used for: Default unit 8 px, so theme.spacing(2) is 16 px. Cited in: synthesis report; design-QA note.
- ★ **Nielsen Norman Group (NN/g)**: Dark Mode vs. Light Mode. 2 Feb 2020. https://www.nngroup.com/articles/dark-mode/
  Used for: For users with normal vision light mode usually performs better, especially with small text; dark mode may help some low-vision users. Offer dark mode as an option on every screen and follow the OS setting, but do not make it the default for general audiences. Cited in: synthesis report; design-QA note.
- ★ **Nielsen Norman Group (NN/g)**: Severity Ratings for Usability Problems. https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/
  Used for: Scale 0 not a problem, 1 cosmetic only (fix if time allows), 2 minor, 3 major, 4 catastrophe (must fix before release); rate on frequency, impact and persistence; one evaluator's rating is unreliable, so use the average of three independent raters. Cited in: synthesis report; design-QA note.
- ★ **Shopify (Polaris)**: Polaris Button. https://shopify.dev/docs/api/app-home/latest/web-components/actions/button
  Used for: Labels lead with a clear verb, capitalise only the first word and drop articles and punctuation; icons before the label; icon-only buttons need an accessibility label; a loading state blocks repeat submissions and is preferred over disabled; a disabled button cannot be focused, so the reason must be visible text. Cited in: synthesis report; design-QA note.
- ★ **Smashing Magazine**: Inclusive dark mode: designing accessible dark themes. Apr 2025 (from the URL). https://www.smashingmagazine.com/2025/04/inclusive-dark-mode-designing-accessible-dark-themes/
  Used for: Avoid pure black backgrounds (#121212 is the dark-grey example) and oversaturated accents; asks for more than 4.5:1 on interactive elements, stricter than WCAG's 3:1; test in low light and high glare, on varied screens and with visually impaired users. Cited in: synthesis report; design-QA note.
- ★ **web.dev**: prefers-color-scheme. No date shown. https://web.dev/articles/prefers-color-scheme
  Used for: Declare color-scheme: light dark so controls and scrollbars theme; off-white rather than pure white text; dim photos (the example uses grayscale(50%)) but not SVGs; invert icon SVGs loaded through img, use currentColor in inline SVG; swap images with picture and media; test both schemes with DevTools emulation or screenshots. Cited in: synthesis report; design-QA note.
- **Branded Agency**: Design QA Checklist (seen via search summary). https://brandedagency.com/blog/design-qa-checklist
  Used for: Run the visual pass after functional QA; fix browsers, widths and owners before the first review; end with design, engineering and content sign-offs and a post-launch check. Cited in: design-QA note.
- **Chrome for Developers (blog)**: CSS text-box-trim (seen via search summary). Jan 2025. https://developer.chrome.com/blog/css-text-box-trim
  Used for: Lists support in Chrome and Edge 133 and Safari 18.2; Firefox support was unclear at the time. Cited in: design-QA note.
- **Clutch**: Most common screen resolutions and website dimensions (seen via search summary). https://clutch.co/resources/most-common-screen-resolutions-website-dimensions
  Used for: Typical modern portrait phone widths are about 360-430 CSS px; screen resolution is not the same as browser viewport. Cited in: design-QA note.
- **Discourse Meta (forum)**: Site not responsive in tablet (seen via search summary). https://meta.discourse.org/t/site-not-responsive-in-tablet/241351
  Used for: With the GeneratePress and SiteOrigin threads: tablet widths fall between layouts (a mobile menu switched on while the layout stayed multi-column, fixed-width elements, requests for an in-between layout). Cited in: design-QA note.
- **EightShapes (Medium)**: Component QA in Design Systems (seen via search summary). https://medium.com/eightshapes-llc/component-qa-in-design-systems-b18cb4decb9c
  Used for: Describes component QA as a release gate staffed by a designer plus a second developer. Cited in: design-QA note.
- **GeneratePress forum**: Display content and sidebar on iPads and tablets (seen via search summary). https://generatepress.com/forums/topic/display-content-sidebar-on-ipads-tablets/
  Used for: With two other forum threads, shows the tablet-width trouble: a mobile menu switched on while the layout stayed multi-column, fixed-width elements that broke the layout, and users asking for an in-between layout. Cited in: design-QA note.
- **GitLab (handbook, raw source)**: Issue Triage page, raw markdown. https://gitlab.com/gitlab-com/content-sites/handbook/-/raw/main/content/handbook/product-development/how-we-work/issue-triage.md
  Used for: The raw source the notes used to read the GitLab Handbook's Issue Triage page (severity S1-S4 and resolution targets; see the Handbook entry). Cited in: design-QA note.
- **GitLab Handbook**: Dark Mode Rollout Playbook (seen via search summary). https://handbook.gitlab.com/handbook/product/ux/ux-resources/dark-mode-rollout-playbook/
  Used for: Relies on semantic tokens so each colour's purpose carries across modes; reportedly flags dark-mode text below 4.5:1 and graphics below 3:1. Cited in: design-QA note.
- **GitLab Handbook**: Product designer merge request reviews (seen via search summary). https://handbook.gitlab.com/handbook/product/ux/product-designer/mr-reviews/
  Used for: Its body could not be retrieved; a search summary says UX review covers changes users can see and takes priority over other designer work. Cited in: design-QA note.
- **GOV.UK Design System**: Layout style (seen via search summary). https://design-system.service.gov.uk/styles/layout/
  Used for: Two-thirds column for most pages to keep lines readable; a Ministry of Justice page attributes about 75 characters per line to GOV.UK guidance. Cited in: design-QA note.
- **GOV.UK Service Manual**: Designing for different browsers and devices. https://www.gov.uk/service-manual/technology/designing-for-different-browsers-and-devices
  Used for: GOV.UK picks test devices and browsers from analytics and accepts small visual differences; one service (Trade Tariff) did not optimise for small screens because its users are mostly office-based. Cited in: design-QA note.
- **Marker.io**: Bug severity vs priority (seen via search summary). https://marker.io/blog/bug-severity-vs-priority
  Used for: QA scales disagree on whether faint colour mismatches are "trivial" or "minor"; they agree severity (how much harm) is separate from priority (when to fix) and cosmetic issues should not be inflated to blockers. Cited in: design-QA note.
- **Material Design (M1, legacy)**: Buttons (seen via search summary). https://m1.material.io/components/buttons.html
  Used for: Legacy Material specified 36 dp buttons and 48 dp touch targets. Cited in: design-QA note.
- **MDN Web Docs**: text-wrap-style. https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap-style
  Used for: pretty uses a slower, quality-first line-breaking algorithm for body copy and reduces orphans; balance covers up to 6 lines in Chromium and 10 in Firefox; Baseline 2024 badge, though support varies by value. Cited in: UI-tools note.
- **Nielsen Norman Group (NN/g)**: 10 Usability Heuristics. First published 24 Apr 1994; last reviewed 30 Jan 2024. https://www.nngroup.com/articles/ten-usability-heuristics/
  Used for: The list is unchanged since 1994 (a 2020 update reworded definitions and added examples); heuristic 8 (aesthetic and minimalist design) does not mean flat design. Cited in: design-QA note.
- **Plane**: Bug severity vs priority in testing (seen via search summary). https://plane.so/blog/bug-severity-vs-priority-in-testing-key-differences
  Used for: Cited with Marker.io: QA scales disagree on where cosmetic defects sit, agree severity is separate from priority, and say cosmetic issues should not be inflated to blockers. Cited in: design-QA note.
- **Refactoring UI**: Refactoring UI (book site, chapter titles). https://www.refactoringui.com/
  Used for: Chapter titles used as checks: "Start with too much white space", "Establish a spacing and sizing system", "Limit your choices", "Establish a type scale", "Keep your line length in check", "Don't rely on color alone", "Use fewer borders". Cited in: design-QA note.
- **Shopify (Polaris React, archived README)**: Button README (v9.14.0, seen via search summary). https://unpkg.com/@shopify/polaris@9.14.0/src/components/Button/README.md
  Used for: Older Polaris React docs advised no more than one primary button per section. Cited in: design-QA note.
- **SiteOrigin forum**: Responsive layout setting for breakpoint tablet not working (seen via search summary). https://siteorigin.com/thread/responsve-layout-setting-for-breakpoint-tablet-not-working
  Used for: With the GeneratePress and Discourse Meta threads, shows tablet-width layout trouble and requests for an in-between layout. Cited in: design-QA note.
- **WebKit (blog)**: Better typography with text-wrap: pretty. https://webkit.org/blog/16547/better-typography-with-text-wrap-pretty/
  Used for: WebKit weighs the whole paragraph: avoids short last lines, evens the rag and reduces hyphenation; the author says pretty is fine on any text, headings included; balance should not be used on long passages and can leave a block narrower than its container. Cited in: design-QA note.

### C. Accessibility standards (WCAG, WAI-ARIA and so on)

18 sources, 10 starred.

- ★ **W3C**: Web Content Accessibility Guidelines (WCAG) 2.2. Current TR dated 12 Dec 2024. https://www.w3.org/TR/WCAG22/
  Used for: 1.4.3: 4.5:1 for text and 3:1 for large text (18 pt, or 14 pt bold; 24 px regular or about 18.7 px bold); 3:1 for input borders, focus rings and state cues; 2.999:1 fails. Cited in: synthesis report; design-QA note.
- ★ **W3C WAI**: Failure F36 (auto-submit on last field). https://www.w3.org/WAI/WCAG22/Techniques/failures/F36
  Used for: Failure of SC 3.2.2 On Input: a form that submits itself and shows new content, without warning, when its last field gets a value; use the standard submit button and the Enter key. Cited in: synthesis report; OTP note.
- ★ **W3C WAI**: Understanding SC 1.4.10 Reflow. https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
  Used for: Content must work at 320 CSS px (1280 px at 400% zoom) without scrolling in two directions (256 px tall for horizontal content); exceptions include maps, diagrams, video, games, data tables and toolbars that must stay visible. Cited in: synthesis report; design-QA note.
- ★ **W3C WAI**: Understanding SC 1.4.11 Non-text Contrast. https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
  Used for: An input border that identifies the field needs 3:1 (#767676 on white passes, #AAA fails); state indicators 3:1; disabled controls exempt; hover need not reach 3:1; ratios are never rounded up. Cited in: synthesis report; design-QA note.
- ★ **W3C WAI**: Understanding SC 1.4.8 Visual Presentation (not fetched). https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html
  Used for: AAA: blocks of text at most 80 characters wide, line spacing at least 1.5 within paragraphs, paragraph spacing at least 1.5 times the line spacing, no full justification. Cited in: synthesis report; design-QA note.
- ★ **W3C WAI**: Understanding SC 2.5.8 Target Size (Minimum). https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
  Used for: AA: at least 24x24 CSS px; an undersized target passes if a 24 px circle centred on it overlaps no other target or circle; other exceptions: equivalent control, inline text, user-agent controlled, essential. Cited in: synthesis report; UI-tools note; design-QA note; email note.
- ★ **W3C WAI**: Understanding SC 3.3.8 Accessible Authentication (Minimum). https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
  Used for: Blocking paste fails, and so does demanding a format different from the copied text (forced transcription); email link sign-in (technique G218) is sufficient; failure F109 covers preventing re-entry in the original format. Cited in: synthesis report; OTP note.
- ★ **W3C WAI**: What's new in WCAG 2.2. https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
  Used for: New: 3.3.8 Accessible Authentication (Minimum, AA), 3.3.9 (Enhanced, AAA), a focused element never fully hidden behind sticky headers or banners; 4.1.1 Parsing removed as obsolete. Cited in: synthesis report; design-QA note.
- ★ **W3C WAI (ARIA Authoring Practices Guide)**: Dialog (Modal) pattern. https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
  Used for: role="dialog" with aria-modal="true" labelled by a visible title; Tab and Shift+Tab wrap inside; Esc closes; focus returns to the trigger; focus a static title (tabindex="-1") for long content and the least destructive option for destructive steps. Cited in: synthesis report; design-QA note.
- ★ **W3C WAI (news)**: WCAG 2.2 approved as ISO/IEC 40500:2025. 21 Oct 2025. https://www.w3.org/WAI/news/2025-10-21/wcag22-iso
  Used for: WCAG 2.2 has been a W3C Recommendation since October 2023 and an ISO standard since October 2025. Cited in: synthesis report; design-QA note.
- **W3C WAI**: Understanding SC 1.4.1 Use of Color (not fetched). https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
  Used for: Colour is never the only way information is conveyed (Level A). Cited in: design-QA note.
- **W3C WAI**: Understanding SC 1.4.12 Text Spacing (not fetched). https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
  Used for: No content or function may be lost when users set line height 1.5x, paragraph spacing 2x, letter spacing 0.12x and word spacing 0.16x the font size (AA). Cited in: design-QA note.
- **W3C WAI**: Understanding SC 1.4.4 Resize Text (not fetched). https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html
  Used for: Text can be resized to 200% without assistive technology and without losing content or function (AA). Cited in: design-QA note.
- **W3C WAI**: Understanding SC 2.4.7 Focus Visible (not fetched). https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
  Used for: Any keyboard-operable interface has a visible focus indicator (AA). Cited in: design-QA note.
- **W3C WAI**: Understanding SC 2.5.5 Target Size (Enhanced) (not fetched). https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html
  Used for: AAA: 44x44 CSS px. Cited in: design-QA note.
- **W3C WAI**: Understanding SC 2.5.5 Target Size (WCAG 2.1). https://www.w3.org/WAI/WCAG21/Understanding/target-size.html
  Used for: The AAA criterion asks for 44x44 px targets. Cited in: email note.
- **W3C WAI**: WCAG 3 Introduction. https://www.w3.org/WAI/WCAG3
  Used for: Linked beside the WCAG 3 Working Draft news item (WCAG 3.0 is still a Working Draft). Cited in: design-QA note.
- **W3C WAI (news)**: WCAG 3 Working Draft, March 2026 (seen via search summary). 3 Mar 2026. https://www.w3.org/WAI/news/2026-03-03/wcag3
  Used for: WCAG 3.0 drafts were published on 3 Mar 2026 and again in September 2026; it remains a Working Draft and W3C expects several more years of work. Cited in: design-QA note.

### D. Research on model (LLM/VLM) UI critique and simulated users

60 sources, 24 starred.

- ★ **Anthropic (Claude API docs)**: Vision. https://platform.claude.com/docs/en/build-with-claude/vision
  Used for: High-resolution tier: 2,576 px long edge and 4,784 visual tokens; otherwise 1,568 px and 1,568 tokens, with larger images downscaled (1920x1080 stays as is at 2,691 tokens on the high tier but becomes 1456x819 on the standard tier). Coordinates are approximate and relative to the resized image, so crop or pre-resize because shrinking can make text illegible. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Chain-of-Verification (CoVe). ACL Findings 2024. https://arxiv.org/abs/2309.11495
  Used for: Draft, plan verification questions, answer them independently, revise: standalone checks are usually more accurate than the draft's claims and hallucination fell. Basis for the fresh-verifier step. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Generating Automatic Feedback on UI Mockups with LLMs (CHI 2024; GPT-4 reading Figma JSON). https://arxiv.org/html/2403.13139v1
  Used for: Against 12 experts, GPT-4 had recall 0.380 and precision 0.603 (one expert: 0.336 and 0.829); helpful violations were 38 with specific guidelines, 24 with a generic prompt and 14 with none. Accurate ratings fell from 52% to 39% over redesign rounds, and exact coordinates let it catch misalignment, uneven gaps and low contrast but not visual centring. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: GPT-4o versus HCI experts on a web system (INTERACT 2025). https://arxiv.org/abs/2506.16345v1
  Used for: GPT-4o reproduced 21.2% of the experts' problems and raised 27 issues they did not, several false positives; better on aesthetic-and-minimalist and match-with-real-world heuristics, worse on flexibility and efficiency. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: MLLM as a UI Judge (Claude 3.5 Sonnet, GPT-4o, Llama-3.2-11B-Vision). Oct 2025. https://arxiv.org/html/2510.08783v1
  Used for: 30 screens, 9 factors, 9,296 crowd ratings from 500 workers; within 1 point of the human mean: Claude 77%, GPT-4o 72%, Llama 74% (exact match 37-38%). Pairwise choice was about 60% (53% Llama), near 50% when the human gap was small and 90-93% when largest; usability was overrated (Claude 6.89 against 6.21) and pairwise usability scored 47-52%. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Replacing Judges with Juries. 2024. https://arxiv.org/abs/2404.18796v2
  Used for: A panel of smaller judges from different model families beat one large judge on 6 datasets and 3 settings, with less intra-model bias and over 7x lower cost. Basis for 3-5 critics across model families. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Run-to-run consistency of GPT-4o heuristic review (VL/HCC 2025). https://arxiv.org/abs/2512.04262v1
  Used for: GPT-4o reviewed 30 web apps against Nielsen's heuristics (850+ evaluations, 3 runs each): issue existence agreed at kappa 0.50 (84% exact match), but severity had weighted kappa 0.63, 56% exact match and Krippendorff's alpha about 0. Basis for setting severity by rule. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: ScreenSpot-Pro: grounding on high-resolution professional screens. 2025. https://arxiv.org/abs/2504.07981
  Used for: Best grounding model located small targets 18.9% of the time; narrowing the inspected area raised that to 48.1% with no training. A secondary write-up puts GPT-4o at 0.8%. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Self-preference in LLM judges. https://arxiv.org/html/2504.03846v3
  Used for: Harmful self-preference shows up on items the judge gets wrong and grows in stronger judges; longer reasoning before judging reduces it. Reason to keep critics blind to who built the page. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Synthetic cognitive walkthrough with LLMs (GPT-4 and Gemini-2.5-pro). Dec 2025. https://arxiv.org/abs/2512.03568v1
  Used for: LLM-run walkthroughs completed tasks more often and by more efficient routes than people but flagged fewer failure points; extra prompting and context helped them predict failure points that humans had found. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Synthetic heuristic evaluation with a multimodal LLM. Jul 2025. https://arxiv.org/abs/2507.02306v1
  Used for: Found 73% and 77% of usability problems in two apps against 57% and 63% for five human evaluators (measured against a pooled list); good at layout, weak on components, conventions and multi-screen problems. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: UIClip: fine-tuned CLIP model for UI design quality (UIST 2024). https://arxiv.org/html/2404.12500v1
  Used for: Trained on synthetic defects (margin and padding noise, font-size swaps, contrast); picking the better design of a pair: UIClip 75.12%, LLaVA-1.6-13B 54.59%, GPT-4V 51.58% (chance). Listing nearly every principle inflated recall to 84-87%; basis for seeded-defect calibration. Cited in: synthesis report; UI-tools note; LLM-critique note.
- ★ **arXiv**: UICrit: UI critique dataset (UIST 2024). https://arxiv.org/html/2407.08850v3
  Used for: 983 mobile screens, 3,059 designer critiques; only 776 of 5,927 raw model comments (13.1%) were valid, and the best few-shot pipeline lifted expert-rated quality from 0.31 to 0.48 (humans 0.75; experts preferred human critiques 81%). Localisation IoU: numbered patches 0.222, edge coordinates 0.186, plain screenshot 0.004, grid overlay about 0; separate calls beat one. Cited in: synthesis report; UI-tools note; LLM-critique note.
- ★ **arXiv**: UXBench: mobile UX reasoning benchmark (CVPR 2026 Findings). https://arxiv.org/abs/2606.13192
  Used for: 2,000 visual question-answering items across 8 tasks; Claude-4.5-Sonnet scored 0.655 accuracy against 0.796 for the authors' RL-trained 4B model. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: ViCrop: models look at the right region but fail to perceive small detail (ICLR 2025). https://arxiv.org/abs/2502.17422
  Used for: Attention-guided automatic cropping improved detail-heavy tasks (TextVQA, V*) without hurting larger-content tasks. Supports cropping and zooming. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: Vision language models are blind (ACCV 2024). https://arxiv.org/abs/2407.06581
  Used for: Four VLMs averaged 58.07% on seven simple tasks such as whether two circles overlap; the best (Claude 3.5 Sonnet) reached 77.84%. Failures cluster where shapes are close; the encoder holds the information but the language model fails to read it out. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: VLM visual-bug detection in HTML5 canvas apps. 2025. https://arxiv.org/abs/2501.09236v1
  Used for: 100 screenshots from 20 apps (80 with injected bugs). Up to 100% per-app accuracy, but only with the app's README, bug-type descriptions and one clean reference screenshot; one model, small set. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: WebAccessVL: VLM fixing WCAG violations with checker feedback. 2025-2026. https://arxiv.org/abs/2602.03850
  Used for: A VLM given the HTML, the rendering and an accessibility checker's violation reports, with iterative checker feedback, cut WCAG violations from 5.34 to 0.211 per site. The abstract gives no code-only ablation. Cited in: synthesis report; LLM-critique note.
- ★ **arXiv**: What Would GPT Click: first-click tests with simulated users. May 2026. https://arxiv.org/abs/2605.18302
  Used for: On 12 real first-click tests with 3,431 human participants, GPT's click distributions differed significantly from people's in 53% of tasks; personas, chain-of-thought and sampling changes gave no real gain in fidelity. Cited in: synthesis report; LLM-critique note.
- ★ **Baymard Institute**: AI heuristic evaluations. Oct 2025, updated May 2026. https://baymard.com/research-articles/ai-heuristic-evaluations
  Used for: Public AI UX-audit tools scored 50-75% (Microsoft study, Mar 2025: 50%, 62%, 67%, 75%) and the 75% tool missed 13 of 16 issues; Baymard sets 95% as the commercial floor and its own 95% (79 sites) is self-reported. Source of the 95% precision bar and the 20+ site calibration rule. Cited in: synthesis report; LLM-critique note.
- ★ **Baymard Institute**: GPT UX audit of 12 e-commerce pages (GPT-4 with image upload). Oct 2023. https://baymard.com/blog/gpt-ux-audit
  Used for: 6 experts made 257 findings and GPT-4 made 178 suggestions; GPT-4 found 14.1% of live-page issues, and 19.9% of its suggestions were valid and 80.1% false positives (8.9% likely harmful, 71.1% time-wasting). It advised mobile responsiveness on all 12 desktop screenshots. Cited in: synthesis report; LLM-critique note.
- ★ **Cornell (CSE 556 course slides)**: Heuristic evaluation slides. https://kharms.infosci.cornell.edu/downloads/cse-556a/10-heuristic-evaluation.pdf
  Used for: Teaching material: one evaluator finds about 35% of problems and five about 75%. The analogy for using five critics, including a second model family, on new layouts. Cited in: synthesis report; LLM-critique note.
- ★ **Nielsen Norman Group (NN/g)**: 2026 article on Baymard's AI tool accuracy (title taken from the address). https://www.nngroup.com/articles/baymard-ai-tool-accuracy/
  Used for: Even 70% accuracy is a poor deal because nobody can tell which 30% is harmful. Baymard automated only the 154 of its 700-plus guidelines (about 20-25%) where AI reached 95%, splitting pattern-spotting (model) from evaluation (rules); NN/g gives the Microsoft range as 50-70% where Baymard says up to 75%. Cited in: synthesis report; LLM-critique note.
- ★ **Nielsen Norman Group (NN/g)**: Article on synthetic users (cited as NN/g 2024). https://www.nngroup.com/articles/synthetic-users/
  Used for: Synthetic feedback is agreeable and generic by default, its needs lists come unranked and it can only simulate what people say, not observed behaviour; synthetic participants claimed to finish online courses that real learners quit; in a tree-testing study ChatGPT outperformed most human participants. Cited in: synthesis report; LLM-critique note.
- **ACL Anthology**: Chain-of-Verification (ACL Findings 2024), venue page. https://aclanthology.org/2024.findings-acl.212
  Used for: Venue record for CoVe: the model drafts an answer, plans verification questions, answers them independently, then revises. Cited in: LLM-critique note.
- **ACL Anthology**: WiserUI-Bench (ACL 2026), venue page. https://aclanthology.org/2026.acl-long.2049/
  Used for: Venue record for the benchmark of 300 real UI pairs whose winners came from industry A/B tests; models showed limited understanding of how design changes behaviour. Cited in: LLM-critique note.
- **ACM Interactions**: How far can we go with synthetic user experience research? (opinion piece). May-June 2024. https://interactions.acm.org/archive/view/may-june-2024/how-far-can-we-go-with-synthetic-user-experience-research
  Used for: Possible upside: synthetic data might help represent under-represented groups, such as people with colour vision deficiency, where real data is thin (excerpt only). Cited in: LLM-critique note.
- **arXiv**: CritiqueCrew: multi-role Figma critique tool (CHI 2026). https://arxiv.org/abs/2602.01796
  Used for: Separate UX, PM and engineer roles improved design quality and user experience over a static checker in two controlled studies (N = 48); no accuracy-versus-experts figure. Cited in: LLM-critique note.
- **arXiv**: FOCUS: training-free zooming for detail-heavy images. https://arxiv.org/html/2506.21710v2
  Used for: Matched the strongest zoom baseline at about 3-6.5x less compute (search excerpt only). Cited in: LLM-critique note.
- **arXiv**: Measurement caveat on self-preference bias. https://arxiv.org/html/2601.22548v2
  Used for: Much measured self-preference may be evaluator uncertainty (about 89.6% on average), though some bias survives the correction. Cited in: LLM-critique note.
- **arXiv**: Paper on how other models read numbered marks (title not given in the notes). https://arxiv.org/abs/2404.16375
  Used for: Other models read such marks poorly until trained on about 10k-30k tagged images (search excerpt only). Cited in: LLM-critique note.
- **arXiv**: PerceptionRubrics: 25 multimodal models tested. 2026. https://arxiv.org/pdf/2606.28322
  Used for: Found information-dense domains such as GUIs a persistent weak spot (search excerpt only). Cited in: LLM-critique note.
- **arXiv**: ScreenAI (IJCAI 2024, Google, about 5B parameters). https://arxiv.org/abs/2402.04615
  Used for: Model for screens and infographics: answers what is on a screen and where. Not a critic; no critique-quality results found. Cited in: LLM-critique note.
- **arXiv**: Set-of-Mark prompting for GPT-4V. 2023. https://arxiv.org/abs/2310.11441
  Used for: GPT-4V with numbered or lettered marks on segmented regions beat a fully fine-tuned referring-segmentation model on RefCOCOg without task training (search excerpt only). Cited in: LLM-critique note.
- **arXiv**: Smaller sub-judgments reduce self-preference bias in LLM judges (2026). https://arxiv.org/html/2604.22891
  Used for: Splitting an evaluation into dimensions and smaller sub-judgments cut self-preference bias by 31.5% on average. Cited in: LLM-critique note.
- **arXiv**: Synthetic cognitive walkthrough (HTML version). Dec 2025. https://arxiv.org/html/2512.03568v1
  Used for: Search excerpt: task completion 100% (GPT-4) and 97.2% (Gemini-2.5-pro) against 88.2% for humans; humans flagged ten failure points and the LLM runs three. Cited in: LLM-critique note.
- **arXiv**: Trident / VisionDroid: multimodal LLM agents finding non-crash bugs on Android. 2024. https://arxiv.org/abs/2407.03037v2
  Used for: On 590 bugs against 12 baselines: recall up 14% to 112%, precision up 108% to 147% (search excerpt only). Cited in: LLM-critique note.
- **arXiv**: UXAgent paper (PDF), cited next to the UXAgent abstract page. 2025. https://arxiv.org/pdf/2502.12561
  Used for: Companion link for LLM agents with personas piloting web studies; fidelity to real users not verified. Cited in: LLM-critique note.
- **arXiv**: UXAgent: LLM agents with personas piloting web studies. 2025. https://arxiv.org/abs/2504.09407
  Used for: Thousands of personas drive agents in a real browser; five UX researchers valued the idea but raised concerns (search excerpt only). Cited in: LLM-critique note.
- **arXiv**: UXBench: actionability of UX critiques (a different paper with the same name). Jun 2026. https://arxiv.org/abs/2606.16262
  Used for: 8 frontier models judged live interfaces in a browser; a fixed repair agent used each critique to improve the interface ("repair-lift"). The leader changed with interface type and no single ranking captured the differences. Cited in: LLM-critique note.
- **arXiv**: UXCascade: organising feedback from simulated user agents (UIST 2026). https://arxiv.org/abs/2601.15777
  Used for: Study with 8 UX practitioners about workflow fit; no comparison of agent behaviour with real users. Cited in: LLM-critique note.
- **arXiv**: WiserUI-Bench (PDF, seen via search). 2025. https://arxiv.org/pdf/2505.05026v4
  Used for: On 300 A/B-tested UI pairs, multimodal models reasoned only shallowly about how design choices affect user behaviour (abstract only). Cited in: UI-tools note.
- **arXiv**: WiserUI-Bench: 300 real UI pairs with A/B-test winners. 2025; ACL 2026. https://arxiv.org/abs/2505.05026v4
  Used for: Models showed limited understanding of how design changes behaviour; an earlier revision reported near-random winner selection (excerpt only). Cited in: LLM-critique note.
- **arXiv (Duan et al.)**: Visual prompting with iterative refinement for UI critique. Dec 2024, revised May 2025. https://arxiv.org/abs/2412.16829
  Used for: Screenshot plus guidelines gives comments with boxes, revised several times (Gemini-1.5-pro, GPT-4o); halved the gap to humans on one metric. Only the abstract was read; the zoomed-crop step is unconfirmed. Cited in: LLM-critique note.
- **arXiv (Duan et al.)**: Visual prompting with iterative refinement for UI critique (HTML version, seen via search). Dec 2024. https://arxiv.org/html/2412.16829v2
  Used for: Search abstract: a screenshot plus guidelines gives critiques tied to boxes, improved on automatic metrics and in expert review. Cited in: UI-tools note.
- **arXiv (Duan et al.)**: Visual prompting with iterative refinement for UI critique (PDF, seen via search). Dec 2024. https://arxiv.org/pdf/2412.16829
  Used for: Search summary says the refinement step shows the model a magnified crop around each candidate box; the abstract page does not confirm this. Cited in: LLM-critique note.
- **CVF Open Access (ACCV 2024)**: Vision language models are blind (paper PDF). ACCV 2024. https://openaccess.thecvf.com/content/ACCV2024/papers/Rahmanzadehgervi_Vision_language_models_are_blind_ACCV_2024_paper.pdf
  Used for: Probing suggests the image encoder holds the information but the language model fails to read it out. Cited in: LLM-critique note.
- **Google Research (blog)**: ScreenAI: a visual language model for UI and visually-situated language understanding. https://research.google/blog/screenai-a-visual-language-model-for-ui-and-visually-situated-language-understanding/
  Used for: State of the art at release on WebSRC and MoTIF and best in class for its size on ChartQA, DocVQA and InfographicVQA (excerpt only); a screen reader, not a critic. Cited in: LLM-critique note.
- **Hugging Face (biglab)**: UIClip model checkpoint. https://huggingface.co/biglab/uiclip_jitteredwebsites-2-224-paraphrased
  Used for: The UIClip model checkpoints are public under an MIT licence. Cited in: LLM-critique note.
- **Hugging Face (blog)**: ScreenSpot-Pro write-up. https://huggingface.co/blog/Ziyang/screenspot-pro
  Used for: A secondary write-up puts GPT-4o at 0.8% on high-resolution professional screens, against 18.9% for the best grounding model (excerpt only). Cited in: LLM-critique note.
- **Hugging Face (papers)**: PerceptUI (2026). https://huggingface.co/papers/2606.05697.md
  Used for: Argues earlier MLLM evaluators give generic critiques; trains on contrastive explanations of real human responses and claims human-level performance on several UI/UX evaluation tasks (excerpt only; not independently verified). Cited in: LLM-critique note.
- **IJCAI 2024**: ScreenAI proceedings page. IJCAI 2024. https://ijcai.org/proceedings/2024/339.md
  Used for: State of the art at release on WebSRC and MoTIF, and best in class for its size on ChartQA, DocVQA and InfographicVQA (excerpt only). Cited in: LLM-critique note.
- **Microsoft (Agent Framework blog)**: Engineering write-up on hybrid accessibility checks (post id 4739; title not given in the notes). https://devblogs.microsoft.com/agent-framework/?p=4739
  Used for: Captures both the rendered markup and a screenshot with a headless browser, then splits accessibility checks into an HTML track and a visual track, with colour contrast on the visual side (excerpt only). Cited in: LLM-critique note.
- **Nielsen and Molich (PDF on a Freie Universitat Berlin course site)**: Heuristic evaluation of user interfaces. 1990. https://blogs.fu-berlin.de/hci2023/files/2023/06/Nielsen-and-Molich-1990-Heuristic-evaluation-of-user-interfaces.pdf
  Used for: Reports 20-51% of problems found per single evaluator (search excerpt only). Cited in: LLM-critique note.
- **Nielsen Norman Group (NN/g)**: Usability problems found by heuristic evaluation (title taken from the address; excerpt only). https://www.nngroup.com/articles/usability-problems-found-by-heuristic-evaluation/
  Used for: Single human evaluators find only part of the problems: in Nielsen's six case studies they averaged 42% of major and 32% of minor problems; multiple evaluators find more. Cited in: LLM-critique note.
- **UC Berkeley (author page)**: Generating Automatic Feedback on UI Mockups with LLMs (CHI 2024 PDF). https://people.eecs.berkeley.edu/~bjoern/papers/duan-heuristic-chi2024.pdf
  Used for: Venue copy of the paper behind the precision 0.603 and recall 0.380 figures. Cited in: LLM-critique note.
- **UC Berkeley (author page)**: UICrit (UIST 2024 PDF). https://people.eecs.berkeley.edu/~bjoern/papers/duan-uicrit-uist2024.pdf
  Used for: The dataset is public in the google-research-datasets/uicrit repository on GitHub (location from a search excerpt). Cited in: LLM-critique note.
- **University of Washington CSE 503 (student report)**: Using Vision LLMs for UI Testing. 2025. https://courses.cs.washington.edu/courses/cse503/25wi/final-reports/Using%20Vision%20LLMs%20For%20UI%20Testing.pdf
  Used for: Box outlines and text labels drawn on screenshots helped a vision LLM pick the right element. Weak evidence (a course project). Cited in: LLM-critique note.
- **User Interviews (vendor report)**: State of synthetic users report. https://www.userinterviews.com/state-of-synthetic-users-report
  Used for: Practitioner survey: usability testing was the second most valued use of synthetic users (34%), behind survey and screener design (46%); respondents cited missing lived experience and emotional authenticity (excerpt only). Cited in: LLM-critique note.
- **Wu et al. (UIST 2024 PDF)**: UIClip paper PDF. UIST 2024. https://amaswea.github.io/assets/uiclip/Wu_UIClip_UIST_2024.pdf
  Used for: Venue PDF for UIClip; designers agreed on its 892 rated pairs only at Krippendorff's alpha 0.37. Cited in: LLM-critique note.

### E. Sign-up codes, resend timers, password reset and account security (GOV.UK, NIST, OWASP and so on)

63 sources, 28 starred.

- ★ **Android Developers (Google)**: androidx.autofill HintConstants. https://developer.android.com/reference/androidx/autofill/HintConstants
  Used for: A design with one view per digit needs a per-position SMS hint to autofill at all (generateSmsOtpHintForCharacterPosition, positions 1 to 8); the library also has an email-OTP hint for native apps. Cited in: synthesis report; OTP note.
- ★ **Apple Developer**: Security: one-time codes. https://developer.apple.com/documentation/security/one-time-codes
  Used for: iOS detects a one-time code in an SMS and offers it for AutoFill in one-time-code fields, in apps and websites; set the field's content type; domain-bound codes make phishing harder. Cited in: synthesis report; OTP note.
- ★ **Apple Developer Forums (thread quoting Apple's announcement)**: Thread 738690 on iOS 17 code autofill. 2023. https://developer.apple.com/forums/thread/738690
  Used for: Since iOS 17 and macOS Sonoma, codes received in Mail are filled into Safari automatically and can be deleted after use ("Clean Up Automatically"). Cited in: synthesis report; OTP note; email note.
- ★ **Auth0**: useResend hook (Universal Login customisation SDK). https://auth0.com/docs/libraries/acul/react-sdk/API-Reference/Hooks/useResend
  Used for: Default resend timeout of 10 seconds, against 30 seconds at Twilio and Visa and 90 at Entra External ID (seen via search snippet). Cited in: synthesis report; OTP note.
- ★ **Baymard Institute**: Password requirements and password reset. 29 Nov 2022. https://baymard.com/blog/password-requirements-and-password-reset
  Used for: 18.75% of participants who had to recover a password abandoned checkout; delayed or spam-filtered reset emails drove it and one participant waited over six minutes. Show every requirement before typing and prefer length-only rules. Cited in: synthesis report; OTP note.
- ★ **Baymard Institute**: Where to send users after sign-in or reset. 12 Nov 2019. https://baymard.com/blog/account-sign-in-flows
  Used for: 34% of benchmarked sites send signed-in users away from where they meant to go; resetting mid-checkout and landing in the account area disoriented testers. Return users to the page they came from. Cited in: synthesis report; OTP note.
- ★ **Chrome for Developers**: SMS OTP form guide. https://developer.chrome.com/docs/modern-web-guidance/guides/forms/sms-otp-form.md.txt
  Used for: Use one input, not one box per digit (split boxes disrupt autofill, make pasting harder and complicate screen readers); type="text", inputmode="numeric", autocomplete="one-time-code"; not type="number" (drops leading zeros); text at least 16 px so mobile browsers do not zoom; letter-spacing and a monospaced font for a segmented look; examples assume 6 digits. Cited in: synthesis report; OTP note.
- ★ **GitHub Docs**: Verifying new devices when signing in. https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/verifying-new-devices-when-signing-in
  Used for: Sign-in from an unrecognised device without 2FA emails a code to every primary and backup address, and it expires after one hour; a code you did not ask for can mean a compromised password. Help: check the inbox the partial address hints at, allow time, or sign in from a known device; GitHub Mobile is the default since 2022 and passkeys skip the check. Cited in: synthesis report; OTP note; email note.
- ★ **Google Account Help**: Change or reset your password. https://support.google.com/accounts/answer/41078?hl=en
  Used for: Changing or resetting the password signs the user out everywhere except a few listed devices (some with third-party apps, connected home devices); do not reuse an old password. Help for a missing reset email: check spam, junk and bulk folders, add the no-reply sender to contacts, restart recovery, try every address. Cited in: synthesis report; OTP note.
- ★ **GOV.UK (One Login)**: Getting a security code for GOV.UK One Login. Updated 28 Jul 2026. https://www.gov.uk/guidance/getting-a-security-code-for-govuk-one-login
  Used for: Codes are valid for 15 minutes; "Send the code again" works for email and text with no waiting period stated; enter only the newest code; if no email arrives check the address and spam, ask workplace IT, or try another address; an unexpected code may mean someone is trying to sign in, so update your password; a passkey is suggested since 28 Jul 2026. Cited in: synthesis report; OTP note; email note.
- ★ **GOV.UK Design System**: Confirm a phone number pattern. https://design-system.service.gov.uk/patterns/confirm-a-phone-number/
  Used for: The most detailed code spec: 5-digit SMS code in one input (width-4 class plus extra letter-spacing); spaces and hyphens accepted; expires after 15 minutes and a new code gets its own 15 minutes while the old one stays valid; time delay after 10 wrong entries; error messages; no cooldown given and no wording for a blank field or too many attempts. Cited in: synthesis report; OTP note.
- ★ **GOV.UK Design System**: Confirm an email address pattern. https://design-system.service.gov.uk/patterns/confirm-an-email-address/
  Used for: Show the address and let users resend, including to a corrected address; links expire once used, when replaced or when the address changes; explain an expired link and why. Gives no wording and no durations; emails must send instantly in blocking flows. Cited in: synthesis report; OTP note.
- ★ **GOV.UK Design System**: Email addresses pattern. https://design-system.service.gov.uk/patterns/email-addresses/
  Used for: type=email, autocomplete=email, spellcheck=false; wide enough for about 30 characters and support up to 254; allow paste; echo the address back; warn about common typos without blocking; do not ask users to type it twice. Cited in: synthesis report; OTP note.
- ★ **GOV.UK Design System**: Password input component. Introduced March 2024 (Frontend v5.3.0). https://design-system.service.gov.uk/components/password-input/
  Used for: Show/hide button named "Show password"; no confirm-password field; autocomplete new-password or current-password; spellcheck and autocapitalisation off; avoid maxlength; clear the field after a failed sign-in. Cited in: synthesis report; OTP note.
- ★ **GOV.UK Design System**: Passwords pattern. https://design-system.service.gov.uk/patterns/passwords/
  Used for: Minimum length at least 8 and no maximum; block common passwords; no composition rules; allow paste; 5 to 10 attempts before locking or adding checks; reset by time-limited link or code; always email the user after a reset; no security questions. Cited in: synthesis report; OTP note.
- ★ **Microsoft Q&A**: Configuring resend delay and limit for verification (search snippet). https://learn.microsoft.com/en-us/answers/questions/2116397/configuring-resend-delay-and-limit-for-verificatio
  Used for: Microsoft Entra External ID holds resend for 90 seconds in its sign-up and 2FA flows; a customer asked whether it could be shortened. Cited in: synthesis report; OTP note.
- ★ **NHI Management Group**: Account enumeration prevention guide. https://nhimg.org/account-enumeration-prevention-guide
  Used for: Recommends a neutral "check your email" response on sign-up while the existing owner gets an email (a sign-in link, not a code); cites OWASP's testing guide (WSTG-IDNT-04). Cited in: synthesis report; email note.
- ★ **Nielsen Norman Group (NN/g)**: Passwordless Accounts. https://www.nngroup.com/articles/passwordless-accounts/
  Used for: Emailed codes are harder to reach than texted ones (users leave the app, spam filters can catch the message) but easy to paste on desktop; where a site is used on both, let users choose email or text. Cited in: synthesis report; OTP note.
- ★ **NIST**: SP 800-63B-4 (digital identity guidelines, authentication). Page timestamped 26 Aug 2025; replaces SP 800-63B. https://pages.nist.gov/800-63-4/sp800-63b.html
  Used for: Out-of-band codes and issued recovery codes need at least 6 decimal digits, out-of-band sign-in must finish within 10 minutes with each secret used once, email is not allowed for out-of-band sign-in, and emailed recovery codes are valid up to 24 hours. At most 100 consecutive failures are allowed, with waits that may grow from 30 seconds to 1 hour (a new secret does not reset the count); passwords need at least 15 characters alone or 8 with MFA, at least 64 must be allowed, composition rules are banned, and managers and autofill must work. Cited in: synthesis report; OTP note.
- ★ **OWASP**: Authentication Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
  Used for: Same response, timing and status code whether details are wrong, the account is missing or it is locked; sign-up should not reveal a registered address (trading some usability); lockout factors; password minimum 8 with MFA and 15 without, maximum at least 64; allow paste. Cited in: synthesis report; OTP note; email note.
- ★ **OWASP**: Forgot Password Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
  Used for: Same message and timing for known and unknown accounts; rate limit and never lock the account; random, single-use, expiring tokens (no duration given); PINs of 6 to 12 digits; asks for the new password twice; after reset do not sign in automatically, offer to end other sessions and send a confirmation email without the password. Cited in: synthesis report; OTP note; email note.
- ★ **OWASP (ASVS 5.0, chapter V6 Authentication)**: Application Security Verification Standard 5.0, V6. https://raw.githubusercontent.com/OWASP/ASVS/master/5.0/en/0x15-V6-Authentication.md
  Used for: 6.5.4 (L2): out-of-band codes need at least 20 bits of entropy (six random digits is typically enough); 6.5.1 single use; 6.6.3 (L2) rate-limit code checks; 6.3.8 (L3) failed attempts must not reveal whether an account exists, including sign-up and recovery; 6.2.1 password minimum 8 with 15 recommended; 6.2.7 allow paste and managers; 6.2.9 allow 64 or more; 6.3.7 notify users when sign-in details change. Cited in: synthesis report; OTP note.
- ★ **Shopify Help Center**: Troubleshooting login. https://help.shopify.com/en/manual/your-account/logging-in/troubleshooting-login
  Used for: 6-digit recovery and two-step codes, 10-digit codes for long-inactive accounts (30 minutes, "Resend code") and 12-digit two-step recovery codes; more than 5 failed tries may lock the account for 30 minutes; reset links last 48 hours and reset attempts are capped (wait shown on screen, or 24 hours). Help: spam folder, resend, contact support. Cited in: synthesis report; OTP note.
- ★ **Stytch**: Account enumeration (B2B platform docs). https://stytch.com/docs/b2b/resources/platform/account-enumeration
  Used for: Argues enumeration poses little danger for non-sensitive consumer apps; one vendor position on enumeration. Cited in: synthesis report; email note.
- ★ **Twilio**: Best practices for retry logic in SMS 2FA. https://www.twilio.com/blog/best-practices-retry-logic-sms-2fa
  Used for: Resend disabled about 30 seconds with the countdown in the button label; example escalation 30, 40, 60, 90 and 120 seconds, then 10 minutes; Verify allows 5 sends per 10 minutes; offer a voice call only after several SMS attempts because of toll-fraud risk. Cited in: synthesis report; OTP note.
- ★ **Visa Product Design System**: One time passcode pattern (page unreadable; seen via search summary). https://design.visa.com/patterns/one-time-passcode/
  Used for: Reportedly builds in a 30-second cooldown once a resend starts, to prevent duplicate requests. Cited in: synthesis report; OTP note.
- ★ **web.dev (Eiji Kitamura)**: SMS OTP form best practices. Date not shown. https://web.dev/articles/sms-otp-form
  Used for: The only example uses a single input; autocomplete="one-time-code", optional pattern \d{6}; the WebOTP sample submits as soon as a code arrives; iOS 14 Safari handles domain-bound SMS (last line @domain #code); from macOS Big Sur codes on a linked iPhone appear in desktop Safari; Chrome on Android uses WebOTP. Cited in: synthesis report; OTP note.
- ★ **web.dev (Sam Dutton)**: Sign-in form best practices. Date not shown. https://web.dev/articles/sign-in-form-best-practices
  Used for: A visible "Forgot password" link; do not double up inputs; show/hide as a type="button" labelled "Show password" / "Hide password"; describe rules with aria-describedby; clear the form after a change; type="email" with autocomplete="username"; current-password to sign in and new-password to sign up or reset. Cited in: synthesis report; OTP note.
- **9to5Google**: Report on Google Messages passing SMS codes to Android autofill. 2020. https://9to5google.com/2020/02/10/autofill-code-google-messages/
  Used for: Only evidence found for Android code autofill; none found that Android's built-in autofill suggests codes from Gmail. Cited in: OTP note.
- **Android Developers (Google)**: Compose text input (secure text field). https://developer.android.com/develop/ui/compose/text/user-input
  Used for: Recommended for passwords: hides input by default and disables cut and copy; display modes Hidden (desktop default), Visible and RevealLastTyped (mobile default); a separate quick guide covers a show/hide toggle. Cited in: OTP note.
- **Apple**: Human Interface Guidelines: Text fields. Last change-log entry 5 Jun 2023. https://developer.apple.com/design/human-interface-guidelines/text-fields
  Used for: Offer a Clear button and validate where it makes sense. The page has no AutoFill or one-time-code guidance. Cited in: OTP note.
- **Apple Developer Forums**: Thread 810439 on email code autofill. https://developer.apple.com/forums/thread/810439
  Used for: With thread 738690: Apple's documentation covers SMS codes but not how email codes should be formatted, and one developer reported email autofill failing in a popular app despite the autocomplete attribute. Cited in: OTP note.
- **Apple Support**: Two-factor authentication for Apple Account. https://support.apple.com/102660
  Used for: Two-factor codes are six digits and appear on trusted devices or by text or call; email codes appear in some flows. Cited in: email note.
- **Clerk**: User enumeration protection. https://clerk.com/docs/guides/secure/user-enumeration-protection
  Used for: Strict mode withholds account-existence feedback until identity is verified; one vendor position on sign-up and reset enumeration. Cited in: email note.
- **Cult of Mac**: iOS 17 autofill of verification codes from Mail into Safari. https://www.cultofmac.com/news/ios-17-autofill-verification-codes-safari-mail-app
  Used for: Noted it was unclear whether third-party mail apps feed codes to Safari. Cited in: OTP note; email note.
- **Equalify (open-source dashboard source)**: otp-validation-form.tsx. https://equalify.uic.edu/EqualifyEverything/equalify-dashboard/blob/ab2b1140ac31c80cc4c90e6e8a749bee954d1585/src/components/forms/auth/otp-validation-form.tsx
  Used for: Puts the remaining seconds in the resend button label and sets aria-live and aria-disabled on the button (search snippet; host as written in the notes). Cited in: OTP note.
- **GitHub (changelog)**: Verified devices. 1 Jul 2019 (from the URL). https://github.blog/changelog/2019-07-01-verified-devices/
  Used for: Cited with the docs page for GitHub's emailed device-verification codes: they go to every primary and backup address and expire in 1 hour; GitHub Mobile has been the default since 2022 and passkeys skip the check. Cited in: email note.
- **GitHub (community discussion)**: Community discussion 119418 on delayed device-verification emails. 2024 incident. https://www.Github.com/orgs/community/discussions/119418
  Used for: One community commenter said codes arrived 15 to 30 minutes late, after they had expired (anecdotal). The address is written with a capital G in the host. Cited in: OTP note.
- **GitHub Docs**: Troubleshooting email verification (search snippet). https://docs.github.com/en/account-and-profile/how-tos/email-preferences/troubleshooting-email-verification
  Used for: GitHub's email-address verification links last 24 hours. Cited in: OTP note.
- **GitHub Status**: Incident: delayed device-verification emails. 2024. https://status.github.com/incidents/b6f4j9ljz9r6
  Used for: A 2024 incident delayed verification emails for users signing in on new devices; one community commenter said codes arrived 15 to 30 minutes late, after they had expired (anecdotal). Cited in: OTP note.
- **GOV.UK Design System**: Create accounts pattern. https://design-system.service.gov.uk/patterns/create-accounts/
  Used for: Only ask for an account when users need to keep accessing data; say "Create an account", not "Register" or "Sign up"; label fields "Create a username" and "Create a password"; avoid CAPTCHAs. Cited in: OTP note.
- **GOV.UK Design System backlog**: Issue 25 (seen in a search listing, not opened in full). https://github.com/alphagov/govuk-design-system-backlog/issues/25
  Used for: Suggests calling the code a "security code" rather than "2FA". Cited in: email note.
- **MacRumors**: iOS 17 verification code automatic clean-up. 5 Jun 2023 (from the URL). https://www.macrumors.com/2023/06/05/ios-17-verification-code-automatic-clean-up/
  Used for: Codes received in Mail are filled into Safari automatically and can be deleted after use ("Clean Up Automatically"). Cited in: email note.
- **MacRumors**: iOS 26 and macOS Tahoe expand one-time-code autofill (search snippet, low confidence). https://www.macrumors.com/2025/13/06/ios-26-macos-tahoe-expand-one-time-code-autofill/
  Used for: Reportedly extends code autofill beyond Messages to third-party apps. The date segment 13/06 in the address looks wrong; kept as written. Cited in: OTP note.
- **MDN Web Docs**: autocomplete attribute. Page last modified 27 Aug 2026. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/autocomplete
  Used for: Defines one-time-code as a one-time password used to verify identity. Cited in: OTP note.
- **Microsoft Q&A**: Microsoft not sending verification code (search snippet). https://learn.microsoft.com/en-gb/answers/questions/3876721/microsoft-not-sending-verification-code
  Used for: An answer suggests waiting 5 to 10 minutes before asking for another code. Cited in: OTP note.
- **Microsoft Support (KB 2588120)**: Admin self-service password reset (search snippet). https://support.microsoft.com/kb/2588120/el
  Used for: For Microsoft 365, Intune and Azure the reset code and link last 10 minutes (another version of the article gives 60 minutes to finish); no lifetime was found for consumer Microsoft account codes. Cited in: OTP note.
- **Nielsen Norman Group (NN/g)**: Checklist for registration and login forms on mobile (search snippet). https://www.nngroup.com/articles/checklist-registration-login/
  Used for: Password recovery should work on any device; the mobile checklist keeps masking on by default with a show option. Cited in: OTP note.
- **Nielsen Norman Group (NN/g)**: Disclosing password constraints (video). https://www.nngroup.com/videos/disclosing-password-constraints/
  Used for: Show password rules before the user types, not only after a failed attempt; offer a way to unmask and a strength meter. Cited in: OTP note.
- **Nielsen Norman Group (NN/g)**: Stop Password Masking. https://www.nngroup.com/articles/stop-password-masking/
  Used for: Older article arguing masking costs more than it protects; the newer mobile checklist keeps masking by default with a show option. Cited in: OTP note.
- **Nielsen Norman Group (NN/g)**: Website forms top 10. https://www.nngroup.com/articles/web-form-design/
  Used for: Listed with the other NN/g sources for password-form guidance (show requirements before typing, unmask option). Cited in: OTP note.
- **Notion Help**: I can't log in (search snippet). https://www.notion.com/help/cant-log-in
  Used for: Emailed verification codes are one of several sign-in options beside passwords, Google or Apple accounts, SSO and passkeys; no official expiry found. Cited in: OTP note.
- **Notion Help**: Log in and out (search snippet). https://notion.com/help/log-in-and-out
  Used for: Emailed verification codes are one of several sign-in options beside passwords, Google or Apple accounts, SSO and passkeys; no official expiry found. Cited in: OTP note.
- **Okta Support**: Email authenticator resend prompt timer behaviour (search snippet). https://support.okta.com/help/s/article/Email-Authenticator-Resend-Prompt-Timer-Behavior
  Used for: The resend timer cannot be tuned directly; the article lists workarounds. Cited in: OTP note.
- **OS X Daily**: How to AutoFill a security code from Mail on iPhone, iPad and Mac. 14 Feb 2024. https://osxdaily.com/2024/02/14/how-autofill-security-code-mail-iphone-ipad-mac/
  Used for: The email account must be set up in Apple Mail on that device; commenters say it works only in Safari and can be slow if Mail is not running; an iOS 17 setting can delete used codes. Cited in: OTP note.
- **OWASP**: Multifactor Authentication Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
  Used for: Lists the weaknesses of email as a factor (mailbox often lacks MFA, reused passwords, code arrives on the same device, phishing) and says to tell the user about a failed second-factor attempt with time, browser and location. Cited in: OTP note.
- **pvacodes (third-party site)**: Stripe verification code: why you need it and how to troubleshoot. https://pvacodes.com/stripe-verification-code-why-you-need-it-and-how-to-troubleshoot-problems
  Used for: Claims Stripe codes last 5 to 10 minutes; unverified. No official code lifetimes were found for Google, Microsoft consumer accounts, Apple Account, Slack, Notion, Stripe, Linear, Figma or Vercel. Cited in: OTP note.
- **shadcn.io**: Input OTP with resend flow (search snippet). https://www.shadcn.io/examples/input-otp-otp-with-resend-flow
  Used for: A shadcn/ui-based OTP example uses a 60-second resend wait. Cited in: OTP note.
- **Slack Help**: Sign in to Slack. https://slack.com/help/articles/212681477
  Used for: Signing in by email asks for the address, then a code from the inbox (passkeys and SSO are alternatives); no official expiry found. If a code does not arrive, check spam and ask IT to allow @slack.com and @slack-mail.com. Cited in: OTP note; email note.
- **Syncfusion**: React OTP input accessibility. https://ej2.syncfusion.com/react/documentation/otp-input/accessibility
  Used for: Their boxes turn browser autocomplete off by default; the page does not say how paste or SMS autofill behave (same finding for Telerik's page). Cited in: OTP note.
- **Telerik**: OTPInput accessibility. https://www.telerik.com/design-system/docs/components/otpinput/accessibility
  Used for: Its boxes turn browser autocomplete off by default; the page does not say how paste or SMS autofill behave (same finding for Syncfusion's page). Cited in: OTP note.
- **Telnyx**: Verify integration examples (search snippet). https://developers.telnyx.com/docs/identity/verify/integration-examples
  Used for: Locks resend for about 30 seconds after sending, shows a countdown to the code's expiry and gives the expired state its own message and resend action. Cited in: OTP note.
- **Visa Product Design System**: One time passcode task flows (companion page, not read). https://design.visa.com/patterns/one-time-passcode/task-flows/
  Used for: Linked beside the Visa pattern page; no separate figures taken from it. Cited in: OTP note.

### F. Transactional and account emails

90 sources, 32 starred.

- ★ **Android Central**: Gmail for Android now finds your verification codes. 21 Sep 2026. https://www.androidcentral.com/apps-software/gmail/gmail-for-android-now-finds-your-verification-codes
  Used for: The Android and iOS apps show a "Copy code" card under the subject line for detected verification codes, with a one-tap button; a button in the inbox list also appears but is unreliable; not wired into Gboard; no Google announcement was cited. Cited in: synthesis report; email note.
- ★ **AWeber**: Why is my message clipped in Gmail? https://docs.aweber.com/message-editors/messages/why-is-my-message-clipped-in-gmail
  Used for: Gmail clips messages whose HTML passes about 102 KB (102,000 bytes) and hides the rest behind "View entire message"; image file sizes do not count, only markup. Cited in: synthesis report; email note.
- ★ **caniemail**: @font-face support page. Last tested 19 Dec 2023. https://www.caniemail.com/features/css-at-font-face/
  Used for: Outlook for Windows 2007-2019 ignores remote fonts and falls back to Times New Roman when a custom face leads the stack, so a system font stack with an Outlook-only Arial fallback is the safe choice. Cited in: synthesis report; email note.
- ★ **caniemail**: color-scheme meta tag support page. Last tested 16 Sep 2026. https://www.caniemail.com/features/html-meta-color-scheme/
  Used for: Gmail iOS and Android support only the value "light only"; Good Email Code advises against it except as a quick fix because it also blocks Apple Mail's dark styles. Cited in: synthesis report; email note.
- ★ **caniemail**: prefers-color-scheme support page. Last tested 8 Mar 2023. https://www.caniemail.com/features/css-at-media-prefers-color-scheme/
  Used for: Worked in only about 42% of clients (41.86%) and in no version of Gmail; Outlook adds data-ogsc and data-ogsb attributes in dark mode. Cited in: synthesis report; email note.
- ★ **Clean Email**: Email industry report 2026 (2025 data). https://clean.email/blog/insights/email-industry-report-2026
  Used for: Vendor estimate of email client shares: Apple Mail 48-53.67% and Gmail about 27-30.7% of opens. Cited in: synthesis report; email note.
- ★ **Email on Acid**: Custom font stacks in Outlook. https://www.emailonacid.com/blog/article/email-development/custom-font-stacks-in-outlook/
  Used for: Calls Outlook's drift to Times New Roman its top long-running problem; older versions (2003, 2007, 2013) show it whenever the stack names a custom typeface; fix by moving the custom font to the end of the stack or using attribute selectors Outlook skips. Cited in: synthesis report; email note.
- ★ **Good Email Code**: Base template. Updated 9 Oct 2026 (per the note). https://www.goodemailcode.com/email-code/template
  Used for: Wrapper uses font-size:max(16px, 1rem) (Apple Mail defaults to 12 px) and x-apple-disable-message-reformatting; duplicate lang and dir on the wrapper and xml:lang on body for Windows Outlook; "light only" stops Gmail's forced dark mode but blocks Apple Mail's dark styles; the title may show in previews, so keep the code out of it. Cited in: synthesis report; email note.
- ★ **Good Email Code**: CTA link (bulletproof button). https://www.goodemailcode.com/email-code/link-button
  Used for: No VML and em units so the button scales with text; in Windows Outlook the corners are square, width and height are ignored and two-line labels fail; never add role="button" or role="link" to non-links (a plain a href works everywhere). Cited in: synthesis report; email note.
- ★ **Google (Workspace Admin Help)**: Email sender guidelines. https://support.google.com/a/answer/81126
  Used for: All senders to personal Gmail accounts need SPF or DKIM, TLS and RFC 5322 formatting and a spam rate under 0.3% (target 0.1%); over 5,000 a day also needs DMARC. Never hide content with HTML or CSS; no emoji imitating verification marks; Re: and Fwd: only for real replies. Cited in: synthesis report; email note.
- ★ **GOV.UK Notify**: Links and URLs. https://www.notifications.service.gov.uk/using-notify/links-and-URLs
  Used for: Link text is allowed for long or complex addresses, but show the full address when the recipient may not expect the message; avoid third-party shorteners (destination hidden, links break in provider outages); never use "click here". Cited in: synthesis report; email note.
- ★ **GOV.UK Service Manual**: Planning and writing emails and text messages. Updated 3 Oct 2017. https://www.gov.uk/service-manual/design/sending-emails-and-text-messages
  Used for: A plain sequence of sender, subject, greeting, short body and sign-off; previews show the opening sentence and subjects get cut, so lead with the key point; one important point per message; state the deadline; include contact details and any reference number. Cited in: synthesis report; email note.
- ★ **Kinde community**: Updates on showing OTP in email subject for passwordless auth. https://community.kinde.com/kinde-slack-MwRbHFzjxZ69/updates-on-showing-otp-in-email-subject-for-passwordless-auth-TnkhnzxYy7Kt
  Used for: Kinde's team cites lock-screen visibility as the reason not to put codes in subjects, floated an off-by-default admin option, and noted translated subjects add friction. One member said Slack's login email carries the code in its subject (anecdotal). Cited in: synthesis report; email note.
- ★ **Klaviyo (help centre)**: Optimal email template width reference. https://help.klaviyo.com/hc/en-us/articles/115001435352-Optimal-email-template-width-reference
  Used for: The editor defaults to 600 px, a width inherited from desktop preview panes that were 500-600 px wide; test across clients before going wider. Community recreations of Linear, Twitch and Plaid emails sit at 560 px, 580 px and a 360 px card. Cited in: synthesis report; email note.
- ★ **Litmus**: The ultimate guide to dark mode for email marketers. Client table of Feb 2025. https://www.litmus.com/blog/the-ultimate-guide-to-dark-mode-for-email-marketers
  Used for: Apple Mail leaves designed emails alone; Outlook.com and the Outlook apps partly invert; Gmail on iOS fully inverts; Windows Mail fully inverts. A practitioner write-up reverses Litmus's classification for Gmail on Android and classic Outlook. Cited in: synthesis report; email note.
- ★ **Mailpeek on DEV**: Dark mode is still breaking your HTML emails. 5 March (year not shown). https://dev.to/mailpeek/dark-mode-is-still-breaking-your-html-emails-here-is-the-logic-to-fix-it-g5c
  Used for: Gmail web leaves emails alone; Gmail iOS and Android fully invert; classic Outlook and Apple Mail without a declared scheme invert partly; pure #fff and #000 swap first; transparent logos vanish. Reverses Litmus's Gmail Android and classic Outlook labels, so test on real devices. Cited in: synthesis report; email note.
- ★ **Microsoft Tech Community**: New Outlook for Windows: a guide to product availability. https://techcommunity.microsoft.com/t5/outlook-blog/new-outlook-for-windows-a-guide-to-product-availability/ba-p/4078895
  Used for: Microsoft commits to supporting existing classic Outlook installs through at least 2029; no end date is set. Cited in: synthesis report; email note.
- ★ **NSW Government (email toolkit)**: Accessibility for email designers. https://email.digital.nsw.gov.au/design/accessibility-for-email-designers
  Used for: One column, same section order and button placement in every email; left-aligned text; body 16 px on a 24 px line (never below 16 px on mobile); touch targets at least 44x44 px; contrast 4.5:1 and 3:1 for large text (18.66 px regular or 14 px bold); key content as real text; specific link labels. Cited in: synthesis report; email note.
- ★ **NSW Government (email toolkit)**: Type scale. https://email.digital.nsw.gov.au/styles/typography/type-scale
  Used for: Body 16 px, large 18, small 14, extra small 12; headlines 20, 24 and 30 px; body small should not carry key notices or links; extra small only for required footer or technical text. Cited in: synthesis report; email note.
- ★ **Postmark (ActiveCampaign)**: Password reset email best practices. Updated 23 Feb 2024. https://postmarkapp.com/guides/password-reset-email-best-practices
  Used for: Clear sender and subject (for example "Reset your Stripe password"); a large reset button and a real hyperlink rather than a long token URL; expiry stated and a quick way to request a new link (5 minutes or 24 hours as examples); same screen whether or not the account exists; report and "I didn't make this request" options; delivery slower than about 20 seconds feels slow. Cited in: synthesis report; email note.
- ★ **Really Good Emails**: Classic vs new Outlook rendering changes. 23 Jul 2026. https://reallygoodemails.com/school/blog/classic-vs-new-outlook-rendering-changes
  Used for: New Outlook for Windows does not interpret VML, renders border-radius and has partial media-query support (like Outlook.com); classic Outlook squares the corners and Microsoft supports it until at least 2029 with no end date set. Cited in: synthesis report; email note.
- ★ **Resend**: 6 tips for accessible emails. Published 28 May 2026, updated 27 Aug 2026. https://resend.com/blog/6-tips-for-accessible-emails
  Used for: Summarises the Email Markup Consortium's 2026 analysis of 376,348 emails: only 8 (0.002%) passed every check; about 96% lacked lang and dir, 84% did not mark layout tables, 74% had no h1, 45% had no title and more than half failed 4.5:1 contrast. Set lang and dir, role="presentation" on layout tables. Cited in: synthesis report; email note.
- ★ **Resend**: Email changes coming to iOS 18 (title taken from the address). https://www.resend.com/blog/email-changes-coming-to-ios-18
  Used for: Reported that hidden preheader text is skipped by Apple Mail's summaries; Oracle's tests suggest Apple sometimes rewrites preheader copy. Cited in: synthesis report; email note.
- ★ **Resend**: The future of email verification. https://resend.com/blog/the-future-of-email-verification
  Used for: Examples use six-digit numeric codes with the word "code" in both subject and body; a proposed OTP-Token email header would carry the code and origin but no email client reads it yet; WebOTP and autocomplete="one-time-code" are described for SMS. Cited in: synthesis report; email note.
- ★ **Resend (React Email demo recreation of AWS)**: AWS verification email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/magic-links/aws-verify-email.tsx
  Used for: Code in 36 px bold, centred, under a bold "Verification code" label with a 10-minute validity note (six digits); white card in a #eee frame with a navy header band; content padding 25 px top and bottom, 35 px sides; body 14 px on a 24 px line, heading 20 px, footer 12 px; logo 75x45 px. Cited in: synthesis report; email note.
- ★ **Resend (React Email demo recreation of Linear)**: Linear login code email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/magic-links/linear-login-code.tsx
  Used for: Max width 560 px, no card, left-aligned; body 15 px at 1.4, heading 24 px; the code as a monospace bold 21 px chip on #dfe1e4, with the link and code lasting 5 minutes and the code as the button's fallback; button white 15 px text on #5e6ad2 with 11 x 23 px padding; 42 px logo. Cited in: synthesis report; email note.
- ★ **Resend (React Email demo recreation of Plaid)**: Plaid verify-identity email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/magic-links/plaid-verify-identity.tsx
  Used for: A 360 px card with a 1 px #eee border, 4 px radius and a soft shadow; body 15 px on 23 px, heading 20 px; the code 32 px bold with 6 px letter-spacing and 40 px line height, centred in a 280 px grey box, in Helvetica Neue Bold (not monospace), six digits; "Not expecting this email?" with a contact address. Cited in: synthesis report; email note.
- ★ **Resend (React Email demo recreation of Twitch)**: Twitch password-changed email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/reset-password/twitch-reset-password.tsx
  Used for: Max width 580 px; logo 114 px wide, centred, first element; centred logo and footer with a left-aligned body; names the change with its date and time, says no action is needed if it was you and otherwise to reset the password immediately; tip on strong passwords and a "contact Support" link. Cited in: synthesis report; email note.
- ★ **SellCell**: Most popular email provider by number of users. Feb 2026. https://sellcell.com/blog/most-popular-email-provider-by-number-of-users
  Used for: Vendor estimate of email client shares: Apple about 45.5% and Gmail about 23.5%. Cited in: synthesis report; email note.
- ★ **Stripo**: AI summaries in email clients: what Gmail and Apple Mail changes mean for marketers. https://stripo.email/blog/ai-summaries-in-email-clients-what-gmail-and-apple-mail-changes-mean-for-marketers/
  Used for: On devices with Apple Intelligence, Apple Mail's summaries can replace the sender's preheader in the message list, so the first sentence of the body has to work as the preview. Cited in: synthesis report; email note.
- ★ **UC San Diego**: Email campaign accessibility checklist. https://accessibility.ucsd.edu/checklists/email-campaign.html
  Used for: Touch targets of at least 44 px; avoid complex tables and multi-column layouts; reading order follows visual order; interface elements at least 3:1; test with VoiceOver, JAWS and NVDA, keyboard only, and in Apple Mail, Outlook and Gmail. Cited in: synthesis report; email note.
- ★ **WooCommerce**: Email HTML best practices. https://developer.woocommerce.com/docs/features/email/email-html-best-practices/
  Used for: Classic Outlook ignores max-width, so the sample wraps a max-width:600px div in an Outlook-only conditional table with width="600"; a different width must change both values. Cited in: synthesis report; email note.
- **9to5Mac**: How to auto-delete iPhone 2FA codes with iOS 17. https://9to5mac.com/2023/10/31/how-to-auto-delete-iphone-2fa-codes-with-ios-17/
  Used for: iOS 17 can delete codes received in Mail after use ("Clean Up Automatically"), alongside Mail-to-Safari code autofill. Cited in: email note.
- **ActiveCampaign**: Email buttons. https://www.activecampaign.com/blog/email-buttons
  Used for: Treats the padded HTML button as the default and adds VML only where classic Outlook audiences are large. Cited in: email note.
- **Android Authority**: Gmail copy-2FA-codes button in the inbox (seen via search summaries). https://www.androidauthority.com/gmail-copy-2fa-codes-inbox-3713263/
  Used for: Summaries say the web version lacked it at launch and give app versions 2026.09.07.x (Android) and 6.0.260907 (iOS); not opened in full. Cited in: email note.
- **Apple (Mac User Guide)**: Mail summaries setting. https://support.apple.com/guide/mac-help/mchlb2dbea8f
  Used for: Describes a user setting that shows the first lines of a message instead of summaries; no sender-side opt-out was confirmed. Cited in: email note.
- **Apple Developer**: Safari HTML reference: supported meta tags. https://developer.apple.com/library/iad/documentation/AppleApplications/Reference/SafariHTMLRef/Articles/MetaTags.html
  Used for: format-detection is an Apple extension that controls phone-number detection in Safari on iOS. Cited in: email note.
- **caniemail (raw data)**: @font-face support data. Last tested 19 Dec 2023. https://raw.githubusercontent.com/hteumeuleu/caniemail/main/_features/css-at-font-face.md
  Used for: Supported in Apple Mail and Thunderbird; not in Gmail (Roboto and Google Sans work only because Gmail embeds them), Outlook.com, Outlook for Mac, iOS or Android, Yahoo or AOL; Outlook for Windows 2007-2019 ignores remote fonts and falls back to Times New Roman. Cited in: email note.
- **caniemail (raw data)**: color-scheme meta tag support data. Last tested 16 Sep 2026. https://raw.githubusercontent.com/hteumeuleu/caniemail/main/_features/html-meta-color-scheme.md
  Used for: Apple Mail macOS 16 and Thunderbird 102 support it; Gmail iOS and Android partly (only "light only"); not Gmail web, any Outlook, Yahoo or Samsung Email. Cited in: email note.
- **caniemail (raw data)**: prefers-color-scheme support data. Last tested 8 Mar 2023; about 41.86% overall. https://raw.githubusercontent.com/hteumeuleu/caniemail/main/_features/css-at-media-prefers-color-scheme.md
  Used for: Supported in Apple Mail (macOS 12.4+, iOS 13+), Outlook for Mac, Outlook.com, Outlook iOS and Android, Samsung Email 6.1; not in Gmail on any platform, Outlook for Windows 2003-2019, Yahoo or AOL. Outlook adds data-ogsc and data-ogsb attributes in dark mode. Cited in: email note.
- **Courier**: Dark mode email design (seen via search summary). https://www.courier.com/blog/dark-mode-email-design
  Used for: With eSputnik and Omnisend, lists desktop Outlook as full inversion; Litmus and Mailpeek disagree on which of Gmail Android and classic Outlook inverts partly, so test on real devices. Cited in: email note.
- **Courier**: Fonts in email: what works, what breaks and how to fix it. https://www.courier.com/blog/fonts-in-email-what-works-what-breaks-and-how-to-fix-it
  Used for: Sources disagree on Outlook's default font: Litmus says Times New Roman, while Courier and Email on Acid say Calibri. Cited in: email note.
- **DEV Community (aulate)**: Bulletproof email buttons for Outlook: VML and accessible HTML. https://dev.to/aulate/bulletproof-email-buttons-for-outlook-vml-accessible-html-4424
  Used for: A combined pattern: layout table, a VML roundrect in an mso conditional, and an HTML link for other clients. Cited in: email note.
- **Droid Life**: Gmail's new copy-code button speeds up authentication. 21 Sep 2026 (from the URL). https://www.droid-life.com/2026/09/21/gmails-new-copy-code-button-speeds-up-authentication/
  Used for: Cited with Android Central for the Gmail "Copy code" card and button in the inbox list. Cited in: email note.
- **Email on Acid**: How to code accessible emails. Sep 2021. https://www.emailonacid.com/blog/article/email-development/how-to-code-accessible-emails/
  Used for: role="presentation" on layout tables; one main h1 with headings in order; aria-hidden="true" for decorative duplicates but never on links or buttons; live-text buttons rather than image buttons; preview with several screen readers. Cited in: email note.
- **ExpressVPN (blog)**: Google critical security alert. https://www.expressvpn.com/blog/google-critical-security-alert/
  Used for: A third-party blog says Google's alert has a "Check activity" button that opens the relevant log entry (secondhand). Cited in: email note.
- **freeCodeCamp**: Dark mode in HTML email: everything you need to know. Dec 2019. https://www.freecodecamp.org/news/dark-mode-in-html-email-everything-you-need-to-know/
  Used for: Historically Apple Mail inverted only transparent or unset backgrounds; swap light and dark variants by media query and hide one with mso-hide: all; clients do not recolour images; avoid pure white text, with about 11.5:1 main-text contrast as a middle ground. Cited in: email note.
- **Gladly (help centre)**: One-time password email template. https://help.gladly.com/docs/one-time-password.md
  Used for: Template subject is "Your [Brand Name] verification code", with no code in the subject. Cited in: email note.
- **Good Email Code**: Index page. https://www.goodemailcode.com/
  Used for: Advises keeping table layouts to a minimum; the wrapper carries role="article", aria-roledescription="email" and an aria-label set to the subject; has pages on ARIA landmarks, visually hidden text, text in images and whether to use an h1. Cited in: email note.
- **Good Email Code**: Preview text. https://www.goodemailcode.com/email-code/preheader
  Used for: Repeat groups of &#8199;&#65279;&#847; after the preheader so body text does not spill into the preview; &#847; alone stopped working in Yahoo and AOL by late 2022; some Android apps (GMX, Web.de, Mail.com, 1&1, K-9) build the preview from the plain-text part. Cited in: email note.
- **Google Account Help**: Security activity. https://support.google.com/accounts/answer/6076895
  Used for: The page to visit to check that a security alert is real (covers the last 28 days), rather than clicking links in the email. Cited in: email note.
- **Google Account Help**: Security alerts. https://support.google.com/accounts/answer/2590353
  Used for: Google emails every time the password or a recovery option changes; no action is needed if you made the change; to check an alert is real, visit the security activity page (last 28 days) rather than click links in the email. Cited in: email note.
- **Google Cloud (Identity Platform)**: Email enumeration protection. https://docs.cloud.google.com/identity-platform/docs/admin/email-enumeration-protection
  Used for: Projects created before 15 Sep 2023 lack enumeration protection by default; one vendor position on enumeration. Cited in: email note.
- **GoSkills**: New Outlook vs old Outlook. https://www.goskills.com/microsoft-office/resources/new-outlook-vs-old-outlook
  Used for: One of two reports that conflict on whether enterprise E3/E5 users will be switched automatically in March 2027 (the other is Office Watch). Cited in: email note.
- **GOV.UK Service Manual**: How to email your users. Updated 16 Apr 2025. https://www.gov.uk/service-manual/technology/how-to-email-your-users
  Used for: Services must show every URL in full and avoid shortened links, redirects and tracking links; never put sensitive data or attachments in an email or ask for personal details such as a date of birth; include the recipient's full name; use DMARC, DKIM, SPF and TLS; let users reply and have someone read the replies; run periodic checks and monitoring. Cited in: email note.
- **Harvard HUIT**: Creating accessible emails. https://accessibility.huit.harvard.edu/creating-accessible-emails
  Used for: Keep alt text short and do not repeat the body copy; words inside an image must also appear in the body or the alt text. Cited in: email note.
- **ICANN mailing list archive**: Forwarded GitHub email (Nov 2023). https://mm.icann.org/pipermail/npoc-ec/2023-November/001579.html
  Used for: The subject "[GitHub] Please verify your device" appears in public mailing-list archives where the email was forwarded. Cited in: email note.
- **IETF (RFC Editor)**: RFC 2046, section 5.1.4 (multipart/alternative). https://www.rfc-editor.org/rfc/rfc2046#section-5.1.4
  Used for: Parts go in increasing order of preference, so the plain text comes first and the HTML last. Cited in: email note.
- **IndieWeb wiki**: x-apple-data-detectors. https://indieweb.org/x-apple-data-detectors
  Used for: The CSS hook is proprietary, and a commenter reports it fails in Outlook.com and Office 365. Cited in: email note.
- **janogarcia (GitHub gist)**: Widely shared email-development gist (title not given in the notes). https://gist.github.com/janogarcia/4977a2346cbc7e52334b
  Used for: Suggests a 16-18 px base size with a 600 px maximum content width. Cited in: email note.
- **Klaviyo (help centre)**: Why is my email being clipped? https://help.klaviyo.com/hc/en-us/articles/115000591251-Why-Is-My-Email-Being-Clipped-
  Used for: Gmail clips HTML over about 102 KB; Klaviyo also mentions a smaller, unevenly applied cap on iOS; test by sending to a Gmail address and looking for the "[Message clipped]" notice. Cited in: email note.
- **Litmus**: Email client market share. July 2026; over a billion opens. https://www.litmus.com/email-client-market-share
  Used for: Apple and Gmail together are close to 90% of opens; Apple's figure includes privacy-protected opens and most desktop Outlook opens cannot be told apart. Cited in: email note.
- **Litmus**: Special characters, emojis, line breaks and more tricks for screen readers. https://www.litmus.com/blog/special-characters-emojis-line-breaks-more-tricks-for-optimizing-your-emails-for-screen-readers
  Used for: Lists special characters and line breaks among the elements that cause trouble for screen readers; no source tested how readers voice an emailed code (digit by digit or as one number). Cited in: email note.
- **Litmus**: The ultimate guide to web fonts. https://www.litmus.com/blog/the-ultimate-guide-to-web-fonts/
  Used for: Says Outlook's default font is Times New Roman, while Courier and Email on Acid say Calibri. Cited in: email note.
- **Litmus**: Understanding retina images in HTML email. https://www.litmus.com/blog/understanding-retina-images-in-html-email/
  Used for: Background for exporting images at 2x the displayed size for sharp screens. Cited in: email note.
- **Mailchimp**: HTML email basics (template reference). https://templates.mailchimp.com/getting-started/html-email-basics/
  Used for: Allows 600-800 px email width, tied to preview-pane sizes (Salesforce suggests a 600-650 px maximum). Cited in: email note.
- **MailerLite**: Newsletter header design. https://www.mailerlite.com/blog/newsletter-header-design
  Used for: Suggests a logo-only header 70-100 px tall; export images at 2x the displayed size for sharp screens. Cited in: email note.
- **Mailtrap**: Email template size (AMP page). https://mailtrap.io/blog/email-template-size/amp/
  Used for: Of the sources found, only Mailtrap discusses transactional templates, with a wider 600-1200 px band; no source compared 600 and 640 px directly. Says to export images at 2x the displayed size for sharp screens. Cited in: email note.
- **Maizzle (docs on Mintlify)**: Button examples. https://www.mintlify.com/maizzle/maizzle.com/examples/buttons
  Used for: Says CSS alone can keep the whole button clickable in Outlook. Cited in: email note.
- **Medium (python-javascript-php-html-css)**: Managing CSS inversion in HTML emails in dark mode for iOS and Gmail. Undated. https://medium.com/@python-javascript-php-html-css/managing-css-inversion-in-html-emails-in-dark-mode-for-ios-gmail-d9f8f0d3bce0
  Used for: Reports that the Gmail iOS app ignores light-enforcing meta tags while Outlook for iOS honours them, which conflicts with caniemail's September 2026 test showing Gmail now honours "light only". Cited in: email note.
- **Microsoft Q&A**: Answer on Outlook on the web dropping button backgrounds. https://learn.microsoft.com/en-us/answers/a/12348625
  Used for: Put the background and padding on the td, the typography on the a, and add a VML fallback for desktop Outlook. Cited in: email note.
- **Microsoft Support**: Fix NDR error 550 5.7.515 in Outlook.com. https://support.microsoft.com/en-US/Outlook/fix-ndr-error-550-5-7-515-in-outlook-com
  Used for: The rejection error for bulk senders to Outlook.com who fail SPF, DKIM or DMARC checks. Cited in: email note.
- **Microsoft Tech Community**: Strengthening the email ecosystem: outlook's new requirements for high-volume senders. 2 Apr 2025. https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem/4399730
  Used for: From 5 May 2025, senders of more than 5,000 messages a day to Outlook.com, Hotmail and Live must pass SPF and DKIM and publish DMARC (at least p=none); failing mail goes to Junk and may be rejected with error 550 5.7.515. Cited in: email note.
- **NewsBytes**: Gmail adds a copy-code button for 2FA on Android and iOS (seen via search summary). https://www.newsbytesapp.com/news/science/gmail-adds-copy-code-button-for-2fa-on-android-ios/tldr
  Used for: Summaries say the web version lacked it at launch and give app versions 2026.09.07.x (Android) and 6.0.260907 (iOS); not opened in full. Cited in: email note.
- **Noble Desktop**: Bulletproof buttons in Outlook. https://www.nobledesktop.com/learn/html-email/bulletproof-buttons-in-outlook
  Used for: Desktop Outlook drops rounded corners because Word's engine renders the email; VML restores the corners and a full-area click target. Cited in: email note.
- **NSW Government (email toolkit)**: Font stack. https://email.digital.nsw.gov.au/styles/typography/font-stack
  Used for: Repeat the stack inline on content cells in case a client strips head styles; an Outlook-only block sets Arial, Helvetica, "Segoe UI", sans-serif so Windows Outlook does not land on Times New Roman; many clients ignore web fonts. Cited in: email note.
- **NSW Government (email toolkit)**: Line height. https://email.digital.nsw.gov.au/styles/typography/line-height
  Used for: Recommended ranges 1.45-1.6 for body and 1.25-1.35 for headings (24 px at 32 px, 20 px at 28 px); Outlook-only mso-line-height-rule: exactly; check 12-14 px text for clipping in Outlook. Cited in: email note.
- **Nylas**: Send OTP emails (cookbook). https://developer.nylas.com/docs/cookbook/email/send-otp-emails/
  Used for: Uses a 600-second code lifetime; recommends a minimal subject with the code in the body, yet its own CLI example puts the code in the subject. Cited in: email note.
- **Office Watch**: Classic Outlook: no forced switch in 2027? 2026. https://office-watch.com/2026/classic-outlook-no-forced-switch-2027/
  Used for: Reports conflict on whether enterprise E3/E5 users will be switched automatically in March 2027 (the other report is GoSkills). Cited in: email note.
- **Oracle (Marketing Cloud blog)**: AI summaries for email: design impacts on marketers. https://blogs.oracle.com/marketingcloud/post/ai-summaries-for-email-design-impacts-on-marketers
  Used for: Oracle's tests suggest Apple Mail sometimes rewrites preheader copy, so the first sentence of the body should work as the preview. Cited in: email note.
- **Postmark (ActiveCampaign)**: postmark-templates repository. https://github.com/ActiveCampaign/postmark-templates
  Used for: Open-source templates (MIT) in "Basic", "Basic full" and "Plain" layouts (the repo page does not explain how they differ). Lists the test clients: Apple Mail 9-11, Outlook 2007-2016, Windows 10 Mail, the Gmail app and web, iPhone and iPad, AOL, Outlook.com and Yahoo. Cited in: email note.
- **Resend (React Email demo recreation of Dropbox)**: Dropbox reset-password email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/reset-password/dropbox-reset-password.tsx
  Used for: White container with a 1 px #f0f0f0 border and 45 px padding on a #f6f9fc page; body 16 px on 26 px, light weight, #404040; a 210 px button with 14 px vertical padding, #007ee6, white 15 px text, labelled "Reset password" with no code fallback; 40x33 px logo; "ignore and delete it, and do not forward it". Cited in: email note.
- **Resend (React Email demo recreation of Notion)**: Notion magic-link email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/magic-links/notion-magic-link.tsx
  Used for: Plain white page, no card; body 14 px, heading 24 px, footer 12 px; a four-word "temporary login code" in a #f4f4f4 box (1 px #eee border, 6 px radius) in the body font, offered as an alternative to the magic link; "ignore it if you didn't try to log in"; 32 px logo near the bottom. Cited in: email note.
- **Resend (React Email demo recreation of Slack)**: Slack confirm-email recreation. https://raw.githubusercontent.com/resend/react-email/canary/apps/demo/emails/Community/magic-links/slack-confirm.tsx
  Used for: No card; logo 120x36 px top left and repeated in the footer; the code centred in a full-width #f5f4f5 box at the Tailwind text-3xl size (30 px) with a letters-and-hyphen sample ("DJZ-TLX") and no expiry stated; 30 px margins around the heading and code box; footer with links, legal entity and postal address. Cited in: email note.
- **Salesforce**: Mobile-friendly email (blog; title taken from the address). https://www.salesforce.com/ca/blog/mobile-friendly-email/
  Used for: Suggests a 600-650 px maximum email width (Mailchimp's reference allows 600-800 px). Cited in: email note.
- **TeamPassword**: How does one-time password hijacking work? https://teampassword.com/ko/blog/how-does-one-time-password-hijacking-work
  Used for: Warns that someone nearby can read one-time codes shown on a locked phone's notifications, a reason not to put the code in the subject. Cited in: email note.
- **UC Merced**: Email accessibility guidance. https://accessibility.ucmerced.edu/node/311
  Used for: The lang value lets screen readers choose pronunciation rules; role="none" is allowed as well as role="presentation" on layout tables. Cited in: email note.
- **University of Arizona**: Accessible newsletters checklist. https://accessibility.arizona.edu/documents-media/newsletters
  Used for: Meaningful images need alt text that says what they show and why; decorative images get alt="". Its checklist also lists a plain-text version. Cited in: email note.
- **ZeptoMail (Zoho)**: Email template size. https://www.zoho.com/zeptomail/articles/email-template-size.html
  Used for: A transactional sending service that recommends 600-640 px. Cited in: email note.
- **ZURB**: Clambake (Foundation for Emails playground). https://www.zurb.com/playground/clambake
  Used for: Outlook ignores max-width and min-width, so images need explicit width and height attributes. Cited in: email note.

### G. Automated UI quality tools (Playwright, axe-core, visual regression, linting and so on)

74 sources, 28 starred.

- ★ **adequatica**: Operating system independent screenshot testing with Playwright and Docker. 10 Apr 2025. https://adequatica.github.io/2025/04/10/operating-system-independent-screenshot-testing-with-playwright-and-docker.html
  Used for: Run the suite in Microsoft's Playwright Docker image pinned to the npm version (example: Playwright 1.51.1, Chromium 134, Ubuntu 24.04); capture small elements, set maxDiffPixels, refresh baselines after browser updates. Cited in: synthesis report; UI-tools note.
- ★ **AndyOGo (GitHub)**: stylelint-declaration-strict-value. Page shows no version or date. https://github.com/AndyOGo/stylelint-declaration-strict-value
  Used for: Makes listed properties use variables or functions instead of raw values (rule scale-unlimited/declaration-strict-value); understands SCSS, Less, CSS custom properties; properties by name or regex such as /color$/; options include ignoreValues, expandShorthand and autoFixFunc. Cited in: synthesis report; UI-tools note.
- ★ **Applitools**: Platform pricing. https://applitools.com/platform-pricing/
  Used for: Starter $667 a month billed yearly for 100,000 component checkpoints or 1,000 page checkpoints; Professional (from 150 active pages) and Enterprise (from 350) need sales; free trial but no free tier. Cited in: synthesis report; UI-tools note.
- ★ **Argos**: Pricing. https://argos-ci.com/pricing
  Used for: Hobby free at 5,000 screenshots a month (one user); Pro $100 a month for 35,000, overage $0.004 each; GitHub SSO $50 a month extra. Basis for the 5,000-capture free-tier maths (30 pages x 3 widths x 2 themes = 180 captures, about 27 runs a month). Cited in: synthesis report; UI-tools note.
- ★ **Argos (vendor blog)**: Fixing flaky visual tests. 4 Aug 2026, updated 1 Dec 2026. https://argos-ci.com/blog/fix-flaky-visual-tests
  Used for: Causes and fixes: wait for document.fonts.ready; stop animations; seed or mock data; freeze time with page.clock.setFixedTime; one reference environment for baselines. Accepts that some diff tolerance always remains. Cited in: synthesis report; UI-tools note.
- ★ **Atlassian Design System**: ESLint rule ensure-design-token-usage. https://atlassian.design/components/eslint-plugin-design-system/ensure-design-token-usage
  Used for: Enforces tokens over hard-coded values in CSS-in-JS (example css({ padding: token('space.100') })); recommended, fixable, tied to Atlassian's token package. Page content did not load, so this is from search snippets; closest mature example for an MUI token rule. Cited in: synthesis report; UI-tools note.
- ★ **Ben Nadel**: Detecting rendered line breaks in a text node in JavaScript. https://www.bennadel.com/blog/4310-detecting-rendered-line-breaks-in-a-text-node-in-javascript.htm
  Used for: A Range over a text node returns one rectangle per rendered line, which can count lines and find which line a character is on. Cited in: synthesis report; UI-tools note.
- ★ **Chromatic**: Pricing. As fetched in Dec 2026. https://www.chromatic.com/pricing
  Used for: Free $0 for 5,000 snapshots (Chrome only); Starter $179 a month for 35,000 (overage $0.008 each); Pro $399 for 85,000; with TurboSnap one billed snapshot equals five TurboSnaps; users and projects unlimited. Cited in: synthesis report; UI-tools note.
- ★ **Deque (vendor blog)**: Automated testing study identifies 57% of digital accessibility issues. 10 Mar 2021. https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues
  Used for: More than 2,000 first-time audits, more than 13,000 pages and nearly 300,000 issues, all tested with axe; the 57% is counted by issue volume, not by share of WCAG criteria, and challenges the older belief that automation covers only 20-30%. Cited in: synthesis report; UI-tools note.
- ★ **Deque University**: axe 4.11 rule: color-contrast. https://dequeuniversity.com/rules/axe/4.11/color-contrast
  Used for: WCAG 1.4.3 AA: 4.5:1 normal text, 3:1 large (18pt = 24 CSS px, or 14pt bold, about 19 px). axe skips or marks "incomplete" text on background images, gradients, pseudo-elements, overlaps and hidden text, so those need a human look. Cited in: synthesis report; UI-tools note.
- ★ **destefanis (GitHub)**: Figma Design Lint. MIT. https://github.com/destefanis/design-lint
  Used for: Flags layers missing text, fill, stroke or effect styles; checks border radius against an allowed list, [0, 2, 4, 8, 16, 24, 32] by default and configurable; custom rules go in lintingFunctions.ts. Shows what to count: distinct colours, sizes, families, radii and shadows against the token set. Cited in: synthesis report; UI-tools note.
- ★ **Galen Framework**: Galen spec language guide. Site lists v2.4; news URL dated 2018-11-03. https://galenframework.com/docs/reference-galen-spec-language-guide/
  Used for: Layout specs check position (near, above, inside), size, and alignment on an edge or centre within an explicit px error; colour-scheme and image checks with a default tolerance of 30; counts and tags such as @on mobile. Cited in: synthesis report; UI-tools note.
- ★ **garris (GitHub)**: BackstopJS. https://github.com/garris/BackstopJS
  Used for: MIT command-line tool and Node library; Puppeteer by default, Playwright optional; config includes viewports, hideSelectors, misMatchThreshold (default 0.1%) and requireSameDimensions (default true); --docker renders in a container; browser report with approvals. The README says it needs a new maintainer; 519 open issues and 60 open pull requests when fetched. Cited in: synthesis report; UI-tools note.
- ★ **Google Chrome Labs (GitHub)**: VisBug. Archived 15 Sep 2026. https://github.com/GoogleChromeLabs/ProjectVisBug
  Used for: Hover inspection of styles, accessibility and alignment; the closest interactive inspector, but it never documented a headless or automation API. Cited in: synthesis report; UI-tools note.
- ★ **GoogleChrome (GitHub)**: Lighthouse CI configuration docs. https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md
  Used for: Assertion presets lighthouse:all, lighthouse:recommended (non-performance audits must be perfect; metric scores below 90 warn) and lighthouse:no-pwa; minScore and aggregation options; category assertions such as categories:accessibility minScore 1; assertMatrix for per-URL rules; numberOfRuns defaults to 3, which suits a slower nightly gate. Cited in: synthesis report; UI-tools note.
- ★ **GOV.UK (GDS)**: Accessibility tool audit. 2017 test; page updated 13 Apr 2018. https://alphagov.github.io/accessibility-tool-audit/
  Used for: 142 barriers planted on one page and 13 tools run: clear detections ranged from 13% to 40% (best SortSite), and up to 50% (FAE) counting items flagged for review. Tools cannot judge context such as alt-text accuracy. Cited in: synthesis report; UI-tools note.
- ★ **Lost Pixel (GitHub)**: Lost Pixel repository. Archived 22 Apr 2026. https://github.com/lost-pixel/lost-pixel
  Used for: Read-only; the announcement says the product is being sunset as the team moves to Figma; MIT. Before archiving it supported Storybook, Ladle, Histoire, page screenshots and custom Playwright shots, in an OSS mode and a hosted mode. Cited in: synthesis report; UI-tools note.
- ★ **MDN Web Docs**: Element.scrollWidth. https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollWidth
  Used for: An element overflows when scrollWidth > clientWidth; integer rounding can hide clipping under 1 px (112.83 px of content in a 112.66 px box both read as 113), so compare getBoundingClientRect with a Range-based content width. Cited in: synthesis report; UI-tools note.
- ★ **Microsoft (GitHub)**: Playwright MCP README. https://github.com/microsoft/playwright-mcp
  Used for: Returns accessibility-tree snapshots with element refs by default (browser_snapshot is rated above screenshots); about 72 tools, including browser_navigate, browser_resize, browser_emulate_media, browser_evaluate, browser_take_screenshot and browser_wait_for. Coding agents may do better with the Playwright CLI plus skills; MCP is not a security boundary, and browser_run_code_unsafe is equivalent to remote code execution. Cited in: synthesis report; UI-tools note.
- ★ **Microsoft (GitHub)**: Playwright releases. 10 Dec (2026 inferred). https://github.com/microsoft/playwright/releases
  Used for: v1.66.0 bundles Chromium 160.0.8195.19, Firefox 162.0 and WebKit 27.2; earlier 1.65.2 (1 Dec) and 1.65.1 (13 Nov). Emulates viewport, device pixel ratio, colour scheme, reduced motion, forced colours and increased contrast per test or per page. Cited in: synthesis report; UI-tools note.
- ★ **Pa11y (GitHub)**: Pa11y README. https://github.com/pa11y/pa11y
  Used for: Pa11y 10 is current (Node.js 22.13+, Puppeteer ^25); runners htmlcs (default) and axe, which can run together; standards WCAG2A, WCAG2AA (default) and WCAG2AAA; default viewport 1280x1024; fails on level error with a threshold of 0 issues; LGPL-3.0; v9 support ended 2026-02-27. Cited in: synthesis report; UI-tools note.
- ★ **Playwright docs**: Accessibility testing. https://playwright.dev/docs/accessibility-testing
  Used for: @axe-core/playwright (AxeBuilder) is the documented route; limit runs with withTags to WCAG A/AA; fingerprint known issues (rule id plus selectors) instead of snapshotting everything; attach the full JSON result; many problems still need manual testing. Cited in: synthesis report; UI-tools note.
- ★ **Playwright docs**: ARIA snapshots. https://playwright.dev/docs/aria-snapshots
  Used for: toMatchAriaSnapshot compares the accessibility tree (roles, names, states, text) with a YAML template, inline or in .aria.yml files, updated with -u; checks structure and text, not visual styling. Cited in: synthesis report; UI-tools note.
- ★ **Playwright docs**: Emulation. https://playwright.dev/docs/emulation
  Used for: Viewport, deviceScaleFactor, isMobile, colorScheme (light, dark, no-preference), reducedMotion, forcedColors and contrast, set globally, per file with test.use or per page with emulateMedia. Put viewport and isMobile after a device spread. Cited in: synthesis report; UI-tools note.
- ★ **Playwright docs**: PageAssertions API (toHaveScreenshot). Since v1.23. https://playwright.dev/docs/api/class-pageassertions
  Used for: Animations disabled and caret hidden by default; mask locators, stylePath, clip, fullPage; threshold is a per-pixel YIQ tolerance with default 0.2; maxDiffPixels and maxDiffPixelRatio; the assertion waits for two identical screenshots in a row before comparing. Cited in: synthesis report; UI-tools note.
- ★ **Playwright docs**: Visual comparisons. https://playwright.dev/docs/test-snapshots
  Used for: pixelmatch does the diff; the first run writes the baseline and fails; file names include browser and platform; --update-snapshots refreshes; results vary with OS, browser settings and hardware, so run where baselines were made (the pinned Docker image, fonts loaded, clock frozen, data seeded). Cited in: synthesis report; UI-tools note.
- ★ **Project Wallace (GitHub)**: @projectwallace/css-analyzer. https://github.com/projectwallace/css-analyzer
  Used for: Computes more than 200 metrics (colours, font sizes and families, line heights, border radii, box shadows, z-index and more); each reports total, total_unique and a unique map with locations, and summarize() adds a uniqueness_ratio. Takes a CSS string in Node or the browser; the page does not mention CSS-in-JS. Cited in: synthesis report; UI-tools note.
- ★ **ReDeCheck (GitHub)**: ReDeCheck repository (Walsh, Kapfhammer and McMinn, ISSTA 2017). https://github.com/redecheck/redecheck
  Used for: Finds element collision, protrusion, viewport protrusion, unwanted wrapping and media-query gaps by comparing a page with itself across many widths, so it needs no hand-written expected result; failures on 16 of 26 real pages (33 distinct). Needs Firefox 46 and JDK 7/8. Cited in: synthesis report; UI-tools note.
- **Apache Superset**: eslint-plugin-theme-colors rule source (no-literal-colors). https://apache.googlesource.com/superset/+/HEAD/superset-frontend/eslint-rules/eslint-plugin-theme-colors/index.js
  Used for: In-house precedent for an ESLint rule that bans literal colours. Cited in: UI-tools note.
- **Applitools**: Match levels (Eyes docs). https://applitools.com/docs/eyes/concepts/best-practices/match-levels
  Used for: Strict, Layout, Ignore colors, Dynamic and Exact levels; Layout and Dynamic cut noise. This page calls Dynamic the default for web tests on supported SDKs. Cited in: UI-tools note.
- **Applitools**: Playwright core concepts (Eyes docs), seen via search only. https://applitools.com/docs/eyes/playwright/core-concepts
  Used for: Other Applitools guides call Strict the default, which conflicts with the match-levels page. Cited in: UI-tools note.
- **Argos (GitHub)**: argos-ci/argos repository. https://github.com/argos-ci/argos
  Used for: MIT-licensed; calls itself an open-source visual testing platform for teams and AI agents; topics include Playwright, Cypress, Storybook, Puppeteer, Vitest and WebdriverIO; ships a Dockerfile and docker-compose, though self-hosting is not documented on the page. Cited in: UI-tools note.
- **Argos (vendor competitor of Percy)**: Visual testing pricing comparison, seen via search only. https://argos-ci.com/blog/visual-testing-pricing
  Used for: Secondary source (with Toolradar) for Percy's paid prices: about $199 a month (annual) for 10,000 desktop screenshots, about $599 for 25,000 (conflicts with a $399 figure elsewhere), overage about $0.036-$0.048 a screenshot. Cited in: UI-tools note.
- **arXiv**: GVT: GUI design-violation detection against mock-ups (ICSE 2018). https://arxiv.org/abs/1802.04732v2
  Used for: Uses app metadata plus computer vision to report where an implemented screen differs from its mock-up (search excerpt only). Cited in: LLM-critique note.
- **arXiv (ar5iv)**: GVT: finds where a GUI differs from its design mock-up (ICSE 2018), seen via search only. https://ar5iv.labs.arxiv.org/html/1802.04732
  Used for: Prior work on detecting design violations by comparing an implementation with its mock-up. Cited in: UI-tools note.
- **Atlassian (README on unpkg)**: @atlaskit/eslint-plugin-design-system README (v16.13.6). https://unpkg.com/@atlaskit/eslint-plugin-design-system@16.13.6/README.md
  Used for: Related rules cover unsafe token usage, spacing (use-tokens-space) and typography (use-tokens-typography); the version number differs from npm's 10.23.2. Cited in: UI-tools note.
- **Biome docs**: noReactNativeLiteralColors rule. https://www.biomejs.dev/linter/rules/no-react-native-literal-colors
  Used for: An in-house precedent for a literal-colour rule, for React Native only. Cited in: UI-tools note.
- **BrowserStack (Percy docs)**: Percy plans and billing. https://www.browserstack.com/docs/percy/overview/plans-and-billing
  Used for: Free plan of 5,000 screenshots a month with no limit on users or projects; every browser x width combination counts as one screenshot (2 pages x 2 browsers x 3 widths = 12); the page shows no paid prices. Cited in: UI-tools note.
- **Chromatic**: Accessibility tests docs. https://www.chromatic.com/docs/accessibility
  Used for: Violations are recorded per story as a baseline, so new regressions are separated from existing debt; Storybook only (not the Playwright or Cypress integrations); billed like visual snapshots, and TurboSnap reduces the count. Cited in: UI-tools note.
- **Chromatic**: Playwright integration docs. https://www.chromatic.com/docs/playwright/
  Used for: Import test and expect from @chromatic-com/playwright; each page's DOM, styles and assets are archived and re-rendered in Chromatic's cloud, then pixel-diffed; archives are captured only in a Chromium project; viewports, forced colours and reduced motion can be tested. Cited in: UI-tools note.
- **Chrome for Developers**: Lighthouse accessibility scoring. https://developer.chrome.com/docs/lighthouse/accessibility/scoring
  Used for: The score is a weighted average of accessibility audits (weights 10, 7 or 3, taken from axe's user-impact ratings; colour contrast is 7). Each audit is pass or fail with no partial credit, so one unnamed button fails the whole audit; manual audits do not count. Cited in: UI-tools note.
- **Chrome for Developers**: Lighthouse tap-targets audit (old). https://developer.chrome.com/docs/lighthouse/seo/tap-targets
  Used for: The old rule flagged a target under 48x48 px when at least 25% of the area within 48 px of its centre overlapped another target, and suggested 8 px spacing; Lighthouse 12 replaced it with an accessibility target-size audit. Cited in: UI-tools note.
- **Chrome for Developers**: Single-line overflow guide. https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/single-line-overflow.md.txt
  Used for: Measures hidden width as scrollWidth - clientWidth and re-checks with a ResizeObserver. Cited in: UI-tools note.
- **CSS Stats (GitHub)**: cssstats/cssstats repository (hosted tool: cssstats.com). https://github.com/cssstats/cssstats
  Used for: MIT-licensed with 2.8k stars and no listed releases; the README only says it visualises stylesheet statistics. A token-count precedent, not a design-token linter. Cited in: UI-tools note.
- **Deque**: Automated accessibility testing coverage (seen via search). March 2022 report. https://www.deque.com/automated-accessibility-testing-coverage/
  Used for: Reportedly puts automated testing at 57.38%, and 80.39% with semi-automated guided testing; from search summaries only, the PDF was not opened. Cited in: UI-tools note.
- **dequelabs (GitHub)**: axe-core README. https://github.com/dequelabs/axe-core
  Used for: Claims to find 57% of WCAG issues automatically on average; rules cover WCAG 2.0, 2.1 and 2.2 at A, AA and AAA plus best practices; aims for zero false positives and returns "incomplete" when unsure; a new minor version every 3 to 5 months; only Chrome and Firefox are tested on every pull request. Cited in: UI-tools note.
- **dequelabs (GitHub)**: axe-core releases. Day and month only (2026 inferred). https://github.com/dequelabs/axe-core/releases
  Used for: 4.14.1 (16 Nov) removes false positives and skips a target-size check on a widget that is the only child of a parent widget; 4.14.0 (5 Oct) turns label-content-name-mismatch on and runs 20-40% faster; 4.13.0 (5 Aug) contrast fixes; 4.12.0 (1 Jun) aria-tab-name rule. Cited in: UI-tools note.
- **dev.to (Playwright org post, seen as a search result)**: Playwright Agents: Planner, Generator and Healer in action. Oct 2025 (per third-party write-ups). https://dev.to/playwright/playwright-agents-planner-generator-and-healer-in-action-5ajh
  Used for: Dates the Planner, Generator and Healer test agents (Playwright 1.56) to October 2025. Cited in: UI-tools note.
- **GoogleChrome (GitHub)**: Lighthouse releases. https://github.com/GoogleChrome/lighthouse/releases
  Used for: Latest is 13.8.0 (9 Dec 2026): adds a frame-title-unique audit and runs only the axe rules that enabled audits need; 13.2.0 added axe-based checks to an "agentic browsing" category. Cited in: UI-tools note.
- **GoogleChrome (GitHub)**: Lighthouse v12.0.0 release. 22 Apr (no year on the page; inferred). https://github.com/GoogleChrome/lighthouse/releases/tag/v12.0.0
  Used for: Removed the SEO tap-targets audit and replaced it with a target-size audit in the accessibility category; moved font-size to Best Practices; removed the PWA category; added three axe-based aria audits. Cited in: UI-tools note.
- **ICSE 2021**: UIS-Hunter paper page: "Don't Do That! Hunting Down Visual Design Smells in Complex UIs against Design Guidelines". ICSE 2021. https://2021.icse-conferences.org/details/icse-2021-papers/87/Don-t-Do-That-Hunting-Down-Visual-Design-Smells-in-Complex-UIs-against-Design-Guidel
  Used for: Rule-based detector that checks screens against 71 Material Design "don't" guidelines (11 component types); reported precision 0.81 and recall 0.90, and on 60,756 screens from 9,286 Android apps it flagged 2,587 apps (excerpt only). Prior art showing rule-based guideline checks can be precise; it was built for Android and Material, so carry-over to web apps is untested. Cited in: UI-tools note.
- **ICSE 2021 (author page PDF)**: UIS-Hunter tool paper. ICSE 2021. https://xin-xia.github.io/publication/icse217.pdf
  Used for: The companion tool paper for UIS-Hunter, linked beside the main PDF. Cited in: LLM-critique note.
- **ICSE 2021 (author page PDF, seen via search)**: UIS-Hunter paper PDF. ICSE 2021. https://xin-xia.github.io/publication/icse213.pdf
  Used for: Rule-based detector working on GUI metadata; checks 71 Material Design guidelines across 11 component types; on 60,756 screens from 9,286 Android apps it flagged 2,587 apps and beat manual detection in a user study (excerpt only). Cited in: UI-tools note; LLM-critique note.
- **ISSTA 2017**: ReDeCheck paper page: Automated Layout Failure Detection for Responsive Web Pages without an Explicit Oracle. ISSTA 2017. https://conf.researchr.org/details/issta-2017/issta-2017-research/6/Automated-Layout-Failure-Detection-for-Responsive-Web-Pages-without-an-Explicit-Oracl
  Used for: Conference record for ReDeCheck (Walsh, Kapfhammer and McMinn). Cited in: UI-tools note.
- **jamespegg (GitHub)**: Widow Tamer. https://github.com/jamespegg/widowtamer
  Used for: Widow heuristic: a last line under N characters (14 in one example) is a widow; another source uses a last line under 10% of the container width. Cited in: UI-tools note.
- **Juejin (article, Chinese)**: Article on integer rounding in element sizes. https://juejin.cn/post/7216536439978541115
  Used for: With a W3C CSS list post from 2019: rounding can hide clipping under 1 px (112.83 px of content in a 112.66 px box both read as 113). Cited in: UI-tools note.
- **MDN Web Docs**: Element.getClientRects(). https://developer.mozilla.org/en-US/docs/DOM/element.getClientRects
  Used for: Wrapped inline elements return one rectangle per line, which a widow check can count. Cited in: UI-tools note.
- **Mozilla (Firefox source docs)**: stylelint-plugin-mozilla rule use-design-tokens. https://firefox-source-docs.mozilla.org/code-quality/lint/linters/stylelint-plugin-mozilla/rules/use-design-tokens.html
  Used for: One of the token-aware stylelint plugins found through search snippets, so maturity varies. Cited in: UI-tools note.
- **npm**: stylelint-design-tokens-plugin v0.0.14. https://www.npmjs.com/package/stylelint-design-tokens-plugin
  Used for: A designtokens/check rule that reads a token JSON file (search snippet). Cited in: UI-tools note.
- **npm (Washington Post WPDS)**: @washingtonpost/eslint-plugin-wpds. https://www.npmjs.com/package/@washingtonpost/eslint-plugin-wpds
  Used for: Its theme-colors rule flags hex values in style objects (an in-house precedent for a literal-colour rule). Cited in: UI-tools note.
- **PeerJ Computer Science**: Mobile-UI-Repair (seen via search). https://peerj.com/articles/cs-2028
  Used for: Detects display issues such as text overlap, component occlusion, missing images and null values; the deep-learning detector reports about 87.7% precision (excerpt only). Cited in: UI-tools note; LLM-critique note.
- **pkgstats**: @webpros/eslint-plugin-mui-theme v0.2.0 (search snippet). https://www.pkgstats.com/pkg:@webpros/eslint-plugin-mui-theme
  Used for: Built for one project's Material 3 tokens; MUI-specific plugins found are early or tied to one project. Cited in: UI-tools note.
- **pkgstats**: eslint-plugin-theme-guardrails v0.1.0 (search snippet). https://www.pkgstats.com/pkg:eslint-plugin-theme-guardrails
  Used for: Says it blocks literal colours and hard-coded font weights and families in favour of theme.palette; whether it checks sx objects is not confirmed. Cited in: UI-tools note.
- **pkgstats**: stylelint-design-token-guard (search snippet). https://www.pkgstats.com/pkg:stylelint-design-token-guard
  Used for: Compares literals against a JSON token file, grades how close a match is and autofixes exact matches. Cited in: UI-tools note.
- **Playwright docs**: Release notes. Dec 2026 (v1.66.0, 10 Dec). https://playwright.dev/docs/release-notes
  Used for: Newest v1.66.0; the Planner, Generator and Healer test agents arrived in 1.56; 1.62 added a signal option and WebP screenshots; 1.63 added reducedMotion, forcedColors and contrast test options. Cited in: UI-tools note.
- **Playwright docs**: Screenshots. https://playwright.dev/docs/screenshots
  Used for: page.screenshot with path or buffer, fullPage: true for everything past the viewport, locator.screenshot for one element. Cited in: UI-tools note.
- **Playwright docs**: Test agents (Planner, Generator, Healer). https://playwright.dev/docs/test-agents
  Used for: Installed with npx playwright init-agents; they write Markdown plans to specs/ and tests to tests/; example assertions check element state, and the docs describe no visual checks. Cited in: UI-tools note.
- **Socket (npm package page)**: stylelint-plugin-rhythmguard v2.0.1. https://socket.dev/npm/package/stylelint-plugin-rhythmguard
  Used for: Spacing-scale and token rules for CSS and Tailwind (from a search snippet). Cited in: UI-tools note.
- **Storybook docs**: Accessibility testing (docs show Version 11). https://storybook.js.org/docs/writing-tests/accessibility-testing
  Used for: The a11y addon runs axe-core on each story (WCAG 2.0/2.1 A/AA plus best practices); parameters.a11y.test takes off, todo (warn only) or error; it runs through the Vitest addon, which needs Vite; the docs cite Deque's up to 57% and treat automated checks as a first line of QA. Cited in: UI-tools note.
- **Toolradar**: Percy listing (seen via search). https://toolradar.com/tools/percy
  Used for: Secondary source (with the Argos comparison) for Percy's paid prices: about $199 a month (annual) for 10,000 desktop screenshots, about $599 for 25,000 (conflicts with a $399 figure elsewhere), overage about $0.036-$0.048 a screenshot; not confirmed on a primary page. Cited in: UI-tools note.
- **W3C CSS list archive**: Post on integer rounding of element sizes. Jul 2019. https://lists.w3.org/Archives/Public/public-css-archive/2019Jul/0300.html
  Used for: Integer rounding can hide clipping under 1 px (112.83 px of content in a 112.66 px box both read as 113); compare getBoundingClientRect with a Range-based content width. Cited in: UI-tools note.
- **website-iota-navy.vercel.app (blog)**: Detecting widows in React. https://website-iota-navy.vercel.app/posts/Detecting-Widows-In-React
  Used for: Widow heuristic: a last line under 10% of the container width. Cited in: UI-tools note.
- **White Rose Research Online**: ReDeCheck eprint (Walsh, Kapfhammer and McMinn, ISSTA 2017). https://eprints.whiterose.ac.uk/116989/
  Used for: Finds collisions, protrusions, wrapping and media-query gaps by comparing a page with itself across many widths; on 26 real pages it found failures in 16 (33 distinct failures). Needs Firefox 46 and JDK 7/8, so the tooling is dated. Cited in: UI-tools note.
- **WordPress developer docs**: @wordpress/theme-build-tools. https://developer.wordpress.org/block-editor/reference-guides/packages/packages-theme-build-tools/
  Used for: Lint rules against unknown token references, overriding the token namespace and hand-written fallbacks (a token-aware stylelint example from search snippets). Cited in: UI-tools note.
