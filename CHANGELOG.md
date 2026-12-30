# Changelog

## [1.22.0] - 2026-12-30

- `README.md` Example output: second worked example, for semantic tokens over a primitive palette. Six aliases over four primitives and a dark override; a hover literal matched to `--color-action-hover (--blue-700, #1D4ED8)` at P0; a text literal on `#2563EB` matched to `--color-text-link` rather than `--color-action`, which shares the primitive but is a background; a border literal with no border alias over `--gray-900` matched to the primitive itself; a near-duplicate count of 0 because an alias and its primitive, or two aliases on one primitive, are never a pair; an alias pointing at an undefined primitive written as one gap line, no row and no count. The README now shows the rule `SKILL.md` gained in 1.20.0 and the FAQ answer added in 1.21.0.

## [1.21.0] - 2026-12-24

- `README.md` FAQ: new answer on semantic tokens over a primitive palette, such as `--color-primary: var(--blue-600)` or `primary: colors.blue[600]`. The alias is followed to the value it ends on, per theme, and recorded with both; an alias and its primitive, or two aliases on one primitive, are never a near-duplicate pair; `Nearest token` names the alias whose role fits the literal, primitive in brackets; a chain that never resolves is one gap line, no row and no count. The README now carries the rule the 1.20.0 edge case put in `SKILL.md`.

## [1.20.0] - 2026-12-19

- `SKILL.md` edge case: a token whose value is another token, such as `--color-primary: var(--blue-600)`. A reference matched no row of Step 1's shape table, so a semantic tier over a primitive palette landed in no category and literals were matched to primitives only. The alias is now classified by the value its chain ends on, per theme, and recorded with both; an alias and its primitive, or two aliases sharing one primitive, are never a near-duplicate pair; `Nearest token` names the alias whose role matches the literal's declaration, with the primitive in brackets; a chain that never resolves is one gap line, no row and no count.

## [1.19.0] - 2026-12-14

- Step 2's raw-color list matched `#rrggbb`, `#rgb`, `rgb()`, `rgba()`, `hsl()` and `hsla()`, while Step 1 accepts `oklch()` and named CSS colors as token values. A literal in one of the missing shapes - `color: white`, `oklch(...)`, an 8-digit hex with alpha - was never counted, so the summary could read clean over real drift. The list now matches every shape Step 1 accepts, plus `#rrggbbaa` and `#rgba`; a named color is matched only as the value of a color-bearing property; `transparent`, `currentColor`, `inherit`, `initial`, `unset` and `revert` open no row. README FAQ on finding hardcoded colors matched.

## [1.18.0] - 2026-12-09

- `README.md` FAQ: new answer on a token reference with a literal fallback, such as `var(--brand, #2563eb)`. The fallback is not a raw color; it is checked against the token's defined value, opens no row when the two match, and opens one row at a raw literal's severity when they differ, with match-or-drop as the fix. The README now carries the rule the 1.17.0 edge case and the 1.17.1 Step 2 fix put in `SKILL.md`.

## [1.17.1] - 2026-12-04

- Step 2 read "any literal that is not itself the right-hand side of a token definition" as a raw color, which takes in the `#2563eb` of `var(--brand, #2563eb)`, while the fallback edge case added in 1.17.0 says that same literal is not a raw value. A reader working through Step 2 in order flagged the fallback before reaching the edge case that clears it.
- Step 2 now states, before the category list, that a fallback literal inside a token reference is matched by no category and is checked against its own token per the edge case. Patch: the edge case already decided the behavior; no severity or row rule moved.

## [1.17.0] - 2026-11-29

- `SKILL.md` edge case: a token reference with a literal fallback, such as `var(--brand, #2563eb)`. Not a raw value; a fallback that differs from the token's defined value opens one row at the severity of a raw literal of that category.

## [1.16.0] - 2026-11-24

- `README.md` FAQ: new answer on values computed from a token, such as `darken(theme.primary, 0.1)`. They derive from a token and open no row; only literals that reference no token are flagged, matching the CSS-in-JS edge case in `SKILL.md`.

## [1.15.0] - 2026-11-19

