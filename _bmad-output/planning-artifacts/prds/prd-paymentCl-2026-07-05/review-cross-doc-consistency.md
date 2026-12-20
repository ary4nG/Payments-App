---
title: Cross-document consistency review — PRD vs UX vs Architecture vs Post-MVP backlog
reviewed: 2026-12-20
supersedes: review of 2026-12-19
scope: prd.md + addendum.md (rev. 2026-12-20, commit 0619c3d) against EXPERIENCE.md, DESIGN.md (behavioural claims only), UX .memlog.md, PRD .memlog.md, architecture .memlog.md, PostMvp/post-mvp-features.md. Mockups noted in one line only.
method: read-only review; no documents edited
---

# Cross-document consistency review

## Verdict

The 2026-12-20 revisions fixed the core model in every spine. The Payment ledger, live Transfers, Group-only settling for Group Events, either-side marking with undo, guest links and claim codes, connection-only search, reopen and the "(left)" former member all read the same in the PRD and EXPERIENCE.md. Every FR reference in every document points at FR-1 to FR-29, and none is broken. What is left falls into three groups. A few EXP passages still describe the old flow: the guest's phone number is typed to create a Stub, and people are added by searching a "registered-user directory". Some new PRD rules have no UX surface yet: Paid by, a Stub's UPI ID, removing participants or members, OTP limits, and where Mark as received lives when Generate QR isn't there. The addendum and the architecture memlog also trail the latest decisions.

| Severity | Count |
|---|---|
| High | 2 |
| Medium | 10 |
| Low | 13 |

Location shorthand: **PRD** = `prds/prd-paymentCl-2026-07-05/prd.md`, **ADD** = `addendum.md` (same folder), **PRDLOG** = `.memlog.md` (same folder), **EXP** = `ux-designs/ux-paymentCl-2026-08-09/EXPERIENCE.md`, **DES** = `DESIGN.md` (same folder), **UXLOG** = UX `.memlog.md`, **ARCHLOG** = `architecture/architecture-paymentCl-2026-08-10/.memlog.md`, **PMVP** = `PostMvp/post-mvp-features.md`. Line numbers are as of this review.

**Mockups (one line, as instructed):** all four mockups (`home-and-settlement`, `split-by-items`, `group-detail`, `final-settle-up`) predate the ledger, permissions, privacy and medium/low revisions. Examples: pairwise member rows, a "Settled" Transfer row, debtor-only marking, no Mark as received, undo, discount or Bill total, and Home as a Groups list. Refresh them after the spines settle. EXP L46 already says the spine wins.

---

## Resolved since last review (2026-12-19)

- **H1 / H2** (no record for paying while an Event is open; Event and Group double-counting): fixed by the Payment ledger, live Transfers and Group-only settling (PRD Glossary, FR-23–25; ADD Payment; ARCHLOG override; EXP L82–83).
- **M1** UJ-5 now has three entered amounts plus one auto-filled, in both docs.
- **M2** EXP UJ-4 step 3 no longer cites FR-25.
- **M3** FR-5 now defines a per-member Group Balance, and EXP matches (the mockup still differs).
- **M4** FR-27 defines rows per scope and a 7-day, creator-only close prompt. EXP L100 matches.
- **M5** Guest Stub Transfers are marked by the registered counterparty, with the creator as fallback (but see H2 below).
- **M6** FR-28 roles table and FR-29 delete.
- **M7** FR-22 link security and lifecycle.
- **M8** A payee with no UPI ID (FR-21, EXP L92).
- **M9** New §6.3 quality floor.
- **M10** Undo by either side, plus payment history.
- **M11** Creator handover on account deletion (FR-7).
- **M12** Journey traces (§4.2, §4.4, FR-6, FR-8, FR-26).
- **M13** ADD `Settlement` replaced by `Payment` plus derived Balance and Transfer.
- **L4, L5** Phone-linked Stubs and invite states are gone. Stub name is required (Glossary, ADD).
- **L7** FR-7 points to EXP for copy.
- **L11** One UPI ID everywhere.
- **L12** ADD `method` field dropped.
- **L15** Close confirmation copy and reopen added (FR-10, EXP L81).
- **Partly resolved, carried forward:** L1 (FR citations, now L6), L2 (stale logs: frontmatter fixed; historical memlog lines left as history), L3 (backlog, now L11), L6 (Stub cleanup surface, now L4), L8/L9/L10 (terminology, now L7–L9), L14 (split rules: done in PRD, still missing in EXP, now L1).

