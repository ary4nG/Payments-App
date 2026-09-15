---
title: PRD ↔ UX Design Reconciliation
created: 2026-08-09
sources:
  - _bmad-output/planning-artifacts/prds/prd-paymentCl-2026-07-05/prd.md
  - _bmad-output/planning-artifacts/prds/prd-paymentCl-2026-07-05/addendum.md
checked-against:
  - _bmad-output/planning-artifacts/ux-designs/ux-paymentCl-2026-08-09/DESIGN.md
  - _bmad-output/planning-artifacts/ux-designs/ux-paymentCl-2026-08-09/EXPERIENCE.md
---

# PRD ↔ UX Reconciliation

## 1. FR coverage (25 FRs)

Correction to the brief: EXPERIENCE.md does **not** contain a single consolidated "FR coverage" table. FR tags are scattered inline across the Information Architecture table, Component Patterns table, State Patterns table, and Key Flows. That's a documentation-shape observation, not a coverage gap — verified by extracting every `FR-\d+` occurrence: **all 25 FRs (FR-1 through FR-25) are referenced at least once.** No FR is silently dropped.

Two FRs have thin coverage worth flagging:

- **FR-24 (per-event minimum transfers)** — only ever referenced via tag, never given its own behavioral spec. The State Patterns row "Event completed" says a "Final settle-up view shown to all participants" but never describes *what that view actually contains*. Every other settlement-adjacent surface (Settlement module, Item row, Tax/charges block) gets a full Component Pattern row; the Net Settlement Engine's actual output — a set of minimum who-pays-whom transfers — does not. Given the addendum's data model (`Settlement`: `from_user`, `to_user`, `amount` — implying discrete pairwise records, not one aggregate balance per person), it's unclear from EXPERIENCE.md whether the "final settle-up view" lists multiple transfer pairs or just restates each participant's single net balance. For events with ≥4 participants, minimum-transfer-count optimization can require a person to pay two different counterparties, which the current "Settlement screen reached from *own balance row*" model (singular) doesn't obviously accommodate. **Recommend:** add a Component Pattern entry for the completed-Event settle-up view that explicitly states whether it's a per-person balance list or a transfer-pair list.
- **FR-25 (group-aggregate minimum transfers)** — reasonably covered via Group detail IA row and UJ-4, but inherits the same ambiguity as above at the Group-aggregate level.

## 2. Non-Goals (§5) / Out-of-Scope (§6.2) — respected

Checked each out-of-scope item against EXPERIENCE.md/DESIGN.md for accidental scope creep:

- Push notifications — explicitly banned ("Banned: push-notification re-engagement…", Interaction Primitives) and the Foundation section explains *why* the Home surface exists (no notification channel). Respected, and reinforced rather than contradicted.
- Native app / platform gestures — "No native app, no platform-specific gesture set… this is one web surface" (Responsive & Platform). Respected.
- Automatic settlement verification — "no automatic status, since there is no payment verification" (State Patterns); Mark as Paid is manual-only everywhere. Respected.
- OCR itemized scanning — no OCR-adjacent flow anywhere in either doc; line items are manual-entry only, matching FR-14's constraint. Respected.
- Social acknowledgment layer (reactions/celebration/nudges) — Voice and Tone table explicitly bans celebratory microcopy ("✓ Expense logged successfully!" is a "Don't"); settlement-settled state explicitly has "no confirmation step, no undo shown." Respected.
- Pre-split mode, UPI/SMS auto-import, device-contacts access — no trace of any of these; Add-participant search is explicit that it queries the app's own directory with "No device-contacts access," which is a good proactive guard against drifting toward the rejected auto-import idea.

No gaps found here — the UX docs actively reinforce these boundaries rather than needing an outside check.

## 3. Glossary consistency

Mostly consistent, with two minor drifts:

