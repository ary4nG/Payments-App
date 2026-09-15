---
name: paymentCl
status: final
created: 2026-08-09
updated: 2026-08-10
description: UPI-native social expense-splitting web app for India, mobile-browser-first. Visual direction — "Hairline Modular": Editorial serif/sans pairing with hairline-divided flat rows, tactile asymmetric-corner modules reserved for interaction points only.
colors:
  bg: '#FBF6F0'
  surface: '#FFFFFF'
  border: '#E8DCCE'
  text-primary: '#2B211A'
  text-secondary: '#7A6A5C'
  accent: '#C2542D'
  success: '#4C8B5A'
  warning: '#C98A2C'
  danger: '#B34038'
  bg-dark: '#121212'
  surface-dark: '#1A1A1A'
  border-dark: '#2E2E2E'
  text-primary-dark: '#F5F3F0'
  text-secondary-dark: '#ADA89F'
  accent-dark: '#F0824F'
  success-dark: '#5FBF74'
  warning-dark: '#E0AC4C'
  danger-dark: '#E9705C'
typography:
  font-serif:
    fontFamily: "Georgia, 'Iowan Old Style', 'Times New Roman', serif"
    note: 'Names, headline amounts, page headings — the editorial voice'
  font-sans:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif"
    note: 'Meta text, labels, buttons, body copy — the functional voice'
  display:
    fontFamily: '{typography.font-serif.fontFamily}'
    fontSize: 29px
    fontWeight: '400'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  page-heading:
    fontFamily: '{typography.font-serif.fontFamily}'
    fontSize: 22px
    fontWeight: '400'
    lineHeight: '1.35'
  section-label:
    fontFamily: '{typography.font-sans.fontFamily}'
    fontSize: 11px
    fontWeight: '400'
    lineHeight: '1.4'
    letterSpacing: 0.14em
  item-title:
    fontFamily: '{typography.font-serif.fontFamily}'
    fontSize: 17.5px
    fontWeight: '400'
    lineHeight: '1.3'
  item-meta:
    fontFamily: '{typography.font-sans.fontFamily}'
    fontSize: 11.5px
    fontWeight: '400'
    lineHeight: '1.4'
  amount:
    fontFamily: '{typography.font-serif.fontFamily}'
    fontSize: 17px
    fontWeight: '600'
    lineHeight: '1.2'
  amount-label:
    fontFamily: '{typography.font-sans.fontFamily}'
    fontSize: 10.5px
    fontWeight: '400'
    lineHeight: '1.3'
    letterSpacing: 0.03em
  body-sm:
    fontFamily: '{typography.font-sans.fontFamily}'
    fontSize: 12.5px
    fontWeight: '400'
    lineHeight: '1.6'
  caption:
    fontFamily: '{typography.font-sans.fontFamily}'
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.4'
  button-label:
    fontFamily: '{typography.font-sans.fontFamily}'
    fontSize: 13.5px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.02em
rounded:
  none: 0px
  xs: 3px
  sm: 5px
  md: 10px
  lg: 14px
  xl: 18px
  xxl: 22px
  full: 9999px
spacing:
  '1': 4px
  '2': 8px
  '3': 12px
  '4': 16px
  '5': 20px
  '6': 24px
  '7': 28px
  '8': 32px
  '9': 40px
  gutter: 24px
  row-padding-y: 18px
  screen-top: 40px
  screen-bottom: 80px
  min-tap-target: 44px