---

## High

### H1. EXP UJ-1 still creates the guest by typing their phone number, and neither doc offers a direct "Add as guest"
*Category: old model in EXP + PRD/EXP disagreement*
- **EXP** UJ-1 step 3 (L149): "Ary opens Add participant, types their full phone number, gets 'Not on the app yet', and taps 'Add as guest'."
- **PRD** UJ-1 (L36): "Ary adds a temporary Guest Stub in their place". There is no phone number. Glossary L80 and FR-18 (L296): Stubs carry no phone number.
- **PRD FR-9** (L181, L184) and **EXP** L76 offer "Add as guest" only as the not-found result of a search or full-number lookup.
- **PRDLOG** L56 (H6): Stubs have no phone number, chosen to remove the wrong-number risk. The user specifically asked why the creator would need the guest's number at all.
- **Problem:** The main journey still has the person adding type the guest's number, and both specs reach guest creation only through a failed lookup. A builder would ask for a phone number, or at least a failed search, before a Stub can exist. That brings back the thing H6 removed, and it also tells Ary whether Karan's number is registered.
- **Fix:** In EXP UJ-1 step 3, write "types Karan's name; nobody he's connected to matches; taps **Add as guest** and enters the name". In PRD FR-9 and EXP L76, make **Add as guest** available in the add-participant sheet at all times (name only), as well as on a no-match result.

### H2. Mark as received has no reachable control in two cases the PRD requires
*Category: PRD/EXP disagreement + internal PRD contradiction*
- **Creditor with no UPI ID.** PRD FR-26 (L367): Generate QR is replaced by "Add your UPI ID to get paid", and "Mark as received stays available". It doesn't say where. EXP L39 and L91 replace the whole Creditor QR view, and EXP L79 hosts Mark as received only in that view. In EXP, a creditor with no UPI ID who is paid in cash cannot record it.
- **Creator fallback.** PRD FR-23 (L350), FR-28 (L221) and EXP L79: for a Transfer with a Guest Stub or former member, the Event or Group creator is the fallback marker. Examples are Stub ↔ Stub, or Stub ↔ former member. But PRD FR-24 (L381) and EXP L82 give "no action if the viewer is neither party", which is exactly the creator's position in those Transfers.
- **Problem:** In both cases nobody can record the payment, so the scope can never reach "Settled up". The no-UPI case is common, because UPI ID is optional.
- **Fix (PRD FR-24/26, then EXP L39, L79, L82, L91):** Give the creditor's row **Mark as received** directly, next to Generate QR or in its place when there is no UPI ID. Add a rule: "When neither party can mark (a Stub or former member on both sides), the Event or Group creator sees **Mark as paid for them** on that row." State it as an exception to the neither-party rule in FR-24.

---

## Medium

### M1. EXP still describes adding people as searching the whole user directory
*Category: old model in EXP*
- **EXP** IA Add participant (L36): "Phone-number search against the registered-user directory". UJ-5 step 3 (L198): "via phone-number search against the registered-user directory".
- **EXP** L76 and **PRD** FR-9 (L180–183) instead say: a dropdown of people you share a Group or Event with, plus an exact 10-digit lookup with a masked result. PRDLOG L57 says EXP was "synced" for this.
- **Fix (EXP):** L36: "Suggestions from people you share a Group or Event with; anyone else by full 10-digit number (one masked match); or Add as guest". L198: "picks her roommates from the suggestions (they already share a Group or Event) or enters each full number" (FR-9). Optionally make PRD UJ-5 (L65) say the same.