- The proposed-renames template opened "Only if a token's current name no longer matches its use", and the README's own worked rename says in its parenthesis that it is "not a name that stopped matching its use" - it is the loser of a token-and-token near-duplicate pair, merged into its survivor. Read literally, the template's "only if" excluded the one rename the repo demonstrates, and Step 2's merge instruction ("propose the rename for the loser's call sites") pointed at a section that did not admit it. Logged on 11-06 and taken today.
- The section now names both reasons a rename qualifies - a name that no longer matches its use, and a near-duplicate merge into a survivor - says nothing else qualifies, so a preferred name is still not a finding, and adds a reason field to each line so the reader can tell which of the two applies.
- The worked example already carries its reason in the parenthesis and needs no change. No severity, row or plan step moved.

## [1.14.0] - 2026-11-06

- Step 3 promised that every consolidation-plan step "ships independently without waiting for the others", and step 5 of the README's worked plan opens with "After the rename is approved" - the one step in the skill's own example that carries a precondition, with no rule anywhere behind it. The item the 10-28 run logged as seen and not taken.
- Read closely the example never broke the letter of the rule, which is why this is a silence and not a false statement: step 5 waits on the user's approval of the proposed-renames section, not on steps 1 to 4, and "the others" are the other steps. But the rule is the only thing a reader has when deciding whether a gated step may be written at all, and it answered a question one step away from the one they are asking. A reader applying it literally either drops the gate, which makes the plan apply a rename the report is forbidden to apply silently, or moves the step to the end of the plan, which breaks the smallest-diff-first order the same rule sets.
- Step 3 now states the case: a step applying a rename from the proposed-renames section carries the one precondition a step may carry, it waits on the user's approval of that proposal and never on another step, and it names the gate in its own line, keeps the place its size earns it, and leaves every other step shippable whether the approval arrives or not.
- Nothing in the worked example changes. Step 5 already names its gate inline and already sits where its size puts it, so the example becomes an instance of a stated rule rather than the exception to one. The rule also reads with the `## Rules` entry that renames are always a separate proposed section the user reviews before applying, and with the ordering rule that each step takes its place by its own size rather than sitting as a block at the end.
- Seen and not taken, for the next run on this repo: the proposed-renames template opens "Only if a token's current name no longer matches its use", and the README's worked rename says in its own parenthesis that it is "not a name that stopped matching its use" - a merge into the surviving token of a near-duplicate pair. The template's "only if" excludes the one rename the repo demonstrates.

## [1.13.0] - 2026-10-28

- The three z-index rows in the README's worked example carried fix cells reading "no z-index scale exists - define one and route this value through it", "same scale, one step below the modal" and "same scale, top step". Rows two and three named no scale of their own and could not be applied by anyone who arrived at them first. Logged on 10-23 and taken today.
- The 10-23 note read the defect as one finding split across three rows, the mirror of the inventory case. It is not that: the drift-count rule makes every raw color, off-scale value and z-index literal a row in exactly one table, so the summary's `Hardcoded z-index values: 3` reconciles against three rows and the unit here really is the literal. The rows stay three; what was wrong was inside the cells.
- A cell cannot lean on a row above it. The tables are sorted by severity, and the two ways a reader reaches a single row - a `File:line` match in their own diff, or a summary count being reconciled - both land on one row with no reason to have read another. "Same scale" named a scale that only row one proposed.
- Reading the rows together surfaced a second defect in the same cells: 9999 sits above 1000, so the dropdown is one step above the modal and not below it, and the toast at 10000 is above the dropdown. Step 2 collects z-index literals sorted by value, which is the order the table already printed them in, and the cells described the opposite stack.
- Each cell now states the shared condition, the scale the plan defines, and its own place in it: the bottom of the three steps for the modal, the middle step above the modal for the dropdown, the top step above the dropdown for the toast. The plan's single step still defines the scale and routes all three, because the scale has to exist before any literal can move.
- Step 3 gains the rule the cells were missing: every `Suggested fix` cell reads on its own, and where several literals of a no-baseline category close against one scale the plan has to define, each row carries the shared condition and its own place in that scale while the plan's step carries the move. Ordering is the rows' to state, since they hold the values the scale is built from, and which step runs first is the plan's.
- Carried to the README's how-it-works list as a bullet beside "One literal, one row", which was the nearest statement about what a row owns and said nothing about reading one alone.
- Nothing else moved: the summary counts, the evidence, the severity of the z-index rows and the consolidation plan are unchanged.
- Seen and not taken, for the next run on this repo: Step 3 says the consolidation plan is ordered smallest-diff-first and that each step ships independently without waiting for the others, and step 5 of the worked plan opens with "After the rename is approved" - a wait on a proposal the report itself files for approval. Waiting on a human decision may well be the one dependency a step is allowed, but the rule as written draws no such line.