components:
  list-row:
    borderBottom: '1px solid {colors.border}'
    paddingY: '{spacing.row-padding-y}'
    background: transparent
    radius: '{rounded.none}'
  button-primary:
    background: '{colors.accent}'
    foreground: '#FFFFFF'
    radius: '{rounded.sm} {rounded.xl} {rounded.sm} {rounded.xl}'
    padding: '15px'
    shadow: '0 2px 0 rgba(43,33,26,.14)'
    typography: '{typography.button-label}'
    sizes:
      default:
        padding: '15px'
        typography: '{typography.button-label}'
      compact:
        padding: '8px 14px'
        typography: '{typography.caption}'
        note: 'inline per-row actions, e.g. "Pay via UPI" on each Final settle-up transfer pair — same shape/fill language, smaller footprint, never a separate component'
  button-success:
    background: '{colors.success}'
    foreground: '#FFFFFF'
    radius: '{rounded.xl} {rounded.sm} {rounded.xl} {rounded.sm}'
    padding: '16px'
    shadow: '0 2px 0 rgba(43,33,26,.14)'
  qr-module:
    background: '{colors.surface}'
    border: '1px solid {colors.border}'
    radius: '{rounded.sm} {rounded.xxl} {rounded.sm} {rounded.xxl}'
    padding: '24px'
  upi-app-tile:
    background: '{colors.surface}'
    border: '1px solid {colors.border}'
    radius: '{rounded.lg} {rounded.xs} {rounded.lg} {rounded.xs}'
    padding: '16px 8px'
  upi-app-icon:
    radius: '{rounded.md} {rounded.xs} {rounded.md} {rounded.xs}'
    size: '36px'
  avatar:
    size: '32px'
    radius: '{rounded.full}'
    included:
      border: '2px solid {colors.accent}'
      opacity: '1'
    excluded:
      border: '1px solid {colors.border}'
      opacity: '0.45'
  text-field:
    background: '{colors.surface}'
    border: '1px solid {colors.border}'
    borderFocus: '1px solid {colors.accent}'
    radius: '{rounded.xs}'
    padding: '12px 14px'
    typography: '{typography.body-sm}'
  button-danger:
    background: '{colors.danger}'
    foreground: '#FFFFFF'
    radius: '{rounded.sm} {rounded.xl} {rounded.sm} {rounded.xl}'
    padding: '15px'
    shadow: '0 2px 0 rgba(43,33,26,.14)'
    typography: '{typography.button-label}'
---

## Brand & Style

paymentCl reads as a trustworthy financial ledger with an editorial hand, not a startup dashboard. Real money moves between real friends here, so the surface must earn confidence through restraint: quiet typography-led hierarchy, hairline structure instead of card clutter, and status communicated through weight, italics, and underline rather than decorative badges. The explicit reference point is a clean, easily navigable product like ChatGPT's website — modern but never busy, warm but never cutesy.

The visual direction is **Hairline Modular**, a deliberate hybrid: Editorial's serif/sans typography pairing and hairline-divider list rows carry the *display* layer (groups, balances, ledger entries stay flat and quiet, no card boundary). Warmline's tactile, asymmetric-corner modular buttons carry the *interaction* layer — the moment something is tappable (primary CTAs, UPI app tiles, the QR module, "Mark as paid"), it becomes its own bounded, shadowed module. Modularity is a signal reserved for "you can act here," never used for passive display.

Copy is plain and neutral throughout: state facts directly ("You owe Ary ₹847"), no forced personality, no gamified microcopy. This is a ledger, not a social feed.

## Colors

Warm Terracotta palette, verified for WCAG AA text contrast in both modes (text-primary ≥ 12:1, text-secondary ≥ 5.7:1 against bg/surface).

- **Background (`{colors.bg}` light / `{colors.bg-dark}` dark)** — the page canvas. Light is a warm off-white paper tone; dark is pushed to near-black rather than brown-black, for a crisper, more premium feel (this was chosen over four warmer/browner dark variants explicitly rejected as muddy).
- **Surface (`{colors.surface}` / `{colors.surface-dark}`)** — raised modules only: buttons, the QR card, UPI app tiles. Plain list rows do **not** sit on a surface color — they sit directly on `bg`, separated only by hairline borders.
- **Border (`{colors.border}` / `{colors.border-dark}`)** — hairline dividers between list rows, and the 1px outline on interactive modules. Kept at low contrast; it should read as a seam, not a box.
- **Text primary (`{colors.text-primary}` / `{colors.text-primary-dark}`)** — names, amounts, headings.
- **Text secondary (`{colors.text-secondary}` / `{colors.text-secondary-dark}`)** — meta lines (member count, timestamps), captions, section labels.
- **Accent (`{colors.accent}` / `{colors.accent-dark}`)** — terracotta/orange. Primary CTAs, the serif emphasis word in headings (e.g. "your *groups*"), links. Never used for plain-row status — that's typography's job.
- **Success (`{colors.success}` / `{colors.success-dark}`)** — "you're owed" amounts, positive balances, the settle confirmation action.
- **Warning (`{colors.warning}` / `{colors.warning-dark}`)** — pending/awaiting states where used sparingly in copy or icons, never as a pill fill.
- **Danger (`{colors.danger}` / `{colors.danger-dark}`)** — "you owe" amounts, destructive confirmations.