### M2. Both UJ-1s add a non-member guest to a Group Event without the D1 choice, and UJ-3 shows Event context for what is a Group link
*Category: journey contradicts an FR (both docs)*
- **PRD FR-9** (L185) and **PRDLOG** L61 (D1): a non-member is never added to a Group Event without joining the Group. The person adding chooses **Add them to the Group too** or **Start a separate Event**.
- **PRD** UJ-1 (L36) and **EXP** UJ-1 step 3 (L149) add Karan's Stub straight into the Group Event.
- **PRD FR-22** (L344): one link per guest per settlement place, and Group Events settle through the Group. Yet PRD FR-22 (L340) and **EXP** UJ-3 step 3 (L178) both show "You owe Ary ₹300 for Goa Dinner", which is the Group Event's name.
- **Consequence the journeys hide:** once Karan joins the Group, his Stub persists indefinitely (FR-20, L317).
- **Fix (both docs):** In UJ-1, add the beat "Karan isn't in the Group, so Ary picks **Add them to the Group too**". In UJ-3 and the FR-22 example, use the Group name ("You owe Ary ₹300 in Goa Crew"), or keep the Event name only for a standalone-Event example.

### M3. EXP has no Paid by selector
*Category: omission in EXP*
- **PRD** FR-12 (L242), FR-28 (L215) and FR-17 (L291): the person logging chooses **Paid by**, defaulting to themselves, and it can be any participant, including a Guest Stub. Each Expense has exactly one payer (L245).
- **EXP** Add expense IA rows (L34–35), split-method selector (L70) and amount field (L71) have no payer control. L71 and L74 still assume the payer is the person logging. EXP L102 mentions "whoever paid it" only for edit rights.
- **Fix (EXP):** Add a Paid by control to both Add expense surfaces (default: the person logging; any participant, Stubs included). Note that the leftover paise follow the chosen payer.

### M4. A Guest Stub's optional UPI ID is missing from EXP
*Category: memlog decision (H4, PRDLOG L52) not reflected in EXP*
- **PRD** FR-17 (L292) and Glossary (L80): anyone who can add the Stub can enter an optional UPI ID at creation or later, so others can pay the Stub through the usual link and QR. Stubs don't get the phone-number option.
- **EXP** L76: "Guest Stub creation (name required; no phone field)". There is no UPI ID field, and no way to edit it on the Stub row (L77). UXLOG L42 (payee sync) doesn't list it.
- **Fix (EXP):** L76: "name required; optional UPI ID; no phone field". L77: an **Edit UPI ID** action on the Stub row for anyone who can add the Stub.

### M5. EXP has no controls for removing participants or for leaving or removing Group members
*Category: omission in EXP*
- **PRD** FR-9 (L177), FR-4 (L144) and FR-28 (L218–219): the Event creator removes a participant who has no shares. The Group creator removes a member, or the member leaves, only at a ₹0 Group Balance.
- **EXP:** no IA row, component or state covers Remove, Leave group, or the blocked case ("Priya can't be removed while she owes ₹500").
- **Fix (EXP):** Add Remove (creator only) to participant and member rows and **Leave group** to Group detail. Add a state for each blocked case, with plain copy giving the reason and the amount.

### M6. OTP limits and the sign-up pause have no UX state, and the EXP wording conflicts with them
*Category: PRD/EXP disagreement*
- **PRD** FR-1 (L102–104): at most 3 OTPs per number per 10 minutes, plus device and network limits. A daily SMS cap pauses sign-up with "Sign-up is busy right now. Try again later."
- **EXP** L90: only the resend cooldown, plus "no silent retry limit shown as an error wall". That reads as if there were no hard limit.
- **Fix (EXP L90):** Add the limit-reached state (for example, "Too many codes requested. Try again in 10 minutes.") and the PRD's sign-up-paused copy. Reword "no … error wall" to "limits are explained in plain copy, never as a generic error".

### M7. The guest page's behaviour for a payee with no UPI ID, or one who opted in to phone payments, is undefined, and the reused copy is wrong there
*Category: PRD omission reflected in EXP*
- **PRD** FR-22 (L340, L344) shows "the same QR code and per-app deep links as FR-21" and lists the payee's name and UPI ID. It doesn't cover a payee with no UPI ID. FR-3 (L117) and §6.3 (L436) only allow the phone number on the settlement screen (FR-21). They don't say whether a public, no-login page may show it.
- **EXP** uses one Settlement module for both pages (L78). Its no-UPI state (L92) says "…then tap Mark as Paid" and may show the phone number. The guest page has no Mark as Paid (EXP L79, L180), and L78's fixed layout still lists "Mark as Paid action".
- **Fix (PRD FR-22, then EXP L78/L92):** Decide whether an opted-in phone number may appear on the guest page. Recommended: no, because anyone holding the link can see the page. Give guest-page no-UPI copy without Mark as Paid (for example, "Ary hasn't added a UPI ID. Pay another way and let Ary know."). Mark Mark as Paid in L78 as "authenticated settlement screen only".