## [1.12.0] - 2026-10-23

- The inventory edge case's `Suggested fix` cell read "collapse to the scale, starting with the 5 sizes used once each". That is a work order: it names a sequence and the batch that goes first. Deferred on 10-13 and again on 10-18, taken today.
- The cell stated the job the plan owns. 1.10.0 settled that a row and a step are different units - the row is the finding and stays single because the summary count reconciles against it, the plan is the work order - and the paragraph under the table derived that split by pointing at this cell as the thing the plan cannot ship. The repo was arguing against its own rendered row.
- It also stated the superseded arithmetic. 1.11.0 made the printed bound the one number that opens a row and kept the considered scale separate from it, so thirteen font sizes is three steps to ten. "Collapse to the scale, starting with the 5 sizes used once each" is five steps to eight, left standing in the single place a reader sees the finding rendered.
- The cell now reads `retire 3 values to bring the count inside the bound - the consolidation plan carries the order`. It names what closing the finding means and nothing about which value goes first.
- The paragraph below follows the cell. The fix taken as one move is still the sweep the smallest-diff-first order exists to break up, which is the derivation it always made - now made about the fix rather than about the repo's own wording.
- Carried to the README's smallest-diff-first bullet, which called 8-10 the target while the sentence beside it said the steps stop at the bound. It names the bound, 10. Same conflation, one line further out.
- Nothing else moved: the row stays single, the summary count still reconciles against it, the evidence under the table is unchanged, and the counted list stays the plan's basis for retiring the cheap values first. The README worked example reports 8 font sizes, 3 radius variants and 2 shadow depths, all inside their bounds, so it opens no inventory row and needed no change - read again rather than taken from the last run's note.
- Seen and not taken, for the next run on this repo: the three z-index literals in the worked example open three P2 rows whose fix cells read "no z-index scale exists - define one and route this value through it", "same scale, one step below the modal" and "same scale, top step", against one plan step that defines the scale and routes all three. Rows two and three cannot be applied on their own - they reference a scale row one proposes - so one finding is split across three rows, which is the mirror of the inventory case where one finding stays one row.

## [1.11.0] - 2026-10-18

- Radius and shadow shared one printed bound, `3-4 or fewer`, while Step 2's considered scale differs between them - `sm`/`md`/`lg` radius against 2-3 shadow depths. A fourth shadow depth therefore sat above every scale the skill names and inside the printed target, which is neither clean nor a finding, and nothing described the band. Deferred twice before this run.
- A range cannot be a threshold either. `3-4 or fewer` never said whether a fourth value opens a row, and 1.10.0 had just made the printed bound load-bearing: it is what lets a reader reconcile the summary against the P1 table by eye, since an inventory count above its threshold with no row is a gap in the report. A bound that does not resolve to one number cannot do that job.
- Each inventory category now prints the one count that opens a row: **11 font sizes, 5 radius variants, 4 shadow variants**, stated on the summary line as `target: 10 or fewer`, `4 or fewer` and `3 or fewer`. The numbers are derived, not picked. Radius gets the extra step over its three-step scale because a pill or fully-rounded value - `9999px`, `50%` - is a shape rather than a fourth point on the ramp: it does not interpolate with `sm`/`md`/`lg` and a product reaches it deliberately. Nothing plays that role for shadow, where every value is a point on one elevation ramp, so a fourth depth is already past the scale.
- The behaviour change is shadow at four depths, which now opens a P1 row where it did not, in the direction Step 2's own prose always pointed. Radius at four and font size at ten are unchanged - the old range already admitted them.
- The considered scale and the accretion line are kept as two different numbers doing two different jobs, which is 1.10.0's distinction and the reason the bound is printed at all. The consolidation plan stops at the bound that opened the row, so thirteen font sizes is three steps to ten rather than five to eight; going on to the scale is offered and never assumed.
- Step 2's bullet heading said "beyond 3 levels", a third number against the body's "past 3-4" and the scale's `sm`/`md`/`lg` plus 2-3. It is now "past their scale", with both bounds stated in the body.
- Carried to the severity rules, the inventory edge case and its worked row, the README summary, a how-it-works bullet and a new FAQ answer on why the two bounds differ. The README worked example reports 8 font sizes, 3 radius variants and 2 shadow depths, all inside the new bounds, so it still opens no inventory row and needed no other change - checked rather than assumed, since the shadow bound moved.
- Seen and not taken: the inventory edge case's `Suggested fix` cell still reads "collapse to the scale, starting with the 5 sizes used once each", which previews the work order the plan owns, so the cell and the plan state the same work and only one of them is the work order; deferred twice now.