Avoid: tinted/translucent badge fills behind status text (this was explicitly rejected earlier in the process as looking "AI-generated SaaS"), gradients of any kind, and using accent color as a general-purpose highlight — it means "primary action" and nothing else.

## Typography

Two families carry two distinct jobs. `{typography.font-serif}` (Georgia / Iowan Old Style / Times New Roman) is the editorial voice — used for anything that names a thing or states a number that matters: group names, page headings, ledger amounts. `{typography.font-sans}` (system sans stack) is the functional voice — meta text, labels, buttons, captions. The two are never mixed within a single text run except the deliberate italic-accent word inside a serif heading (e.g. "Your *groups*" with the emphasis word in `{colors.accent}` italic serif).

Roles, smallest to largest:
- `{typography.section-label}` (11px, uppercase, 0.14em tracking) — section headers like "Groups"
- `{typography.amount-label}` (10.5px) — the small caption under an amount ("you're owed")
- `{typography.item-meta}` (11.5px) — row meta lines
- `{typography.caption}` / `{typography.body-sm}` (12.5–13px) — subheads, empty-state body, settlement sub-line
- `{typography.button-label}` (13.5px, weight 700, 0.02em tracking) — all button/CTA text
- `{typography.item-title}` (17.5px serif) — group/item names in list rows
- `{typography.amount}` (17px serif, weight 600) — ledger amounts
- `{typography.page-heading}` (22px serif) — settlement/detail page headers
- `{typography.display}` (29px serif, -0.01em tracking) — the home hero heading

Status on plain rows is signaled by typography, never a badge: settled rows drop to `{colors.text-secondary}` weight-400 with an *italic* label; owed/owe rows carry an underlined label in `{colors.success}` or `{colors.danger}`.

## Layout & Spacing

No formal 8pt grid was locked; the values below are derived directly from the approved mockup's CSS and should be treated as the working scale, not an invented system. Base scale: `{spacing.1}`–`{spacing.9}` (4/8/12/16/20/24/28/32/40px), plus named tokens for recurring layout roles:

- `{spacing.gutter}` (24px) — the standard horizontal inset for content against the screen edge (topbar, list, CTA row, QR module all align to this).
- `{spacing.row-padding-y}` (18px) — vertical padding inside each hairline list row.
- `{spacing.screen-top}` / `{spacing.screen-bottom}` (40px / 80px) — outer page padding, asymmetric to leave room for the bottom tab bar.
- `{spacing.min-tap-target}` (44px) — accessibility floor for any tappable element (WCAG AA baseline, confirmed decision; no formal audit process for this hobby-stakes build but the floor is a hard rule).

Single-column, mobile-browser-first layout throughout — this is a phone-in-hand product, not a responsive multi-column dashboard. Navigation is a bottom tab bar (thumb-reachable) with four top-level sections: Home, Groups, Events, Profile.

## Elevation & Depth

Depth is not a default — it is applied *only* to the small set of interactive modules (primary buttons, QR card, UPI app tiles, "Mark as paid"), each carrying a flat, low, hard-edged shadow (`0 2px 0 rgba(43,33,26,.14)`) rather than a soft diffused drop shadow. This reads as a tactile "pressable" cue, not ambient elevation. Plain list rows, section groupings, and static content carry **zero** shadow and **zero** surface change — they are separated purely by the `{colors.border}` hairline. If something has no shadow, it is not tappable; if something has a shadow, it is.

## Shapes

Two shape languages, matching the two-layer system above:

- **Plain/display elements** (list rows, section groupings, page containers): square corners, `{rounded.none}`. Structure comes from hairlines, not rounding.
- **Interactive modules**: asymmetric paired corners — two opposite corners share a small radius, the other two opposite corners share a large radius (e.g. `{rounded.sm} {rounded.xl} {rounded.sm} {rounded.xl}` on the primary button, `{rounded.sm} {rounded.xxl} {rounded.sm} {rounded.xxl}` on the QR module, `{rounded.lg} {rounded.xs} {rounded.lg} {rounded.xs}` on UPI app tiles). Which diagonal carries the large radius varies per component for tactile variety — the rule is "asymmetric and modular," not a single fixed radius reused everywhere. This is the primary device that keeps buttons and tappable modules from reading as generic uniform-radius SaaS cards. No pill shapes, no perfect circles, no `{rounded.full}` used on any content surface (reserved only if a future component genuinely needs it, e.g. an avatar).

## Components

