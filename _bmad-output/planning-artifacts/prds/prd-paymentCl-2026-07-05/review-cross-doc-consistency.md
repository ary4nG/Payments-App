---
title: Cross-document consistency review — PRD vs UX vs Architecture vs Post-MVP backlog
reviewed: 2026-12-19
scope: prd.md + addendum.md (rev. 2026-12-13) against EXPERIENCE.md, DESIGN.md (behavioural claims only), mockups/ (as cues), UX .memlog.md, architecture .memlog.md, PostMvp/post-mvp-features.md
method: read-only review; no documents edited
---

# Cross-document consistency review

## Verdict

The 2026-12-13 revision closed the gaps it set out to close. UJ-5, FR-26 (Generate QR), FR-27 (Home digest), role-based Transfer rows, on-demand Group Settle up, saved Transfers, account deletion, phone-directory search, the negative-remainder guard and the decline-merge path all now match the UX spine. Every FR number cited in EXPERIENCE.md resolves to the right requirement, and post-MVP item 1 now correctly points at FR-11.

The PRD still does not fully agree with the other documents. When it imported the architecture decision ("Transfers are saved when computed"), it created a conflict with the UX journeys. In UJ-1 and UJ-2, people pay and Mark as Paid while the Event is still **open**, before any Transfer exists. Nothing defines how those payments, or payments made at Group scope, are counted when Transfers are later computed. That is the core money-correctness rule, and it is undefined in both documents. A cluster of permission and lifecycle questions is also left unanswered: who may add participants, log expenses, confirm a Guest Stub's payment, and what happens when a creator deletes their account.

| Severity | Count |
|---|---|
| High | 2 |
| Medium | 13 |
| Low | 15 |
| Informational (no action needed) | 1 |

Location shorthand: **PRD** = `prds/prd-paymentCl-2026-07-05/prd.md`, **ADD** = `addendum.md` (same folder), **EXP** = `ux-designs/ux-paymentCl-2026-08-09/EXPERIENCE.md`, **DES** = `DESIGN.md` (same folder), **UXLOG** = UX `.memlog.md`, **ARCHLOG** = `architecture/architecture-paymentCl-2026-08-10/.memlog.md`, **PMVP** = `PostMvp/post-mvp-features.md`. Line numbers are as of this review.

---

## High

### H1. Payments made while an Event is open have no Transfer to attach to, and nothing says how close-time Transfers count them
*Category: (2) PRD claim the UX doesn't support + (1) omission*

- **PRD:** FR-21 (L237) lets a debtor open the settlement screen "from the participant's own balance row while an Event is open". FR-23 (L242–245) covers Mark as Paid. The FR-25 note (L274) says "Transfers are saved when computed (on Event close or Group Settle up)". UJ-1 Resolution (L38): Ary closes "once he's confident everyone's settled", and then everyone sees "who pays whom". §8 (L318) says no open questions remain.
- **ADD:** The `Settlement (a Transfer)` entity (L30) exists only as "one row of Net Settlement Engine output, saved when computed (Event close, or Group Settle up)", and `confirmed` lives on that row.
- **EXP:** In the IA, the Settlement screen is reached from the "Event detail balance row tap (own balance)" (L37). In UJ-2 (L156–167), Priya pays and marks paid on an open Event. In UJ-1 step 11 (L152), Ary closes days later, after everyone has settled. Balances while open are "live/provisional" (L95). The final settle-up mockup shows a "Settled" row, but the spine never defines that state.
- **ARCHLOG:** L9–10 resolved "persist Transfers at computation time" but did not address payments made before any computation.

**Problem:** The main journey (UJ-2) records a Mark as Paid before any Transfer exists, so the addendum's data model has nowhere to store it. At close, the engine then computes Transfers. Neither document says whether it works on gross balances, which would re-ask Priya for ₹847 she already paid, or on balances net of confirmed payments. UJ-1's "close once everyone's settled" would then produce an empty or all-settled list. No document defines that list, or what a paid Transfer row shows (mockup: "Settled", no button).