## [1.10.0] - 2026-10-13

- An inventory finding now has a stated place and shape in the consolidation plan. The
  plan is declared ordered smallest-diff-first with each step a single PR-sized change
  that ships without waiting for the others, and since 1.9.0 an inventory category past
  its threshold opens exactly one P1 row whose fix is to collapse the values to the scale.
  That fix has neither property: collapsing thirteen font sizes touches every file that
  sets the property, which is the giant sweep the order exists to avoid, and the plan said
  nothing about where such a step goes or whether it may be split. The row and the plan
  step are now stated as different units. The row stays single, because the summary count
  reconciles against it, and the plan carries one step per value retired - the call sites
  of one off-scale value moved onto the nearest step of the scale, which is PR-sized and
  independent like every other step. The steps are read off the evidence already under the
  row and are never invented: the counted list names the values cheapest to retire for
  font size, and for radius and shadow, which carry no use counts, the step names the
  variant it retires. Each step takes its own place in the order by its own size instead
  of sitting as a block at the end, and the steps stop once the count is back inside the
  bound that opened the row, so thirteen sizes against a target of 8-10 is three steps to
  reach ten and five to reach eight, not thirteen, with the kept values named. The output template is unchanged,
  because the template's claim about a step was never the false one. The README's
  smallest-diff-first bullet carries the split. Why it stayed invisible: all three
  inventory counts in the worked example sit inside their thresholds, so the one report
  anyone copies opens no inventory row and its plan never meets the case.

## [1.9.0] - 2026-10-06

- Every inventory count in the summary now carries the threshold that decides whether it is
  a finding. `Distinct font sizes in use: <count> (target: 8-10 or fewer)` printed its
  bound; `Radius variants: <count> · Shadow variants: <count>` printed none, although
  Step 2 sets a line for both. So `Radius variants: 5` read as a fact rather than a finding,
  and the one place a reader meets the number was the one place that could not say five is
  over the line while two is fine.
- The bound printed is the one that opens a row: 8-10 or fewer font sizes, 3-4 or fewer
  radius and shadow variants. Step 2's tighter typical scale (`sm` / `md` / `lg` radius, 2-3
  shadow depths) describes a considered scale rather than the accretion line, and printing
  it instead would mark a clean four-step radius scale as over target.
- Drift counts still carry no target, and the rule now says why: any value above zero is a
  finding for raw colors, off-scale spacing and hardcoded z-index, so a target beside one of
  those would read as a tolerance this skill does not grant. The distinction is inventory
  against drift, not an oversight on two lines.
- The bound is also what makes the summary reconcilable by eye against the P1 table. Since
  1.8.0 an over-threshold inventory category opens exactly one P1 row, so a count above its
  threshold with no row is a gap in the report - and without the bound on the line, that gap
  looked exactly like a clean count.
- The README's worked example and its closing paragraph moved with the shape: both radius
  and shadow show their target, and the paragraph that explains why all three inventory
  categories open no rows now points at the bounds the summary prints. No threshold changed,
  no severity rule changed, and the reconciliation rule for inventory counts is unchanged -
  a category still opens either no row or one row, never a row per value.

## [1.8.0] - 2026-09-30

- An inventory finding past its threshold has a row it can actually be written in. Step 3
  told the report to `open a P1 row only for what is past the threshold` while all three
  tables are keyed by `File:line`, and font-size sprawl has no single line - the count is
  spread over every file that sets the property. Two of the four columns had no legal
  content either: `Value` because the finding is a set of thirteen sizes rather than one
  value, and `Nearest token` because the finding is how many values exist, not how far one
  sits from a token. The worked example in the README never reached the case, since all
  three of its inventory categories sit inside their thresholds, so the shape existed
  nowhere in the repo.
