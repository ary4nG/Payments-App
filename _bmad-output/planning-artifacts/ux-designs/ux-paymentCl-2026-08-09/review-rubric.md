# Spine Pair Review — paymentCl

## Overall verdict
The spine pair is strong on flow, token, and inheritance mechanics — every `{path.to.token}` reference in both files resolves cleanly, all 25 FRs and all 4 PRD-sourced UJs are present verbatim, and DESIGN.md's section order matches the canonical spec exactly. The real weakness is coverage depth in DESIGN.md.Components: it specs only 7 components (list-row, section-label, button-primary, button-success, qr-module, upi-app-tile, empty-state) against EXPERIENCE.md's 16 Component Patterns rows, leaving form inputs, the avatar toggle, and the destructive delete-account button without visual tokens — including one literal broken reference ("DESIGN.md avatar-state tokens") that points at nothing. A downstream consumer can source-extract the ledger/settlement UI cleanly but will hit undefined territory the moment they build any data-entry surface.

## 1. Flow coverage — strong
Checked all 5 UJs for named protagonist, numbered steps, bold **Climax**, and failure path.
### Findings
- **low** UJ-4 has a bolded `**Climax:**` step but no matching `**Resolution:**` step (steps 4–5 read as resolution content but aren't labeled), unlike UJ-1/2/3/5 which all bold both beats (EXPERIENCE.md lines 176–184). *Fix:* bold "**Resolution:**" on step 5 for consistency.

## 2. Token completeness — strong
Extracted every frontmatter token and every `{path.to.token}` reference in both files (regex scan). All color tokens have both hex value and light/dark pair. Every reference in DESIGN.md and EXPERIENCE.md (`{colors.danger}`, `{colors.success}`, `{colors.text-secondary}`, `{typography.item-meta}`) resolves against DESIGN.md's frontmatter by exact key. No misses.
### Findings
None.

## 3. Component coverage — thin
Extracted every component name from DESIGN.md.Components (7: list-row, section-label, button-primary, button-success, qr-module, upi-app-tile, upi-app-icon/empty-state) and EXPERIENCE.md.Component Patterns (16 rows). Cross-checked each.
### Findings
- **critical** EXPERIENCE.md (line 71, Item row) states included/excluded avatars are "visually distinguished... per `DESIGN.md` avatar-state tokens" — no such tokens exist. DESIGN.md's only mention of "avatar" (Shapes section, line 206) explicitly defers it: "`{rounded.full}`... reserved only if a future component genuinely needs it, e.g. an avatar." This is a broken reference on a component load-bearing for the core Split-by-Items flow (UJ-1) and used in nearly every list surface. *Fix:* add an `avatar` component token block (size, included/excluded state colors, border) to DESIGN.md.Components before this reaches story-dev.
- **high** No component token exists anywhere in DESIGN.md for text/number input fields (no border, background, or focus-ring color/radius specified). Yet EXPERIENCE.md's Accessibility Floor requires "Visible focus states on every interactive element (buttons, avatar toggles, tab bar items, **form fields**)" (line 121), and at least 4 Component Patterns rows are literally input fields (Amount field, Per-person note field, Item row name/amount entry, Add-participant search). *Fix:* add a `text-field` (or similar) component entry to DESIGN.md with border/background/focus tokens — every write flow in the app depends on it.
- **high** "Delete account" (EXPERIENCE.md line 82) calls for "tactile/modular treatment" on a destructive action but DESIGN.md defines only `button-primary` (accent) and `button-success` (success green) — no `button-danger` token pairing the danger color with a radius/shadow spec. The Colors section does say danger is used for "destructive confirmations" but that's a color assignment, not a component spec. *Fix:* add a `button-danger` entry to DESIGN.md.Components (or explicitly state Delete account reuses `button-primary`'s shape with `{colors.danger}` fill).
- **medium** "Balance row" (EXPERIENCE.md Component Patterns) and "List row" (DESIGN.md Components) are clearly the same underlying component but never cross-referenced by name or token (`{components.list-row}` is never used in the Balance row's own behavioral description). A consumer scanning by component name alone won't find the match. *Fix:* either rename EXPERIENCE.md's row to "List row" to match DESIGN.md, or add the `{components.list-row}` token reference explicitly to the Balance row entry.
- **low** Split-method selector, Tax/charges block, and Event status header (EXPERIENCE.md Component Patterns) have no dedicated DESIGN.md token, but each is composable from already-specified typography/color tokens (plain text choices/labels, no new shape). Not blocking, but worth a one-line note in DESIGN.md.Components confirming they're intentionally token-less compositions rather than an oversight.

## 4. State coverage — adequate
Walked every IA surface against the State Patterns table (14 rows) plus states embedded in Key Flows narrative.
### Findings
- **medium** No loading/skeleton state is defined anywhere for Home, Groups, or Events on initial data fetch (compare to the calibration example's explicit "`Today's prompt is loading.` with skeleton" cold-open state). For a live web app making API calls this is a real, commonly-hit state. *Fix:* add a "Cold load / fetching" row to State Patterns for the three list-bearing tabs.
- **medium** Guest settlement page (a public, no-login surface reached by strangers via shared link — EXPERIENCE.md line 38) has no defined state for an invalid/expired/already-deleted-Stub link. Given the Accessibility Floor explicitly flags this surface as "often a stranger's first and only contact with the product," a broken-link dead end is a real, unaddressed edge case. *Fix:* add a state row for invalid/unreachable guest link.
- **low** "Group with zero Events" empty state is only mentioned in UJ-4's failure paragraph (EXPERIENCE.md line 184), not captured as a formal row in the State Patterns table alongside Empty Groups/Empty Events/Empty Home digest. *Fix:* promote it to a State Patterns row for consistency with the other empty states.

## 5. Visual reference coverage — expected-not-yet-done
No `mockups/` or `wireframes/` directory exists yet; only `.working/hybrid-hairline-modular.html` (referenced correctly in EXPERIENCE.md's Information Architecture composition-reference line) and other `.working/` exploration files. Per the stated workflow, key-screen mocks are promoted after this reviewer gate, so this is not scored as a defect.
### Findings
None (deferred by design).

## 6. Bloat & overspecification — strong
Both files are lean for the stakes (consumer/hobby-build). DESIGN.md's narrative justifications (e.g. the four rejected dark-mode variants, the rejected pill-badge pattern) are decision-log context that earns its place — it prevents re-litigation, not padding. No sections found that restate information already covered elsewhere, and no token is defined but never used in prose.
### Findings
None.

## 7. Inheritance discipline — adequate
sources frontmatter (`prd.md`, `addendum.md`) resolves to real files at the stated path. All 4 PRD-defined UJ titles carry over verbatim (UJ-1–UJ-4); UJ-5 is a known, already-logged addition (not re-flagged here). All 25 FR references (FR-1–FR-25) are used and match the PRD's numbering. Neither file has a standalone Glossary section — matching both calibration EXPERIENCE.md examples, which also omit one — so terms are checked for consistency with the PRD's §3 Glossary inline instead; spot-checked terms (Guest Stub, Split by Contribution, Net Settlement Engine, "closed" vs "completed") are used consistently, and the closed/completed register difference is explicitly called out as intentional (EXPERIENCE.md line 79). The component-name mismatches are captured under §3 above rather than repeated here.
### Findings
None beyond §3's component-naming items.

## 8. Shape fit — strong
DESIGN.md's 8 body sections appear in the exact canonical order (Brand & Style → Colors → Typography → Layout & Spacing → Elevation & Depth → Shapes → Components → Do's and Don'ts). EXPERIENCE.md carries all the sections shown in both calibration examples (Foundation, IA, Voice and Tone, Component Patterns, State Patterns, Interaction Primitives, Accessibility Floor, Responsive & Platform, Key Flows) except "Inspiration & Anti-patterns," which both calibration examples include but which appears to be optional/omittable — not flagged as a defect given no explicit "required" marker was available to check against.
### Findings
- **low** DESIGN.md and EXPERIENCE.md frontmatter both use `title:` where the design-md-spec.md reference (and all three calibration DESIGN.md examples, all three of which use `name:`) specifies `name` as the required field. Applied consistently across both files, so nothing fails to resolve internally, but a spec-literal parser looking for `name` would come up empty. *Fix:* rename `title` → `name` in both files' frontmatter, or confirm `title` is an accepted house-style alias.

## Mechanical notes
- No broken `{path.to.token}` references found in either file (full regex extraction cross-checked against DESIGN.md frontmatter — all resolve).
- One broken *prose* reference: "DESIGN.md avatar-state tokens" (EXPERIENCE.md line 71) names a token group that does not exist in DESIGN.md (see §3, critical).
- Frontmatter completeness: DESIGN.md has all spec-required token categories (colors incl. light/dark pairs, typography, rounded, spacing, components); EXPERIENCE.md's `sources` list resolves to two real files. Both files use `title`/`status`/`created`/`updated` as extra/renamed keys beyond the design-md-spec.md's minimal `name`/`description` (see §8, low).
- FR coverage: all 25 FRs from the PRD appear at least once in EXPERIENCE.md; no orphaned or invented FR numbers found.
- UJ-5 (Split by People, standalone) is a deliberate, already-logged addition beyond the PRD's UJ-1–UJ-4 — confirmed via `.memlog.md` line 28 — not re-raised as a finding here.