### M8. EXP lacks several guest-link and claim-code surfaces the PRD specifies
*Category: omission in EXP*
- **PRD** FR-18 (L300–301) and FR-22 (L344–346) specify:
  - the code shown on the guest's own page;
  - one link per guest per settlement place;
  - an "Updated 20 Dec" stamp;
  - "You're all settled up" when the Balance is ₹0;
  - **Get a new link** available to any registered participant.
- **EXP:**
  - The Guest settlement page row (L40) doesn't mention the claim code, the **Use the app to keep track of this yourself** call to action (only implied by L42), the Updated stamp, or the settled state.
  - **Get a new link** appears only as a past event in L104, with no surface or control.
  - **Share link** on a Stub row (L77) doesn't say which link it shares when the Stub belongs to more than one settlement place.
- **Fix (EXP):**
  - L40: add the claim call to action and code, the Updated stamp, and a "You're all settled up" state.
  - L77: add **Get a new link**. When a Stub has more than one settlement place, have Share link ask which one, or share the link for the place being viewed.

### M9. The DPDP Act check on account deletion is recorded only in the memlog
*Category: memlog decision not reflected in the docs*
- **PRDLOG** L65 (D3): "Noted DPDP Act erasure versus legitimate retention; check before launch."
- **PRD** §8 assumptions index (L453–456), FR-7 and ADD say nothing about it.
- **Problem:** Keeping a first name and shares after an erasure request is a legal judgement. If it isn't in the PRD's open items, it won't reach architecture or launch planning.
- **Fix (PRD §8):** Add `[ASSUMPTION] FR-7: keeping a deleted user's first name and shares in others' records is permitted retention under the DPDP Act 2023. Confirm before launch.` Optionally add the same note to ADD `User`.

### M10. The addendum data model and the architecture memlog trail the latest decisions
*Category: memlog decisions not reflected in ADD and ARCHLOG*
- **ADD** `Event` (L44) is `status: open | completed`, with no close/reopen history. D2 and FR-10 (L194) require "Closed by Ary · 20 Dec · Reopened by Ary · 22 Dec".
- **ADD** `Expense` (L45) has no discount, bill_total or unaccounted fields (D4, FR-16 L277–278), and doesn't say whether FR-29 deletion is a hard delete or a soft delete.
- **ADD** `Group` and `Event` have no membership or participant join with `added_at`. FR-7 (L164) hands the creator role to the participant or member "added earliest".
- **ARCHLOG** override (L12) lists Payment fields without `undone_by` / `undone_at`. It records nothing about GuestLink and claim codes, SMS invites being removed, or the former-member erasure model. Its extraction entry (L8) still lists "SMS invite" as an external integration.
- **Fix:**
  - ADD: add an `EventStatusChange` record (or closed_by/at and reopened_by/at fields), Expense discount, bill_total and unaccounted fields, a `deleted_at` on Expense (or an explicit hard-delete rule), and membership `added_at`.
  - ARCHLOG: append one 2026-12-20 override covering Payment undo fields, GuestLink plus claim code, no SMS except OTP, and former-member erasure.

---

## Low

### L1. EXP omits split rules the PRD now states
- **PRD** FR-12 (L247–248): whole paise, with paise shown when non-zero; leftover paise go to the first participant when the payer isn't splitting. FR-15 (L269): every item must be assigned before saving. FR-16 (L276–278): By Contribution gives ₹0 to someone with no items and is unavailable when there are no subtotals; no share below ₹0 after a discount; Unaccounted can be negative.
- **EXP** L71, L74 and L75 state only "payer absorbs" and say nothing about the other rules. L207 points to a "Split by Items remainder rule" that EXP never states.
- **Fix:** Add these clauses to EXP L71, L74 and L75, citing FR-12, FR-15 and FR-16.