- The case is now an edge case with the row rendered. One row per over-threshold category,
  never one per value; the location cell says there is no single location; `Nearest token`
  reads `not applicable` and the entry separates that from the `none defined` cell already
  in Step 3, which answers a different question. The per-value list Step 2 collects goes
  under the table as that row's evidence, and the reconciliation rule is unchanged - an
  inventory category opens no row or one row, so its summary number is still a count of
  distinct values and is never matched against rows.

## [1.7.0] - 2026-09-22

- The near-duplicate gate says how a role is derived instead of assuming one exists. Step 2
  flagged pairs "within the same category (background, text, border)", a classification
  neither Step 1 nor Step 2 produces: Step 1's categories are the value-shape ones the
  summary table is keyed by (color, spacing, font-size, radius, shadow, z-index), and nothing
  anywhere recorded what a color is used for. The gate is now named as a role, so it no
  longer collides with the Step 1 category it is not, and each side carries its own
  derivation - a literal's role from the property of the declaration it sits on, which the
  walk is already reading to get the line number, and a token's from its `var(--name)` call
  sites, or from its name only where the name states the role outright.
- The shape the rule could derive least is the shape it matters most for, and that is now
  written down rather than left to fail quietly. Step 1 records `name -> value` and never
  visits a call site, so a token that is referenced nowhere and named for nothing has no
  derivable role - and token-to-token is the only pair that earns its own P2 row and the only
  one where neither side sits on a declaration to be read.
- A pair with one or both roles underivable is reported, with the unknown side named in the
  fix cell and the fix asked as a question rather than written as a merge. Dropping it would
  have the gate discard exactly the findings it exists to catch, with no count, no row and
  nothing downstream showing that a pair had been seen and set aside.

## [1.6.0] - 2026-09-16

- The README's example output is a complete report instead of an abridged one. It
  carried a note saying the P2 table and the rename proposal were cut and that the
  summary counts therefore ran ahead of the rows shown - which is the one thing the
  reconciliation rule added in 1.4.0 forbids, demonstrated by the only rendered report
  in the repo. Two shapes had never been shown anywhere as a result: the token-to-token
  near-duplicate, which 1.4.0 named as the only pair that earns its own row and whose
  fix edits the token set rather than a call site, and the rename proposal that pair
  produces for the loser's call sites.
- The example's counts now reconcile the way Step 3 asks. Drift counts equal their rows
  (three raw colors, one off-scale value, three z-index literals), the pair count states
  its split, and font size, radius and shadow are listed by value as inventory counts
  that open no rows - the case Step 3 describes and nothing rendered.
- The P2 rows also render two rules that existed only as prose: a `none defined` nearest
  token where the category has no baseline, and the fix that follows from it, which is to
  define the token rather than to name one that does not exist.

## [1.5.0] - 2026-09-11

- A token's value is now recorded per theme. Step 1 has always searched `[data-theme]`
  selectors alongside `:root`, and a themed codebase defines the same name in several of
  them on purpose, but the record was `name -> value`: one slot per name, holding whichever
  block was read last. Everything downstream then read a half-palette, and the half it lost
  is the one P0 is defined by - a hardcoded color inside a component that renders under an
  alternate theme.
- Nearest token is resolved inside one theme. A literal is compared against the palette of
  the theme its call site renders in - the selector it sits under, or the default theme when
  it sits under none. Compared against the wrong palette, a `#111111` in a dark block returns
  the token furthest from it, and the suggested fix paints a dark surface with a light one.
- Near-duplicate pairs are found inside one theme, for the reason the pair rule already
  implies: two values that never render together are not merge candidates. One name across
  two themes is never a pair, and two names that collide in one theme and not in another are
  a pair only in the theme where they collide, which the row now names. Without this, the
  token-to-token shape - the one that earns its own row and whose fix edits the token set -
  would propose merging a light token into a dark one.
- Summary gains a `Themes found` line, so a report says which palettes it read. New edge
  case for a themed codebase, including the token defined in the base block and missing from
  an override: it falls back to the base value, which is how a dark mode ends up with one
  light surface, but nothing bypassed a token, so it is named as a gap and opens no row.
- README gains the matching FAQ answer and a How-it-works line.

## [1.4.0] - 2026-09-06