- **"Closed" vs "Completed"** — the PRD Glossary names the Event lifecycle states `open → completed`, and FR-10's testable consequences use "completed" throughout. EXPERIENCE.md's State Patterns table *labels* the state "Event completed" (matching the glossary), but every piece of user-facing copy and the Component Patterns row use "close/closed" instead: "Close event" control, "Closed by {creator} on {date}," Voice and Tone's example "Event closed by Ary. No more expenses can be added." This mirrors an inconsistency already present in the PRD itself (FR-10 is titled "Close an Event" but its body says "mark it complete"), so it's not a UX-introduced error — but EXPERIENCE.md never uses "completed" in any user-facing string, only internally as a state-table label. Worth a pass to pick one verb for user-facing copy and note the mapping explicitly.
- **"Split by Contribution"** — Glossary defines the full term "Split by Contribution." EXPERIENCE.md's Tax/charges block row shortens this to the UI label "By Contribution." Likely a deliberate copy-length choice, but if that's the literal on-screen label it's worth confirming it's intentional shorthand rather than drift.

Everything else (User, Group, Event, Expense, Split by People, Split by Items, Guest Stub, Settlement, Net Settlement Engine) is used consistently and capitalized consistently between PRD and EXPERIENCE.md. "UPI Deep Link" is capitalized as a proper term in the Glossary but appears lowercase ("deep-link," "deep link icons") throughout EXPERIENCE.md — read as intentional common-noun usage rather than a defined-term reference, so not flagged as an error, just noted.

## 4. `[NOTE FOR PM]` callouts — UX implications

- **FR-8/FR-11 edit-after-settlement limitation** — correctly reflected. State Patterns' "Editing a logged expense" row explicitly states edits are allowed "regardless of whether participants already viewed/acted on it — no 'are you sure, someone already saw this' gate," which is the accepted-limitation behavior the PRD note describes (no reconciliation UI, deferred to post-MVP). No gap.
- **FR-25 net-settlement tie-breaking** — the PRD note says tie-breaking among multiple minimal-transfer solutions is an open implementation choice, determinism not required. EXPERIENCE.md doesn't surface multiple candidate solutions to the user anywhere (it only ever shows the chosen result), so there's no UI decision that depends on tie-breaking — this is a non-issue for UX, correctly left unaddressed. Noted for completeness, not a gap.

## 5. Addendum-driven UX decisions

- **Per-app deep-link icons** — addendum flags that showing individual GPay/PhonePe/Paytm icons requires resolving each app's own URI scheme rather than one generic `upi://` chooser. EXPERIENCE.md and DESIGN.md both correctly design distinct per-app tiles (`upi-app-tile`/`upi-app-icon` components, Settlement module spec), matching this mechanic. Good.
- **Client-side QR generation** — addendum specifies QR is generated client-side per NPCI/BharatQR spec. EXPERIENCE.md's Settlement module description says "QR code (client-generated, standard UPI QR)" — matches.
- **Settlement data model (`confirmed_by`: self | Group/Event creator)** — matches EXPERIENCE.md's on-behalf-marking design for Guest Stubs exactly.
- **Gap: account deletion has no designed entry point.** FR-7 ("historical data survives account deletion") assumes an account-deletion action exists somewhere, but neither EXPERIENCE.md's IA table nor its State Patterns describe how a User actually initiates deletion. The Profile/Account IA row only lists "UPI ID (add/edit), account details, sign out (FR-2, FR-3)" — no delete-account entry point, confirmation flow, or warning copy (e.g., explaining that Groups/Events will show them as a former-member placeholder afterward). FR-7's *consequence* is designed (the "Former member" state pattern); the *trigger* is not. Recommend adding an IA/State Patterns entry for account deletion itself.

## Summary of findings

1. **FR-24/FR-25 final settle-up view is underspecified** — no Component Pattern defines whether the post-close view is a per-person balance list or a transfer-pair list, despite the addendum's pairwise `Settlement` data model suggesting the latter.
2. **No account-deletion UX designed** — FR-7's consequence (former-member placeholder) is specified, but the deletion action/confirmation flow that triggers it is absent from both docs.
3. **"Closed" (user-facing copy) vs "Completed" (glossary/state-table term) drift** — inherited from the PRD's own FR-10 title/body mismatch, but EXPERIENCE.md never uses "completed" in any copy shown to users, only as an internal table label.
4. **"By Contribution" vs glossary's "Split by Contribution"** — likely intentional UI shorthand, flagged for confirmation only.
5. **(For completeness, not a new finding) UJ-5** exists in EXPERIENCE.md with no PRD counterpart — already a known, accepted addition per the task brief, not re-flagged as a gap.

No violations of Non-Goals/Out-of-Scope were found; all 25 FRs have some coverage.
