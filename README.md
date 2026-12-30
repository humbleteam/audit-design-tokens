<div align="center">

<h1>Audit design tokens</h1>

**A Claude Code skill that scans a codebase for design token drift - raw hex colors, off-scale spacing, and near-duplicate values a team stopped routing through its own design system.**

[![CI](https://img.shields.io/github/actions/workflow/status/humbleteam/audit-design-tokens/validate.yml?branch=main&style=for-the-badge&logo=github&label=CI)](https://github.com/humbleteam/audit-design-tokens/actions/workflows/validate.yml)
[![GitHub stars](https://img.shields.io/github/stars/humbleteam/audit-design-tokens?style=for-the-badge&logo=github&color=181717)](https://github.com/humbleteam/audit-design-tokens/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/humbleteam/audit-design-tokens?style=for-the-badge&color=339933)](https://github.com/humbleteam/audit-design-tokens/commits/main)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/humbleteam/audit-design-tokens/blob/main/SKILL.md)

</div>

Every design system starts clean and drifts. Someone ships a one-off `#2563EB` instead of
`var(--color-primary)`, a `padding: 13px` sneaks past the 4px scale, and nobody can say with
confidence which colors are actually tokens anymore. This skill scans a codebase, finds
every raw value that should have been a token, and returns a severity-ranked report with a
file:line for each finding and a smallest-diff-first plan to fix it.

## Table of contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Example output](#example-output)
- [How it works](#how-it-works)
- [How is this different from just asking the model?](#how-is-this-different-from-just-asking-the-model)
- [FAQ](#faq)
- [Related skills](#related-skills)
- [Who maintains this](#who-maintains-this)

## What it does

- Finds token definitions in CSS custom properties, `tailwind.config.js`, a dedicated
  `tokens.json` / `theme.ts` file, or a styled-components theme object - whichever the
  codebase actually uses.
- Flags raw color literals (`#hex`, `rgb()`, `hsl()`) outside those definitions, with the
  file and line number of each one.
- Flags spacing values that fall off the codebase's own scale (a `padding: 13px` on a 4px
  grid, for example).
- Groups near-duplicate colors by hue and lightness so you can see merge candidates at a
  glance instead of hunting for them by eye.
- Counts distinct font sizes, radius values, shadow depths, and raw `z-index` numbers -
  sprawl in any of those is as real a drift signal as color. Each count prints the one
  number that opens a finding beside it - 10 font sizes, 4 radius variants, 3 shadow
  depths - so a count on the summary line reads as clean or as a finding without a second
  trip into the rules.
- Ranks every finding P0 (breaks theming), P1 (scale drift), or P2 (consolidation candidate)
  and ends with an ordered, independently shippable fix plan.

## Quick start

**Personal (all your projects):**

```bash
git clone https://github.com/humbleteam/audit-design-tokens ~/.claude/skills/audit-design-tokens
```

**Project-scoped (this repo only, shared with your team via git):**

```bash
git clone https://github.com/humbleteam/audit-design-tokens .claude/skills/audit-design-tokens
```

**Other agents (Cursor, Codex, or any LLM agent):** this skill is plain markdown following
the Agent Skills format. Paste the contents of `SKILL.md` into the agent's system prompt or
custom-instructions field.

After installing, restart Claude Code and confirm the skill loaded - it should appear when
you run `/skills` or ask about design token drift. Claude Code loads skills from
`~/.claude/skills/` (personal) and `.claude/skills/` (project).

## Usage

- "Audit our design tokens" - scans the repo (or the path you name), finds the token
  definitions, and reports every raw value that bypasses them.
- "Find hardcoded colors in src/components" - narrows the scan to one directory and returns
  file:line for every literal color found.
- "Are we actually using our Tailwind theme?" - compares every class in the codebase against
  `tailwind.config.js`, flagging arbitrary-value classes like `bg-[#2563eb]` as drift.

## Example output

The block below is an illustrative example - a sample audit of a fictional codebase, not a
real client or a real repo.

```markdown
# Design token audit - src/

## Summary
- Token sources found: CSS custom properties (22 tokens), tailwind.config.js theme (6 colors)
- Themes found: default (:root), [data-theme=dark]
- Categories with a baseline: color, spacing, radius · no baseline: shadow, z-index
- Raw colors outside tokens: 3
- Off-scale spacing values: 1
- Near-duplicate color pairs: 3 (1 token-to-token, 2 dissolved by the raw-color rows)
- Distinct font sizes in use: 8 (12, 14, 16, 18, 20, 24, 30, 36px - target: 10 or fewer)
- Radius variants: 3 (4, 8, 16px - target: 4 or fewer) · Shadow variants: 2 (0 1px 2px rgba(0,0,0,.06), 0 8px 24px rgba(0,0,0,.12) - target: 3 or fewer)
- Hardcoded z-index values: 3

## P0 - breaks theming

| File:line | Value | Nearest token | Suggested fix |
|---|---|---|---|
| src/components/Button.tsx:42 | #2563EB | --color-primary | replace with var(--color-primary) |
| src/components/Modal.tsx:88 | rgba(0,0,0,0.4) | --color-overlay | replace with var(--color-overlay) |

## P1 - scale drift

| File:line | Value | Nearest token | Suggested fix |
|---|---|---|---|
| src/components/Card.tsx:15 | padding: 13px | --space-3 (12px) | round to nearest scale step |
| src/marketing/Banner.tsx:9 | #F7F7F7 | --color-surface-muted (#F8F8F8) | near-duplicate of the token - replace with var(--color-surface-muted); no state and no theme, so it can wait for the next touch |

## P2 - consolidation candidates

| File:line | Value | Nearest token | Suggested fix |
|---|---|---|---|
| src/styles/tokens.css:11 + :12 | #F8F8F8 / #F9F9F9 | --color-surface-muted | token-to-token pair, 1 hex unit apart in the default theme - merge --color-surface-alt into --color-surface-muted, rename proposed below |
| src/components/Modal.tsx:12 | z-index: 1000 | none defined | no z-index scale exists - route this value through the one the plan defines: the bottom of its three steps |
| src/components/Dropdown.tsx:31 | z-index: 9999 | none defined | no z-index scale exists - route this value through the one the plan defines: the middle step, above the modal |
| src/components/Toast.tsx:7 | z-index: 10000 | none defined | no z-index scale exists - route this value through the one the plan defines: the top step, above the dropdown |

## Proposed renames (do not apply silently)
--color-surface-alt -> --color-surface-muted (merged into the survivor by the P2 pair above,
not a name that stopped matching its use). Call sites: src/components/Panel.tsx:18,
src/components/Sidebar.tsx:44, src/marketing/Hero.tsx:7, src/styles/cards.css:22.

## Consolidation plan
1. Replace #2563EB in Button.tsx:42 with var(--color-primary).
2. Replace the overlay rgba() literal in Modal.tsx:88 with var(--color-overlay).
3. Replace #F7F7F7 in Banner.tsx:9 with var(--color-surface-muted) - it is half of both
   dissolved pairs, so this ends them too.
4. Round padding: 13px in Card.tsx:15 to var(--space-3).
5. After the rename is approved, merge --color-surface-alt into --color-surface-muted across
   its 4 call sites.
6. Define a z-index scale and route the three literals through it.
```

The report is complete as shown, and its numbers reconcile the way the skill requires: three
raw colors and three raw-color rows, one off-scale value and one row, three z-index literals
and three rows. The pair count is the exception that is counted but not row-matched - one
token-to-token pair opens the P2 row, and the two the Banner literal is half of are fixed by
replacing it, so they are named in the split instead of billed twice. Font sizes, radius and
shadow are inventory counts: all three sit inside their thresholds, which the summary prints
beside each count, so they are listed by value and open no rows at all.

### Semantic tokens over a primitive palette

A second illustrative example, also fictional. `src/styles/tokens.css` defines four primitives
(`--blue-600: #2563EB`, `--blue-700: #1D4ED8`, `--gray-50: #F9FAFB`, `--gray-900: #111827`),
two spacing steps, and six semantic tokens that point at the primitives instead of holding a
value: `--color-text-link: var(--blue-600)`, `--color-action: var(--blue-600)`,
`--color-action-hover: var(--blue-700)`, `--color-surface: var(--gray-50)`,
`--color-text: var(--gray-900)` and `--color-accent: var(--brand-500)`. A
`[data-theme=dark]` block points `--color-surface` at `--gray-900` and `--color-text` at
`--gray-50`. `--color-action` is used as a button background, `--color-action-hover` as a
hover background, and `--color-text-link` as link text.

```markdown
# Design token audit - src/

## Summary
- Token sources found: CSS custom properties (12 tokens: 4 color primitives, 6 semantic aliases, 2 spacing)
- Themes found: default (:root), [data-theme=dark]
- Categories with a baseline: color, spacing · no baseline: radius, shadow, z-index
- Raw colors outside tokens: 3
- Off-scale spacing values: 0
- Near-duplicate color pairs: 0 (0 token-to-token, 0 dissolved by the raw-color rows)
- Distinct font sizes in use: 6 (12, 14, 16, 18, 24, 32px - target: 10 or fewer)
- Radius variants: 2 (4, 8px - target: 4 or fewer) · Shadow variants: 0 (target: 3 or fewer)
- Hardcoded z-index values: 0

## P0 - breaks theming

| File:line | Value | Nearest token | Suggested fix |
|---|---|---|---|
| src/components/Button.tsx:31 | #1D4ED8 | --color-action-hover (--blue-700, #1D4ED8) | hover background - replace with var(--color-action-hover) |

## P1 - scale drift

| File:line | Value | Nearest token | Suggested fix |
|---|---|---|---|
| src/marketing/Pricing.tsx:22 | #2563EB | --color-text-link (--blue-600, #2563EB) | text color - replace with var(--color-text-link), not var(--color-action), which is a background; no state and no theme, so it can wait for the next touch |
| src/marketing/Pricing.tsx:40 | #111827 | --gray-900 (#111827) | border color - no alias over --gray-900 carries a border role, so replace with var(--gray-900); no state and no theme, so it can wait for the next touch |

## Consolidation plan
1. Replace #1D4ED8 on the hover rule in Button.tsx:31 with var(--color-action-hover).
2. Replace #2563EB in Pricing.tsx:22 with var(--color-text-link).
3. Replace #111827 in Pricing.tsx:40 with var(--gray-900).

Gap (no row, no count): --color-accent -> --brand-500, which no token source defines. The
alias ends on no value, so it has no category. Define --brand-500, or point the alias at a
primitive that exists.
```

Each alias is recorded with the primitive and the value it ends on, per theme, so the
semantic tier is checked like any other token instead of landing in no category. The two
`#2563EB` candidates show why role decides the `Nearest token` cell: `--color-text-link` and
`--color-action` end on the same primitive, and the literal on a `color` declaration takes the
alias whose call sites are text. The `#111827` row shows the other branch: the only alias over
`--gray-900` is a text color, the literal is a border, so the cell names the primitive. The
pair count is 0 by the alias rule, not by luck: each alias equals its primitive, and
`--color-text-link` and `--color-action` share one, and none of those is a near-duplicate pair.
The broken `--color-accent` chain is a gap line rather than a row, because no code bypassed a
token. Three raw colors, three rows.

## How it works

- **Token source first.** The skill locates the codebase's actual token definitions before
  scanning anything - CSS custom properties, a Tailwind theme, a tokens file, or a
  styled-components theme object. It matches every custom-property declaration and sorts it
  by the shape of its value, so a palette named `--blue-500` and a `--space-3` land in the
  right categories instead of being missed and then counted as drift against themselves.
  Nothing counts as drift until there is a known-good value to drift from: a category with
  no tokens is reported as having no baseline, never as zero findings.
- **One name, one value per theme.** A themed codebase defines `--color-surface` twice on
  purpose - white in the base block, near-black under `[data-theme="dark"]` - so the token
  record keeps both and says which theme each belongs to. Literals are matched against the
  palette of the theme they render in, and two colors that never appear on screen together are
  never proposed as a merge.
- **File:line, not vibes.** Every finding traces to a real location the skill scanned. Nothing
  in the report is invented or estimated.
- **Category by category.** Colors, spacing, near-duplicates, font sizes, radii, shadows, and
  z-index are scanned and reported separately, since each has a different fix and owner.
- **One literal, one row.** A value can belong to two categories at once: a raw `#F7F7F7`
  sitting next to a `--color-surface-muted: #F8F8F8` is both a raw-color finding and half a
  near-duplicate pair. It still gets one row and one fix, because replacing the literal with
  the token also ends the pair. The summary says how many pairs resolve that way and how many
  are token-to-token, which is the only shape needing a merge of the token set itself.
- **Every fix cell reads alone.** The tables are sorted by severity and a reader lands on one
  row from a `File:line` match in their own diff, so no cell leans on a proposal made in a row
  above it. Where several literals close against one scale that does not exist yet, each row
  states the condition and its own step in that scale, and the consolidation plan carries the
  single move that defines the scale and routes them all.
- **Severity by damage, not by count.** A single hardcoded color on a hover state outranks
  fifty off-scale spacing values, because the color bug is user-visible today.
- **Renames are proposals, never actions.** If a token's name no longer matches how it is
  used, the skill lists the rename separately for a human to approve.
- **Smallest diff first.** The consolidation plan orders fixes so each one ships as its own
  small, reviewable change, not one giant sweep across the codebase. The one finding whose
  fix is a sweep by nature - an inventory count past its threshold, thirteen font sizes
  where the bound is 10 - is split into a step per value retired rather than exempted
  from the rule, and the steps stop once the count is back inside the bound.

## How is this different from just asking the model?

A bare "find hardcoded colors in my codebase" prompt gets a handful of examples from
whatever files the model opens first, with no severity ranking and no sense of the actual
token scale. This skill forces the token-source step before scanning, so every finding is
checked against real values instead of guessed at. It also fixes the report shape - summary
counts, three severity tiers, file:line evidence, a separate rename proposal - so the output
is consistent enough to paste straight into a ticket or a PR description.

## FAQ

**How do I find hardcoded colors in my codebase?**
Ask Claude Code to audit design tokens with this skill installed. It locates your token
definitions first, then scans CSS, SCSS, JSX/TSX, Vue, Svelte, and inline styles for any
color literal that does not match one, returning a file:line for each. That covers hex
(including 8-digit hex with alpha), `rgb()`, `hsl()` and `oklch()` values, and named colors
like `white` when they are the value of a color property. `transparent`, `currentColor` and
`inherit` are not counted, because they carry no color of their own to route through a token.

**What is design token drift?**
Drift is any value in the codebase that should route through a design token but does not -
a raw `#2563EB` instead of `var(--color-primary)`. It accumulates through one-off fixes and
copy-pasted components.

**How do I migrate to design tokens?**
Run this skill first to see the size of the problem, then work through the consolidation
plan it returns - ordered smallest-diff-first so each step is an independently shippable PR.

**Does this skill fix the code automatically?**
No, not by default. It returns a report and a proposed plan, and only edits files if you
explicitly ask it to apply a specific step after reviewing the report.

**What if my codebase has no design tokens at all?**
The skill stops and tells you rather than inventing a baseline to audit against. Use
[extract-design-tokens](https://github.com/humbleteam/extract-design-tokens) first to pull a
starting token set from a URL, screenshot, or the codebase's own most common values.

**What if we only have colors defined, and no spacing scale?**
The audit runs on what has a baseline and says so. Colors get the full treatment; spacing
comes back as `no baseline - no spacing tokens found` rather than as `0 off-scale values`,
because a zero would read as a clean spacing scale when what you have is no spacing scale.
The same rule holds per category for radius, shadows, and type. Categories that compare the
codebase against itself - font-size sprawl, radius and shadow counts, near-duplicate colors,
ungoverned z-index - run either way, since they need no token to measure against. A partial
token set is the normal starting shape, not a reason to refuse the audit.

**Why does radius get four variants and shadow only three?**
Because a pill or fully-rounded radius - `9999px`, `50%` - is a shape rather than a fourth
step on the ramp. It does not interpolate with `sm`/`md`/`lg`, and a product reaches it on
purpose, so a fourth radius value is not evidence of accretion. Shadow has no equivalent:
every `box-shadow` value is a point on one elevation ramp, so a fourth depth is already past
the 2-3 a considered scale uses. Each count prints the bound that applies to it, as one
number rather than a range - a range never says which count opens the row, and one bound
shared by two scales of different sizes leaves the fourth shadow depth above every scale the
skill names and inside the printed target.

**Does this work with dark mode, or more than one theme?**
Yes, and the theme is part of how a finding is read. Each theme's palette is recorded
separately - the base `:root` block plus every `[data-theme]` override, or the light and dark
objects in a theme file - and a raw literal is compared against the palette of the theme its
call site renders in, so a literal inside a dark block is never matched to a light token whose
value is the opposite of it. Near-duplicate pairs are found within one theme for the same
reason: two values that never render together are not a merge candidate, and the same token
name carrying a different value per theme is the token working, not drift. The summary lists
the themes found, so a report from a themed codebase says which palettes it read.

**Does this work with Tailwind?**
Yes. It compares class usage against `tailwind.config.js`'s theme and treats
arbitrary-value classes like `bg-[#2563eb]` or `p-[13px]` as the drift signal, since those
are exactly the places a value bypassed the theme.

**Does it flag a value computed from a token, like `darken(theme.primary, 0.1)`?**
No. A value computed at runtime from a token already derives from that token, so it is not
raw drift and opens no row. Only literals that reference no token at all are flagged. If the
same derived shade is computed in many places, that is a design question about adding a named
token, not a drift finding.

**Does it flag the fallback in `var(--brand, #2563eb)`?**
Not as a raw color. The literal sits beside a token reference rather than in place of one,
so the skill checks it against that token's defined value instead. If the two match, there
is no row. If they differ, the fallback opens one row at the severity a raw literal of that
category would get - for a color, P0 on an interactive state or inside a component that also
renders under another theme, P1 otherwise - because the fallback is what renders whenever
the token fails to resolve. The suggested fix is to match the fallback to the token or drop it.

**Does it handle semantic tokens over a primitive palette, like `--color-primary: var(--blue-600)`?**
Yes. A token whose value is another token is followed to the value it ends on and recorded
with both, as `--color-primary -> --blue-600 (#2563EB)`. The same goes for
`primary: colors.blue[600]` in a theme object. The chain is read per theme, since a dark block
may point the same name at a different primitive. An alias and its primitive are never
reported as a near-duplicate pair, and neither are two aliases that share one primitive: they
name two roles with one value. When a raw literal matches an aliased primitive, the
`Nearest token` cell names the alias whose role fits where the literal is used, with the
primitive in brackets: `--color-text-link (--blue-600, #2563EB)`. A chain that never ends on
a value, because it points at a name that does not exist or loops back on itself, is one gap
line in the report. It opens no row and enters no count, because nothing in the code bypassed
a token.

## Related skills

Part of a 10-skill open-source kit for design teams by Humbleteam.

- [design-review](https://github.com/humbleteam/design-review) - structured UX critique with a 0-4 score, Before/After/Why fixes, and a citation for every claim.
- [ascii-wireframes](https://github.com/humbleteam/ascii-wireframes) - three distinct layout hypotheses as ASCII wireframes before any hi-fi work.
- [html-mockup](https://github.com/humbleteam/html-mockup) - census-first HTML mockups that match a reference screenshot: exact palette, item counts, component states.
- [extract-design-tokens](https://github.com/humbleteam/extract-design-tokens) - pull palette, type, spacing, radii, and shadows from a URL or screenshot into CSS variables and JSON.
- [design-qa](https://github.com/humbleteam/design-qa) - a pre-ship design QA gate: states, contrast, touch targets, breakpoints, keyboard paths.
- [design-handoff](https://github.com/humbleteam/design-handoff) - turn a finished mockup into a dev-ready spec: tokens, states, accessibility annotations, open questions.
- [accessibility-audit](https://github.com/humbleteam/accessibility-audit) - WCAG 2.2-grounded accessibility review with success-criterion citations and severity levels.
- [ux-writing](https://github.com/humbleteam/ux-writing) - interface copy that reads human: plain-verb microcopy rules and an AI-tell strip pass.
- [design-brief](https://github.com/humbleteam/design-brief) - extract a 5-bullet design brief from messy project inputs, with a gap report for what is missing.

## Who maintains this

[Humbleteam](https://humbleteam.com/) is a digital product design and AI-engineering studio: founded in 2017, working from Prague and Dubai, with 80+ digital awards to the name, including 14 Awwwards wins, a Webby, and a Red Dot. We design digital products for startups and enterprises in fintech, healthtech, sports, and AI, and we build AI infrastructure for design teams - agents, workflows, and skills like this one.

This skill is distilled from the internal playbooks we run on client work: the same checklists behind the case studies at [humbleteam.com/work](https://humbleteam.com/work), for clients like Tinder and Acronis.

- The full 10-skill kit: [Related skills](#related-skills) above, or all repos at [github.com/humbleteam](https://github.com/humbleteam)
- What we do with AI for design teams: [humbleteam.com/ai](https://humbleteam.com/ai)
- Design and AI writing: [humbleteam.com/blog](https://humbleteam.com/blog)
- LinkedIn: [linkedin.com/company/humbleteam](https://www.linkedin.com/company/humbleteam/)
- Talk to us: [hi@humbleteam.com](mailto:hi@humbleteam.com)

Issues and PRs welcome.

MIT - see [LICENSE](LICENSE).