- A literal that carries two drift categories now has a defined place in the
  report. A raw `#F7F7F7` next to a `--color-surface-muted: #F8F8F8` is both a
  raw-color finding and half a near-duplicate pair, and the reconciliation rule
  demanded every drift finding be a row in exactly one severity table with the
  summary count equal to the rows. One row left the pair count unreconciled; two
  rows put the same literal in two tables and billed the same fix twice, since
  replacing the literal with the token also ends the pair.
- Near-duplicate pairs are now classified by what each side is. Token and token
  is the only shape that earns its own row, and its fix edits the token set
  rather than a call site. Literal and token dissolves into the raw-color row
  that already names the token as its nearest. Literal and literal dissolves the
  same way where a color baseline exists, and where none does it is the whole
  finding, since neither side is drift against anything.
- Near-duplicate pairs moved out of the row-matched drift counts into their own
  reconciliation rule: the summary states the count and its split
  (`3 (1 token-to-token, 2 dissolved by the raw-color rows above)`), which is
  what makes the number check out without duplicating a row.
- The README example carried the defect in miniature - a `#F7F7F7` row whose
  nearest token was a near-duplicate of it, with neither the relationship nor
  the shared fix stated. It now shows both, and the How-it-works list carries
  the one-literal-one-row rule.

## [1.3.0] - 2026-08-18

- Token discovery no longer misses most of the token set. The CSS custom-property
  pattern was anchored to the value (`--[a-z-]+:\s*(#|rgb|hsl|oklch)`), so it
  matched colors only, and its name class excluded digits, so it also missed
  `--blue-500` and `--gray-100`. Against a ten-token `:root` block it found two.
  An undiscovered token is not treated as missing but as absent, so every correct
  use of its value elsewhere was reported as raw drift against a token that
  exists. The pattern now matches the declaration and Step 1 classifies by the
  shape of the value, with a category table.
- A category with no tokens now has defined behavior. The stop rule fired only on
  a completely empty token set, so the common shape - brand colors defined, no
  spacing scale - reached Step 2, where the spacing base was to be inferred from
  a token list that contained no spacing. The fallback ("most commonly 4px or
  8px") is the invented baseline the skill's own FAQ promises it never uses.
  Categories without a baseline are not scanned as drift; categories that compare
  the codebase against itself (font-size sprawl, radius and shadow counts,
  near-duplicate colors, ungoverned z-index) still run.
- The summary can no longer report `0` for a category it never audited. It states
  which categories have a baseline, and an unaudited one reads
  `no baseline - no spacing tokens found` with what would unlock it. The
  `Nearest token` column says `none defined` rather than naming a token invented
  to fill the cell.
- Edge case for a partial token set, and the README gains a matching FAQ answer
  and a coverage line in the example summary.

## [1.2.0] - 2026-08-11

- Every raw color now has a severity bucket. A literal on no interactive state
  and in no themed component matched none of P0, P1 or P2, so the category
  Step 2 calls the highest-value one had no home in an unthemed codebase, and
  the finding could only be dropped or inflated to P0 against the skill's own
  rule. It defaults to P1, with a stated downgrade to P2 for a genuinely
  one-off literal.
- Summary/table reconciliation rewritten. "Counts in the summary must equal the
  row counts" was unsatisfiable as written: distinct font sizes, radius and
  shadow variants count values in use rather than findings, and a near-duplicate
  pair is one finding across two locations. Drift counts now reconcile against
  rows, inventory counts against the listed values.
- README example gains a P1 raw-color row showing the new default, and is
  marked abridged so its summary counts no longer read as a rule violation.

## [1.1.0] - 2026-08-05

- Edge case: literals that are raw on purpose (inline SVG brand marks, vendor
  stylesheets, email templates where CSS custom properties do not resolve) are
  excluded from the drift count and listed under an "Excluded from the count"
  note instead, so the exclusion stays reviewable rather than silent.

## [1.0.0] - 2026-07-12

- Initial release: scans CSS, SCSS, Tailwind config, styled-components themes, and inline
  styles for raw colors, off-scale spacing, near-duplicate colors, font-size sprawl, and
  hardcoded z-index values.
- Severity model: P0 (breaks theming), P1 (scale drift), P2 (consolidation candidate).
- Report includes file:line evidence for every finding and an ordered, smallest-diff-first
  consolidation plan. Token renames are always proposed separately, never applied silently.