### L2. Smaller PRD states with no EXP treatment
- The daily lookup limit (FR-9 L182).
- One Home row per Group or standalone Event (FR-27 L123).
- What a deleted Expense leaves behind, with payers shown as owed back (FR-29 L228), and whether delete asks for confirmation. Neither doc says.
- Close or reopen rejected when it collides with an expense save (FR-10 L195).
- The Event detail IA row (EXP L33) lists "Close event" but not "Reopen event".
- **Fix:** Add a one-line state or IA note for each in EXP. Decide on delete confirmation in both docs.

### L3. Claim details are thinner in EXP, and combined-claim undo is undefined in both docs
- **PRD** FR-19 (L308): if the claiming User is already a participant, the shares are combined. EXP L42 says only "moves the Stub's history".
- Neither doc says how **Undo claim** (PRD L310, EXP L103) separates shares that were combined.
- **Fix:** Add the combine rule to EXP L42. In PRD FR-19, either record which shares came from the Stub so undo can restore them, or block undo after a combine.

### L4. Stub cleanup surface and deleted-Stub display
- **EXP** L105 still places cleanup in "Group/Event member management", which isn't in the IA, and doesn't limit it to the creator.
- **PRD** FR-20 (L316, L318) puts it on "the Stub's row in that Event", offered to the Event or Group creator.
- Neither doc says how a deleted Stub appears in that Event's past Expenses.
- **Fix:** Align EXP L105 with FR-20. Give the deleted Stub's name a display rule in both docs, for example "Karan (guest, removed)".

### L5. Former-member edge cases
- **PRD** FR-6 (L153) auto-adds "all current Group members" to new Group Events, but FR-7 (L159) says a former member can't be added to anything new. FR-6 should exclude former members.
- Neither doc shows the new creator that they now hold the role after a handover (FR-7 L164).
- **Fix:** Add the exclusion to FR-6. Add a one-line EXP note ("You're now the creator of Goa Dinner") or state that no notice is shown.

### L6. FR citation gaps (none broken)
- **EXP** L36 cites FR-18 (guest link and claim code), which isn't needed for adding someone, and lacks FR-4 for adding from Group detail.
- **EXP** L83 lacks FR-26 and FR-21, though Group rows use Generate QR and Pay via UPI.
- **EXP** L33 lacks FR-25, FR-28 and FR-29.
- **Fix:** Adjust the citations.

### L7. Terminology: participant and split labels
- **EXP** UJ-1 step 2 (L148) says "Event contributors". PRD switched to "participants" (PRDLOG L60), and "contributor" collides with Split by Contribution.
- **EXP** UJ-1 step 6 (L152) says "**Custom Split**". PRD UJ-1 (L36) and EXP L74 say "Custom".
- **PRD** Glossary (L79) and FR-16 (L272–276) say "By Contribution". EXP L75 and L154 say "Split by Contribution".
- **Fix:** Use "participants" and "Custom" in EXP, and pick one label for the contribution split.

### L8. Terminology: settle-up and lifecycle naming
- "Final settle-up view" is the old close-only name: EXP L46 and DES L131, L241 and L245. The view is now "Settle-up view", provisional or final.
- "Transfer pairs" or "transfer pairs": EXP L82, L83 and L190. PRD says "Transfers".
- "Completed" appears in user-oriented text: EXP L32 ("open + completed"), the EXP state name L99, and PRD §6.1 L403.
- "Invalid/expired" link (EXP L110) implies time expiry. FR-22 has none; links are only replaced, claimed or deleted.
- **Fix:** Rename these in EXP and DES. Use "Closed" in user-facing text and "invalid" (not "expired") for links.

### L9. Terminology: action labels and guest-link naming
- "Mark as Paid" (capital P) sits beside "Mark as received" (lower-case r) in PRD and EXP. DES L180 and L246 and PRD §6.1 (L410) say "mark as paid". The PRD also adds "Mark as paid for them" in H2's fix.
- The guest link is called "private guest link" (PRD Glossary), "guest link" (FR-18/19), "settlement link" (EXP L176), and "Share link" / "Guest settlement page" (EXP L77 and L40).
- **EXP** L77 shows guest actions "for members"; PRD FR-18 (L300) says "registered participant or member".
- **Fix:** Use one casing for both labels (sentence case matches DES voice). Use "guest link" for the URL and "guest page" for the page. Say "registered participants and members" in EXP L77.