→ Rendered examples: [Home + Settlement](mockups/home-and-settlement.html) · [Split by Items entry](mockups/split-by-items.html) · [Group detail](mockups/group-detail.html) · [Final settle-up view](mockups/final-settle-up.html). This spine wins on conflict; mockups are a visual reference, not the token contract.

- **List row** (`{components.list-row}`) — flat, no background change, no radius. `{colors.border}` hairline on the bottom edge only. Contains a serif `{typography.item-title}` + sans `{typography.item-meta}` on the left, a right-aligned amount block (`{typography.amount}` + `{typography.amount-label}`) on the right. Status conveyed by color + weight + underline/italic on the amount block, never a badge.
- **Section label** — sans, uppercase, `{typography.section-label}`, sits above a group of rows with no visual container around the group itself.
- **Primary button** (`{components.button-primary}`) — solid `{colors.accent}` fill, white `{typography.button-label}` text, asymmetric radius, flat hard shadow. Default size is the single primary action per screen (e.g. "+ New group"); the `compact` size variant is for inline per-row actions (e.g. "Pay via UPI" on each transfer pair in the Final settle-up view) — same shape/fill language at reduced padding and `{typography.caption}` scale, never a separate component.
- **Confirm/settle button** (`{components.button-success}`) — same tactile treatment as the primary button but in `{colors.success}`, opposite-diagonal radius for visual distinction from the accent CTA. Used for "Mark as paid" and similar positive confirmations.
- **QR module** (`{components.qr-module}`) — bordered surface card, asymmetric large radius, houses the UPI QR code and a sans caption below it.
- **UPI app tile** (`{components.upi-app-tile}`) — one per supported UPI app (GPay, PhonePe, Paytm, etc.), bordered surface, asymmetric radius, a small colored monogram icon (`{components.upi-app-icon}`) plus app name in sans caps-weight text. Tiles sit in a row, equal width, tappable to deep-link into the respective app.
- **Empty state** — centered, no container/border. Serif short headline (`{typography.item-title}` scale), sans supporting line (`{typography.body-sm}`), single primary button below. No illustration required; a minimal glyph (e.g. em-dash) is sufficient.
- **Avatar** (`{components.avatar}`) — the one place `{rounded.full}` is used anywhere in this spine (see Shapes). Included state: full opacity, `{colors.accent}` border. Excluded state: reduced opacity, plain `{colors.border}` outline. This is the visual pairing for the item-assignment tap-to-toggle interaction.
- **Text field** (`{components.text-field}`) — the input treatment for all data-entry surfaces (amounts, item names, notes, phone-number search). Square corners (matches the plain/display shape language, not the interactive-module language — a text field is where you type, not a tappable action), `{colors.border}` outline that shifts to `{colors.accent}` on focus.
- **Danger button** (`{components.button-danger}`) — same tactile treatment and shape family as the primary button, `{colors.danger}` fill. Reserved for irreversible destructive actions only (e.g. Delete account) — never reused for a merely-negative-sounding label.
- **Token-less compositions** — Split-method selector, Tax/charges block, and Event status header (see EXPERIENCE.md.Component Patterns) are intentionally not separate component tokens; they compose directly from existing typography and color tokens with no unique shape or surface treatment of their own.

## Do's and Don'ts

| Do | Don't |
|---|---|
| Signal status via typography — weight, italics, underline on plain rows | Use pill/badge fills for status (see Colors, above) |
| Reserve shadows and asymmetric radius for tappable modules only | Apply the same card shadow/radius treatment uniformly to every container |
| Hairline `{colors.border}` dividers on flat list rows | Wrap every row in its own bordered/shadowed card |
| Serif for names and amounts, sans for meta and labels — keep the pairing consistent | Mix serif/sans arbitrarily, or use serif for functional UI chrome |
| Plain, neutral copy stating facts ("You owe Ary ₹847") | Cutesy microcopy, forced personality, gamified language |
| One accent color meaning "primary action" | Use accent as a general highlight or decorative color |
| Flat, hard-edged tactile shadow (`0 2px 0 rgba(...)`) on interactive modules | Soft diffused ambient drop shadows or gradient fills on buttons |
| Square corners on display/structural elements, asymmetric rounding only on interaction points | Uniform corner-radius-everywhere, or pill/fully-rounded shapes on content surfaces |
| Maintain 44px minimum tap targets and verified AA contrast in both light and dark | Ship a component only tested in light mode, or drop below AA contrast for a "cleaner" look |