**Suggested fix (PRD + addendum, then echo in EXP):**
1. Separate the two concepts. A **Payment** (the glossary's "Settlement", the act) is a confirmed debtor→creditor amount with a scope reference. A **Transfer** is an engine instruction. Add FR-23 consequences: a Mark as Paid on an open Event records a Payment against that pairwise debt; balances always equal expense shares minus confirmed Payments.
2. FR-24: Transfers at close are computed on balances net of all confirmed Payments. If every balance is already zero, the settle-up view says so ("Everyone is settled up. No transfers needed.").
3. FR-24 consequence: a Transfer row that has been marked paid shows the "settled up" status and no action button. Add this row state to EXP State Patterns.
4. Remove the "no open questions remain" claim in §8 until this is resolved.

### H2. Event-scope and Group-scope settlement can double-count the same debt, and Group recomputation is undefined
*Category: (2) PRD claim the UX doesn't support + (1) omission*

- **PRD:** FR-5 (L121–122) aggregates "across every Event ever logged". FR-24 (L260–265) computes per-Event Transfers on close. FR-25 (L267–274) computes "independent of any single Event's state". The FR-25 note: "A Transfer already marked paid stays paid even if a later computation would pair people differently."
- **ADD:** L30 `scope (Event | Group)` has no reference to *which* Event or Group.
- **EXP:** The Group "Settle up" row (L81) works "across the Group's full history independent of any single Event's status". The UJ-4 Resolution (L185) is the same.
- **ARCHLOG:** L10: paid state is "independent and stable even if a later recomputation (e.g. after new expenses are logged)" produces a different pairing.

**Problem:** A Group-nested Event that is closed produces its own Event Transfers. The same debts also feed the Group "Settle up" Transfers. If Priya pays the Event Transfer, nothing says the Group aggregate drops by that amount, and the reverse case is equally undefined. Each Settle up tap computes and saves a new set of Transfers. The old *unpaid* Transfers are not said to be voided, superseded or kept. Keeping a paid Transfer "paid" while a new computation ignores it either double-counts the payment or drops it. FR-5's running balance can never reach zero unless Payments from both scopes are subtracted.

**Suggested fix (PRD FR-5/24/25, addendum):**
1. Make one Payment ledger the single source of truth (see H1). The Event balance, the Group aggregate (FR-5) and both Transfer computations all equal expense shares minus *all* confirmed Payments between those people within that scope. A Payment made against an Event Transfer reduces the Group aggregate, and vice versa.
2. FR-25 consequence: a new Settle up computation voids every unpaid Transfer from the previous Group computation. Paid Transfers stay as Payments and are already reflected in the input balances.
3. Add `scope_id` (event_id | group_id) to the addendum entity.
4. State explicitly whether Group Settle up includes closed Events whose Event Transfers are still unpaid. Recommended: yes, through the shared ledger. Record this as an ARCHLOG decision.

---

## Medium

### M1. UJ-5's custom-amount step contradicts the FR-12 auto-fill rule (in both docs)
*Category: (1)/(2) journey contradicts FR*
- **PRD:** UJ-5 Path (L60): "enters amounts for two people; the last person's amount auto-fills as the remainder". FR-12 consequence (L173): the payer enters amounts for **all but the last** participant.
- **EXP:** UJ-5 step 6 (L196) enters two amounts, then "the last (fourth) participant's amount auto-computes". The UJ-5 Failure line (L202) talks about over-entering "the first three amounts".
- **Problem:** UJ-5 has four participants (Divya and three roommates). Entering two leaves the third unset, so the journey describes a state FR-12 makes unreachable. EXP is also inconsistent with itself (two vs three entered).
- **Fix:** In both docs, say she enters three amounts and the fourth auto-fills. Alternatively, define that the payer's own share is the auto-filled "last" field and say so in FR-12.

### M2. EXP UJ-4 attributes the everyday Group number to the Net Settlement Engine (FR-25), contradicting on-demand Settle up
*Category: (3) stale/incorrect FR reference + (1) contradiction*
- **EXP:** UJ-4 step 3 (L183): the headline number is "computed by the Net Settlement Engine at the Group-aggregate level … (FR-5, FR-25)". The same doc (L81) says the everyday view is a per-member net balance and the engine runs only on the Settle up tap.
- **PRD:** FR-25 consequence (L271): "The computation runs on demand … The everyday Group view shows only each member's net balance (FR-5)."
- **Fix (EXP):** Reword step 3 to say the number is "the sum of his balances across every Event in the Group (FR-5)" and drop FR-25 there. FR-25 belongs only in step 5.

### M3. The meaning of "net balance per member" differs between PRD, spine and mockup
*Category: (1) omission / ambiguity*
- **PRD:** FR-5 (L122) is "running net balance per member". UJ-4 (L55) is "one aggregate net number — what he owes or is owed".
- **EXP:** In the IA, Group detail shows "aggregate net balance per member" (L31). UJ-4 (L183) is the viewer's single number. In `mockups/group-detail.html`, member rows are viewer-relative pairwise ("Priya ₹430 owes you", "Rohan ₹90 you owe"), and the headline "You're owed ₹690" is their sum.
- **Problem:** Each member's absolute net position in the Group and viewer-relative pairwise balances are different computations with different data needs. Pairwise balances need a pairwise ledger and are not minimised. The mockup is "a cue, not the contract", but the contract itself is ambiguous.
- **Fix (PRD FR-5):** Pick one meaning and state it. Recommended: the viewer's own net headline, plus a per-member row showing what that member owes or is owed *relative to the viewer*, derived from pairwise debts net of Payments. Mirror the wording in EXP L31.

### M4. Home digest: the PRD narrows the "awaiting close-out" rule, and neither doc defines it
*Category: (2) PRD claim not supported + (1) omission*
- **PRD:** FR-27 (L101): "Events **they created** that are awaiting close-out". The granularity of "balances they owe / owed to them" is not stated.
- **EXP:** IA Home (L29) and UXLOG L17 say only "events awaiting close-out". Group detail is reached from a "Home digest row" (L31), which implies Group rows as well as Event rows. The Home mockup shows a global "Across everything, you're owed ₹410 net" plus a Groups list, not a digest.
- **Problem:** "Awaiting close-out" has no trigger: any open Event the user created, or one whose balances are all zero? Rows could be per Event, per Group or per person. The creator qualifier is a reasonable inference (only creators can close) but it is not in the UX.
- **Fix:** Add FR-27 consequences covering (a) row types: one row per Event or Group with a non-zero balance for the viewer; (b) the "awaiting close-out" rule: open Events the viewer created where every balance is zero, or all open Events they created (pick one); (c) whether a global net line appears. Update EXP L29 to carry the creator qualifier.

### M5. Who confirms a Guest Stub's payment is inconsistent (in both docs)
*Category: (4) terminology drift + (1) omission*
- **PRD:** FR-23 (L243) says "the Event/Group creator marks it". UJ-3 Resolution (L53) says "Ary (or whoever created the stub)". FR-17 (L210) says the Event/Group creator creates Stubs.
- **EXP:** Mark as Paid (L77) is "Event/Group creator". UJ-3 step 5 (L175) is "Ary (or whoever created the Stub)". No surface or row hosts the "Mark as paid on their behalf" control: the IA has none, and the Final settle-up and Group Settle up rows don't mention it.
- **Problem:** "Event creator", "Group creator" and "Stub creator" diverge in two cases. (1) A Group-member Stub is auto-added (FR-6) to an Event that a different member creates. (2) A Group-scope Transfer has the Stub paying someone other than the Group creator. The creditor in the Transfer is arguably the natural confirmer, but FR-26 says creditors never confirm.
- **Fix (PRD FR-23, then EXP):** Name exactly one role and add it to the glossary. Options: the creator of the Event or Group the Transfer belongs to, or the creditor of that Transfer as a deliberate exception to FR-26. Specify where the control appears, for example on the Stub's row in Event detail and in settle-up views. Align the UJ-3 text in both docs.

### M6. Participant, expense and Group-membership permissions are underspecified and differ between docs
*Category: (1) omission / (2) PRD claim not reflected*
- **PRD:** FR-9 (L144) says "The **Event creator** can add participants". FR-17 (L210) says the Event/Group creator adds Stubs. FR-4 (L115) says "A User can create a Group and add members", which is open to any user. FR-11 (L158) uses the passive "can be edited", so it is unclear by whom. FR-12/14 assume "the payer" logs, so logger = payer and there is no payer selector. PMVP item 1 (L14) says "the payer edits".
- **EXP:** Add participant is reachable from Event detail and Group detail (L36) with no role gate. It can also be opened inline from Add expense (L42), which any participant may reach. Event detail's "Add expense" (L33) has no role gate. Editing (L97) has no role gate.
- **Missing everywhere:** deleting an expense; whether a non-payer can log an expense someone else paid; removing or leaving a Group member and renaming a Group ("manage" in FR-4 is undefined); whether members added to a Group later join its open Events (FR-6 only covers "current" members at creation).
- **Fix (PRD):** Add a short permissions consequence block. Recommended starting point: any participant may log an expense and selects the payer (default: themselves); the logger or payer may edit and delete while the Event is open; only the creator adds or removes participants. Define Group member removal, or list it as out of scope in §6.2. Mirror role gates in the EXP IA and Component Patterns.

### M7. The Guest settlement link lifecycle and sharing surface are undefined, and the UX implies expiry the PRD doesn't state
*Category: (1) omission + (4) drift*
- **PRD:** FR-22 (L240) is a "public, no-login settlement page reachable via a shareable link" with "event context". UJ-3 (L51): "Ary shares a QR code **or** link".
- **EXP:** State "Invalid/expired Guest settlement link" (L105): "ask whoever sent it to share a new one". This implies links can expire or be regenerated. UJ-3 step 1 (L171) shares "the Guest Stub's settlement link", which is per Stub. No IA surface or control exists for getting or sharing the link.
- **Problem:** The no-install guest path is the subject of SM-2, yet neither doc says (a) whether a link is per Stub, per debt or per Transfer, which matters when a Stub owes two people or has debts in several Events; (b) what "event context" shows for a Group-scope Transfer; (c) whether and when links expire or can be revoked; (d) where the creator copies or shares the link, or shows a QR of it; (e) what the page shows once the debt is marked paid.
- **Fix (PRD FR-22 consequences, plus an EXP control):** Recommended: one link per unpaid Transfer or pairwise debt, regenerated by the creator, which invalidates the old one; it stops working once marked paid; "Share link" on the Stub's row uses the OS share sheet or copy. Choose "link" or "link + QR" and align UJ-3 in both docs.

### M8. Paying a creditor who has no UPI ID is undefined
*Category: (1) omission*
- **PRD:** FR-3 (L95–98) covers only the payee-side message. FR-21, FR-22 and FR-26 all assume a payee UPI ID.
- **EXP:** "No UPI ID set" (L89) appears on "Profile, and anywhere the user would otherwise be shown as payable". Neither the Settlement module (L76), the Guest page nor Generate QR (L80) defines its no-UPI state.
- **Fix (PRD FR-21/22/26 consequence, plus an EXP state):** For example: "If the payee has no UPI ID, the settlement screen shows the amount and 'Ary hasn't added a UPI ID yet', with no QR or app icons. Mark as Paid stays available (cash or other payment). Generate QR is hidden for a creditor with no UPI ID."

### M9. Non-functional requirements live only in the UX, and the PRD has no NFR section
*Category: (1) omission*
- **EXP:** Accessibility floor (L117–127): WCAG AA, including on the public guest page, ≥44px targets, focus states, tab order. Responsive (L129–136): authenticated surfaces must work at desktop width, and the guest link must work on WhatsApp Web. Offline (L104): no silent write failure, inline retry. Cold load (L90).
- **UXLOG:** L9: light and dark mode designed from the start.
- **PRD:** None of these appear. §6.1 lists only features.
- **Problem:** Story and test generation from the PRD will miss them. The desktop guest case also raises an unaddressed behaviour: per-app deep-link icons don't work on desktop, so should they be hidden there?
- **Fix (PRD):** Add a short §6.3 "Quality floor" that lists these as testable statements, pointing at EXP for detail. Decide how deep-link icons behave on non-mobile user agents.

### M10. Whether Mark as Paid can be undone is stated only in UX and architecture
*Category: (1) omission*
- **EXP:** "Settlement — settled" (L103): "No confirmation step, no undo shown — it's a direct fact-state flip."
- **ARCHLOG:** L10: paid state is "stable".
- **PRD:** FR-23 (L242–245) is silent.
- **Problem:** A mis-tap permanently records a payment that was never made. Combined with FR-11 edits and the PMVP item 1 limitation, the error cannot be corrected.
- **Fix (PRD FR-23 consequence):** State the rule explicitly: either "irreversible in MVP; a known limitation, see PMVP" (and add it to the backlog), or allow the confirmer to undo while the Event is open.

### M11. Account deletion with open obligations and creator-only powers is undefined
*Category: (1) omission*
- **PRD:** FR-7 (L127–131) covers only how history displays. FR-10 (only the creator can close), FR-17 and FR-23 (only the creator marks Stubs paid) all depend on the creator still existing.
- **EXP:** The Delete account flow (L82) and the Former member state (L101) say the same.
- **Problem:** If a creator deletes their account, their open Events can never be closed and their Stubs' debts can never be confirmed. Outstanding balances to and from the deleted user have no defined state.
- **Fix (PRD FR-7 consequences):** Either block deletion while the user has non-zero balances or open Events they created ("Settle or close these first"), or define a handover (for example, the Group creator inherits the role, or open Events auto-close). Mirror the result in the EXP confirmation copy.

### M12. Broken or stale journey traces in the PRD
*Category: (3) broken references*
- **PRD:** §4.4 Split by People (L165) says "Realizes UJ-1", but UJ-1 is Split by Items; the People-split journey is **UJ-5**. No FR or section anywhere says "Realizes UJ-5" (FR-8, FR-9, FR-12 and FR-13 all should). FR-26 (L248) says "Realizes UJ-1", but no journey step uses Generate QR. §4.2 (L110) traces only UJ-4, although UJ-1 attaches a Group (FR-6).
- **Fix:** §4.4 → "Realizes UJ-5". Add UJ-5 to FR-8, FR-9 and §4.3. Add UJ-1 to §4.2 and FR-6. Either add an in-person Generate QR beat to UJ-1 or UJ-4, or change FR-26's trace to "supports UJ-1/UJ-4 settle-up views".

### M13. The addendum entity name `Settlement` conflates the glossary's Settlement (act) and Transfer (instruction)
*Category: (4) terminology drift*
- **PRD glossary:** Transfer (L75) is an engine instruction. Settlement (L76) is "the act of a debtor paying a Transfer via UPI and manually marking it paid".
- **ADD:** L30 `Settlement (a Transfer)` combines the two into one row.
- **ARCHLOG:** L9 calls this fork the source of the original architecture question.
- **Problem:** This conflation is what hides H1 and H2.
- **Fix (ADD):** Rename the entity `Transfer` (scope, scope_id, from, to, amount, status: open | paid | void). Add a separate `Payment` (from, to, amount, scope_id, confirmed_by, confirmed_at, optional transfer_id). Keep the glossary as the naming authority.

---

## Low

### L1. EXP IA and Component FR references are incomplete
*Category: (3)*
- EXP IA "Settlement screen" (L37) lists only the own-balance-row entry. It is missing "Pay via UPI" from Event and Group settle-up views, which the PRD FR-21 (L237) and EXP L80 both include. The Generate QR creditor view and the Group settle-up Transfer list are not IA surfaces.
- The Group "Settle up" component (L81) cites only FR-25. It should also cite FR-26 (Generate QR applies to Group rows too) and FR-21.
- Add participant from Group detail (L36) cites FR-9, which is Event-only. It should cite FR-4.
- **Fix (EXP):** Add the second entry point and a "Creditor QR view" IA row (FR-26). Add FR-21 and FR-26 to L81 and FR-4 to L36.

### L2. Stale frontmatter and decision-log lines
*Category: (3)*
- EXP frontmatter `updated: 2026-08-10` (L5), although the file was edited on 2026-12-13 to add FR-26 and FR-27 references. UXLOG has no entry for that edit.
- UXLOG L28 still says "PRD only defines UJ-1 through UJ-4 … worth a PRD update". This is now resolved.
- PMVP frontmatter `updated: 2026-07-05` (L5), despite the 2026-12-13 FR-8→FR-11 fix.
- The PRD `.memlog.md` line "FR-8 accepts the known limitation" and UX `reconcile-prd.md` "FR-8/FR-11 edit-after-settlement" use pre-renumbering numbers. These are historical logs, so annotate rather than rewrite.
- **Fix:** Bump the `updated` dates. Append a UXLOG event recording the FR-26/27 reference edit and the UJ-5 resolution.

### L3. The post-MVP backlog is missing items the PRD and UX defer
*Category: (1)*
- PRD §6.2 (L301) says creditor-side acknowledgement is "skipped for MVP", and UXLOG L38 says "skipped for now". Both read as deferred, but neither is in PMVP.
- Device contacts access (L302) is not marked deferred or rejected.
- UX-deferred items are not in PMVP: a desktop layout (EXP L131) and draft recovery (EXP L154). Mark-as-Paid undo (M10) would also belong here if it is deferred.
- **Fix:** Add backlog entries. Alternatively, mark each PRD §6.2 item explicitly as "rejected" or "deferred → PMVP item N".

### L4. The FR-19 trigger differs between docs
*Category: (2)*
- **PRD:** FR-19 (L216): "If the **invited** phone number signs up".
- **EXP:** IA (L40): "if their phone number matches an existing Guest Stub", which covers any phone-linked Stub whether invited or not.
- Neither doc covers several Stubs (created by different people) sharing the same number.
- **Fix:** Make PRD FR-19 say "a phone number linked to one or more Stubs". Add a consequence that each matching Stub is offered once, or all are offered in one prompt.

### L5. Guest Stub phone and invite states are inconsistent, and the name requirement is missing
*Category: (1)/(4)*
- EXP Guest Stub marker (L75) shows "Invite sent" / "No phone linked". EXP State (L98) says "otherwise no phone-linked indicator at all". Neither covers a Stub with a phone linked but no invite sent.
- EXP L74 requires a name (phone optional). PRD FR-17 (L210) and ADD `GuestStub` (L25) don't mention a name.
- **Fix:** Settle the three states (no phone / phone linked / invite sent) in EXP. Add "name required" to FR-17 and `name` to the ADD GuestStub entity.

### L6. Stub deletion: no surface, an extra condition in the example, and no history rule
*Category: (1)/(2)*
- EXP L100 places the cleanup option in "Group/Event member management", a surface that doesn't exist in the IA.
- The PRD FR-20 example (L225) adds a "completed" condition that the rule (L222) doesn't contain.
- Neither doc says how a deleted Stub appears in past expenses (compare the FR-7 placeholder).
- **Fix:** Name the surface (for example, the Stub's row in Event detail). Align the FR-20 example with the rule or add "completed" to the rule. Reuse the former-member placeholder for deleted Stubs.

### L7. The FR-7 confirmation copy is quoted incompletely
*Category: (4)*
- PRD L131 quotes "Your name will show as removed … can't be undone". The EXP L82 copy starts "Your account will be deleted." first.
- **Fix:** Quote the EXP copy in full, or paraphrase without quotation marks and point to EXP.

### L8. "Contributors" vs "participants"
*Category: (4)*
- PRD Glossary Event (L69), FR-6 (L125) and UJ-1 (L36), and EXP UJ-1 step 2 (L143), say "contributors". Everything else says "participants". "Contributor" also collides with "Split by Contribution".
- **Fix:** Use "participants" throughout.

### L9. The glossary's "By Contribution" shortening is unused, and "Custom Split" vs "Custom" differ
*Category: (4)*
- PRD Glossary (L73) says the label may shorten to "By Contribution". EXP (L73, L149) and `mockups/split-by-items.html` use "Split by Contribution" / "Split by contribution".
- PRD UJ-1 (L36) and EXP UJ-1 (L147) say "**Custom Split**". The EXP components (L72) and the mockup say "Custom".
- **Fix:** Glossary: the label is "Split by contribution". Journeys: "Custom".

### L10. Label casing, Transfer naming, and "completed" in product prose
*Category: (4)*
- "Mark as Paid" (PRD, EXP) vs "Mark as paid" (DES L246, L180; all mockups).
- "Transfer" (PRD) vs "transfer pair(s)" (EXP L80–81, ARCHLOG L9–10).
- "Completed" still appears in user-oriented PRD prose (§6.1 L284, SM-C1 L314, FR-20 L225) and in EXP L32 ("open + completed") and L79, even though user-facing copy is "Closed".
- **Fix:** Pick one label casing (DES's sentence case matches the voice rules). Use "Transfer" in EXP and ARCHLOG. Keep "completed" for the state name only.

### L11. One UPI ID or several
*Category: (4)*
- PRD Glossary User (L67, "one or more UPI IDs") and ADD User (L24, "UPI ID(s)") disagree with FR-2/FR-3, EXP Profile (L39) and EXP L89, which all describe a single UPI ID.
- **Fix:** Use "a UPI ID" in the glossary and addendum, or define how a primary ID is chosen for pre-fill.

### L12. The addendum's `method` field cannot be populated
*Category: (2)*
- ADD L30 `method (UPI QR | per-app deep link)`. Mark as Paid is manual (FR-23), payment happens outside the app, and Generate QR happens in person, so the app never knows which method was used.
- **Fix:** Drop the field, or rename it `last_opened_via` and mark it informational only.

### L13. The Home mockup doesn't depict the Home digest
*Category: (1) cue drift*
- `mockups/home-and-settlement.html` shows a "Your groups" list with a global net. EXP L29 and PRD FR-27 describe a curated digest that includes Events awaiting close-out. The spine wins on conflict, but this mockup is the only visual reference for Home.
- **Fix:** Annotate the mockup as a Groups-tab cue, or refresh it once M4 is settled.

### L14. Split edge cases and a UX rule that cites itself
*Category: (1)*
- EXP UJ-5 Failure (L202) says the negative guard is the "same guardrail as the Split by Items remainder rule". The EXP Item split and Tax components (L72–73) don't state that guard; only PRD FR-15/16 do.
- Neither doc covers: an item with no participants toggled; remainder absorption when the payer isn't a participant; currency precision (paise vs whole rupees, given "₹847" display and "smallest currency unit" in FR-12).
- **Fix:** Add the no-negative clause to EXP L72–73. Add FR-15 and FR-12 consequences for the unassigned item (block save) and the absent payer (remainder goes to the first or last participant), and state the precision.

### L15. Close event has no stated confirmation or reversibility
*Category: (1)*
- PRD FR-10 (L150–155) and EXP L79 and L96 don't say whether Close event asks for confirmation or whether an Event can be reopened. Closing triggers Transfer persistence (H1), so it matters.
- **Fix:** Add an FR-10 consequence ("Closing is irreversible in MVP; a confirmation states this") and the matching EXP copy.

---

## Informational: UX-only rules correctly kept out of the PRD (no action)

These behaviours appear only in EXP, which is appropriate at UX altitude:

- switching split method discards partial entry (L68)
- no draft recovery (L154)
- OTP resend cooldown (L88)
- deep-link return via the back gesture (L112)
- no swipe gestures (L114)
- modal stacks limited to one level (L42)
- empty-state copy for Groups and Events (L91–92)
- sign out (L39)
- Group detail lists its Events (L31)
- the QR is display-only (L113)
- the voice and tone vocabulary (L46–59)

None contradicts the PRD.

## Checked and consistent

These items now match across documents:

- UJ-1 to UJ-5 narrative beats, apart from M1 and M2
- FR-1 to FR-27 numbering
- every FR citation in EXP, apart from L1 and M2
- FR-24/FR-25 role-based rows (EXP L80–81)
- FR-26 creditor QR with no icons and no Mark as Paid
- FR-27's empty-state rule (EXP L93)
- FR-9 directory search with no contacts access (EXP L74)
- FR-12/15/16 auto-fill, payer-absorbs and no-negative rules (PRD; EXP L69, L72–73)
- FR-11 edits while open with no gate (EXP L97)
- FR-19 decline path (EXP L99)
- FR-20 no silent deletion (EXP L100)
- FR-7 Profile entry point (EXP L82)
- §6.2 creditor acknowledgement and device contacts (UXLOG L24, L38)
- the closed/completed convention (EXP L79)
- the ARCHLOG "persist Transfers" decision, reflected in the FR-25 note and ADD L30
- PMVP item 1 → FR-11
- PRD FR-11 note → PMVP item 1
- ADD → PMVP item 8