### L10. EXP UJ-3 doesn't name the guest and has no claim beat
- **PRD** UJ-3 (L49) names Karan. **EXP** UJ-3 (L176–180) says "his friend".
- Neither journey shows the claim path the user asked for ("Let the guests claim their stub through the link they were sent").
- **Fix:** Name Karan in EXP. Add an optional final beat to both: "Karan taps **Use the app to keep track of this yourself**…" (FR-19).

### L11. Backlog gaps
- **PMVP** doesn't list Group deletion (PRD FR-4 L144: "cannot be deleted in MVP"), a desktop layout (EXP L136), or draft recovery for expenses (EXP L159).
- **PRD** §6.2 lists partial payments, multiple payers and two-step confirmation (L421–427) without pointing to PMVP item 11.
- **Fix:** Add these to PMVP item 11, and add "see PMVP item 11" to the three §6.2 bullets.

### L12. Stale historical lines in the UX memlog (informational)
- **UXLOG** L24 (directory autocomplete), L28 (PRD has only UJ-1–4), and L37–38 (no marking on the creditor side) are superseded by L41–43.
- They are history and later entries override them, so no edit is needed. Read UXLOG from the bottom.
- **Fix:** None, or tag the superseded lines "(superseded 2026-12-20)".

### L13. PRD housekeeping
- §8 (L451) says "The medium and low findings are still to be worked through". Commit 0619c3d and PRDLOG L60–65 resolved them.
- FR-27 has two "Consequences (testable):" headings (L122 and L125).
- The Glossary entry for Event (L74) and §6.1 (L403) describe open → completed with no reopen (D2).
- **Fix:** Update the §8 status line, merge the duplicate heading, and add "and can be reopened by its creator" to the Glossary and §6.1.

---

## Checked and consistent

- The ledger model: Payment, Balance calculated as defined, live Transfers with a deterministic tie-break, and Settled computed automatically (PRD Glossary and FR-23–25; ADD L47–49; ARCHLOG override; EXP L82–83, L101, L108).
- Group Events settle only through the Group, with "Settled through {Group}" shown (FR-24 L383; EXP L33).
- Either-side marking, undo and payment history (FR-23; EXP L37, L79, L108). No "debtor-only" or "no undo" text remains in EXP.
- Close only locks expenses, paying works before or after close, and reopen comes with status history and the close confirmation copy (FR-10; EXP L81, L98–99).
- Permissions: logging, edit or delete by logger, payer or creator, the "Edited by" label, and any registered participant adding people (FR-28; EXP L36, L102).
- The non-member choice on a Group Event (FR-9 L185; EXP L36). Only the journeys miss it (M2).
- The no-UPI payee screen, the phone opt-in on the authenticated settlement screen, the creditor nudge on Home, and the one-UPI-ID hint in Profile (FR-3, FR-21, FR-27; EXP L41, L91–92).
- Settlement module fallbacks: Copy UPI ID, Copy amount, Save QR image, no icons on desktop, and failing apps hidden (FR-21; EXP L78).
- Guest link security and the invalid-link copy (FR-22 L343, L346; EXP L110). There are no SMS invites and no phone fields for Stubs anywhere except EXP UJ-1 (H1).
- The claim flow by link or code, the "Is this you?" prompt, the visible claim notice, and undo by the creator (FR-19; EXP L42, L103).
- The former member shown as "{first name} (left)", the delete-account copy, and the open-balances warning (FR-7; EXP L84, L106; ADD L40).
- Discount, Bill total and the Unaccounted line (FR-16; EXP L75).
- UJ-2, UJ-4 and UJ-5 beats match across docs, apart from M1.
- FR references: every citation in PRD, ADD, EXP, DES, PMVP and ARCHLOG is in the range FR-1 to FR-29. PRD → PMVP items 1, 9 and 10, and ADD → PMVP item 8, all resolve.
