# Validation Report — Social Finance / UPI Settlement App PRD

- **PRD:** `_bmad-output/planning-artifacts/prds/prd-paymentCl-2026-07-05/prd.md`
- **Rubric:** `.claude/skills/bmad-prd/assets/prd-validation-checklist.md`
- **Run at:** 2026-12-19T18:05:01+05:30
- **Grade:** Poor

## Overall verdict

The thesis is sharp, scope honesty is very good, and the 2026-12-13 revision closed the earlier arithmetic gaps (auto-filled remainder, payer absorbs leftover paise, negative-remainder block). The settlement ledger is now the weak point. The core journey (UJ-2) has a debtor Mark as Paid on an open Event, but a Settlement is defined only as paying a Transfer, and Transfers exist only after close or Group Settle up. Event-level and Group-level Transfers also cover the same debts with no reconciliation rule. Those two gaps decide whether balances are ever correct. On top of that, the public guest link and phone-number autocomplete need privacy and security limits written in.

All three reviewers independently found the same main problem: the PRD has no single payment record. The adversarial review goes further: as written, the app will tell friends to pay each other twice. It also flags a missing permission model (who can log, edit or delete expenses), Transfers routed to payees with no UPI ID, guest-stub merge hijacking, the creator as a single point of failure, and the cost of SMS OTP and invites for a solo builder (DLT registration). The cross-document check confirms that the 2026-12-13 revision synced UJ-5, FR-26, FR-27 and the settle-up rows correctly. Its remaining mismatches are mostly rules the UX already implies (link expiry, no undo) but the PRD doesn't state. One fix resolves most findings: record payments as their own rows (from, to, amount), compute every balance as shares minus payments, and treat Transfers as disposable suggestions.

## Dimension verdicts

- Decision-readiness — adequate
- Substance over theater — strong
- Strategic coherence — strong
- Done-ness clarity — thin
- Scope honesty — strong
- Downstream usability — adequate
- Shape fit — adequate

## Findings by severity

### Critical (4)

**[Done-ness clarity]** — Settlement on an open Event has no defined object or ledger effect (§ UJ-1, UJ-2, Glossary, FR-21/23/24, addendum)  
UJ-2 settles before any Transfer exists, yet Settlement is defined only against Transfers. UJ-1 has Ary close once everyone has paid, while FR-24 has people pay from the view that closing produces: opposite orderings. A wrong guess means double-collected or vanished debts.  
Fix: Define one model: Mark as Paid records a payment (from, to, amount); balances are always shares minus payments; Transfers are computed from net balances. Fix UJ-1 to match, and add the consequence that a debt paid before close does not reappear at close.

**[Adversarial review]** — C1. Event Transfers and Group Transfers double-count the same debt (§ FR-5, FR-24, FR-25)  
Priya pays Ary ₹847 through Goa Dinner's close-out. A week later the Group Settle up counts Goa Dinner in full and asks her for ₹847 again.  
Fix: One ledger: balance = shares − confirmed payments. Event and Group views are both filtered projections of it.

**[Adversarial review]** — C2. Group Settle up saves a new, possibly conflicting set on every tap (§ FR-25 note, addendum)  
Run 2 can pair people differently from run 1, and both sets persist. New expenses make saved Transfers stale with no signal.  
Fix: Recompute from net-of-payments balances, atomically replace unpaid Transfers, mark stale sets as out of date, and use a deterministic tie-break.

**[Adversarial review]** — C3. Settlement before close has nothing to attach to (§ FR-21, FR-23, FR-24, UJ-1)  
Priya marks paid on the open Event, and close-time computation then shows 'Priya pays Ary ₹847' as unpaid. UJ-1's 'close once settled' is circular.  
Fix: Mark as Paid records a payment whether or not a Transfer exists. Rewrite UJ-1 to match.

### High (15)

**[Decision-readiness]** — Core thesis rests on an untagged platform assumption (§ §1, FR-21, addendum UPI mechanics)  
'One-tap path into their own UPI app' assumes per-app P2P links with a pre-filled amount open and complete from mobile Chrome and Safari. It is not tagged or spiked, and no fallback is given for a debtor whose QR is on the same phone.  
Fix: Tag it as an [ASSUMPTION] on FR-21, add a fallback (copy UPI ID + amount, save QR), and run a 1-day spike before building the settlement screen.

**[Done-ness clarity]** — Event and Group Transfers cover the same debts with no reconciliation rule (§ FR-24, FR-25 + note)  
The PRD doesn't say whether paying one reduces the other, whether a later Settle up tap replaces earlier unpaid Group Transfers, or what happens to saved Transfers when a new Expense is logged. Users could pay the same amount twice.  
Fix: Use one shared payment record for both views. A recompute replaces unpaid Transfers and keeps paid ones as payments.

**[Done-ness clarity]** — Public guest link has no security or lifetime limits (§ FR-22, UJ-3)  
It exposes the creditor's UPI ID (often their phone number), names and amounts. The PRD doesn't require an unguessable token, expiry or revocation. EXPERIENCE.md already designs an 'expired link' state that no PRD rule triggers.  
Fix: Require an unguessable token and minimal data on the page. The link stops working once paid, merged or deleted, and the creator can regenerate it.

**[Done-ness clarity]** — Phone-number autocomplete enables user enumeration (§ FR-9)  
Prefix autocomplete over the registered-user directory lets any User learn who is registered.  
Fix: Match only a complete 10-digit number, show the name with a masked number, and never show members' numbers to others.

**[Adversarial review]** — H1. Multi-payer Events are implied but never specified (§ Glossary Expense, FR-12, FR-21/22)  
Ary pays dinner and Rahul pays the cab. Priya owes two people with two UPI IDs, so one QR can't pay both.  
Fix: Add a 'Paid by' field and per-payee balance rows, so the settlement screen is always one debtor to one creditor.

**[Adversarial review]** — H2. No permission model (§ FR-4, FR-9, FR-11, FR-12, FR-17)  
Any participant edits the dinner Expense to move their share onto someone else, and nobody notices.  
Fix: Add a permission matrix as one FR, plus a cheap edit log.

**[Adversarial review]** — H3. Mark as Paid is debtor-only, with no undo and no creditor override (§ FR-23, §6.2)  
Priya pays cash and never opens the app again, so the debt stays unpaid forever.  
Fix: Let either party mark paid, store who marked it, and allow undo with an audit line.

**[Adversarial review]** — H4. Transfers can be routed to payees who can't be paid (§ FR-3, FR-24/25)  
The engine routes Priya to pay Guest Sana, who has no UPI ID, and the settlement screen breaks.  
Fix: Stubs can't be payers in MVP, prefer payees with a UPI ID, and define a no-UPI state.

**[Adversarial review]** — H5. Guest link has no security or privacy requirements (§ FR-22)  
Sequential URLs can be enumerated, a forwarded link can't be revoked, and the amount changes silently after edits.  
Fix: Use a token with at least 128 bits of randomness, scoped to one (Stub, Event), revocable and expiring. Show when the amount was last updated.

**[Adversarial review]** — H6. Guest-Stub merge can be hijacked and can duplicate participants (§ FR-18, FR-19)  
A typo'd phone number lets a stranger be offered ₹1,200 of someone else's debt. An existing User can't claim a Stub of themselves.  
Fix: Require OTP-verified ownership, merge all Stubs on that number, add 'claim this Stub', and keep the offer in Profile.

**[Adversarial review]** — H7. The creator is a single point of failure (§ FR-10, FR-20, FR-23, UJ-3, FR-7)  
FR-23 and UJ-3 disagree on which creator. If a creator deletes their account, their open Events can never close.  
Fix: The creditor marks a Stub's debt paid, and ownership transfers when the creator deletes their account.

**[Adversarial review]** — H8. Edit-after-paid is silent data corruption, and cheap fixes exist (§ FR-11, PostMvp 1)  
Priya paid ₹500, the bill is corrected to ₹600, and she shows either 'settled' or 'owes ₹600'.  
Fix: Store payments as amounts, so the residue appears automatically. Warn at edit time.

**[Adversarial review]** — H9. Phone OTP and SMS invites are bigger for a solo builder than they look (§ FR-1, FR-18)  
Invite SMS need TRAI DLT registration, and bots can drain the SMS budget.  
Fix: Use a managed phone-auth provider with rate limits, and replace SMS invites with a share-sheet or WhatsApp link.

**[Cross-document consistency]** — H1. Payments while an Event is open have no Transfer to attach to (§ PRD FR-21/23/25 note, UJ-1 · EXP UJ-2)  
The same ledger gap seen from both docs.  
Fix: Keep a separate Payment record, and compute balances net of confirmed payments.

**[Cross-document consistency]** — H2. Event and Group settle-up can double-count the same debt (§ PRD FR-5/24/25 · addendum (no scope_id))  
Fix: One shared payment ledger, and void unpaid Transfers on recompute.

### Medium (33)

**[Decision-readiness]** — §8 claims nothing is open while load-bearing questions remain (§ §8)  
Saying zero open items tells downstream readers not to look.  
Fix: Re-open §8 with the ledger, Event-vs-Group reconciliation and guest-link lifetime questions.

**[Done-ness clarity]** — A payee with no UPI ID is unhandled on the debtor side (§ FR-3, FR-21, FR-24, FR-26)  
Guest Stubs, and Users who haven't set a UPI ID, can end up as creditors, which leaves a QR with no payee.  
Fix: Settlement screen: show 'Ask {name} to add a UPI ID' and keep Mark as Paid available. Decide whether a Stub can be a payer.

**[Done-ness clarity]** — Who may log, edit and mark paid is unstated (§ FR-10/11/12/23)  
FR-11 is passive ('can be edited'), so any participant could quietly reduce their own share.  
Fix: Add one permission line per FR.

**[Done-ness clarity]** — The remainder rule breaks when the payer isn't a participant (§ FR-12/15/16)  
There is no payer share to absorb the remainder into.  
Fix: Send the remainder to the first participant instead, and state that amounts are stored in integer paise.

**[Done-ness clarity]** — Group membership changes are undefined (§ FR-4/5/6/20)  
Removing members, leaving, joining open Events, and deleting a Group are all unspecified.  
Fix: Add consequences to FR-4.

**[Done-ness clarity]** — Mark as Paid is irreversible without the PRD saying so (§ FR-23)  
The UX says 'no undo'. The PRD is silent.  
Fix: Either state it as a deliberate limitation, or allow undo while the Event is open.

**[Downstream usability]** — 'Settlement' means the act in the Glossary but the record in the addendum (§ Glossary vs addendum)  
Architecture will name tables and APIs from one or the other.  
Fix: Rename the addendum entity Transfer, add a Payment entity, and keep Settlement as the user-facing act only.

**[Shape fit]** — Over length for the stakes, with the wrong things taking the space (§ §0, §2.2, §8)  
The revision log and UI-level steps duplicate the memlog and EXPERIENCE.md.  
Fix: Move the §8 changelog to .memlog.md, trim journeys to product-level beats, and add a short §6.3 'Privacy & trust'.

**[Adversarial review]** — M1. The money unit and rounding are unspecified (§ FR-12/15/16/24)  
Fix: Use integer paise everywhere, and make split functions sum exactly to the input.

**[Adversarial review]** — M2. Payer-absorbs-remainder breaks when the payer isn't in the split (§ FR-12/15/16)  
Fix: Send the remainder to the first participant, and drop the absorb rule from custom mode.

**[Adversarial review]** — M3. By Contribution with zero subtotals is undefined (§ FR-16)  
Can divide by zero.  
Fix: Participants with no items pay ₹0. Disable the option when the subtotal sum is 0.

**[Adversarial review]** — M4. Itemized Expenses never reconcile to the bill (§ FR-14/15/16)  
Fix: Optionally capture the printed total, require every item to be assigned, and decide on discounts.

**[Adversarial review]** — M5. 'Minimum number of Transfers' is NP-hard as written (§ FR-24/25)  
Fix: At most n−1 Transfers: exact for n ≤ 10, greedy otherwise.

**[Adversarial review]** — M6. Group membership changes and non-members in Group Events are undefined (§ FR-4/5/6/9)  
Fix: List non-members under 'Others', and block removal of a member with a balance.

**[Adversarial review]** — M7. Expense deletion and participant removal are missing (§ §4.3)  
Fix: Add FRs for both.

**[Adversarial review]** — M8. Close is irreversible and races with edits (§ FR-10/11/24)  
Fix: Allow reopening, and make close atomic against writes.

**[Adversarial review]** — M9. Real-time vs refresh is contradictory (§ UJ-1 vs UJ-5)  
Fix: Say 'visible on next load', and fix UJ-1.

**[Adversarial review]** — M10. Account deletion with open balances is undefined (§ FR-7)  
Fix: Block or warn while the balance is non-zero, and transfer ownership.

**[Adversarial review]** — M11. 'Settled', 'fully settled' and 'awaiting close-out' are undefined (§ FR-20, FR-27, SM-C1)  
Fix: Define them in the Glossary.

**[Adversarial review]** — M12. Deep-link viability is assumed, not verified (§ FR-21)  
Fix: Add a spike and fallbacks, and hide app icons on desktop.

**[Cross-document consistency]** — M1. UJ-5's custom-amount step contradicts FR-12 (in both docs) (§ PRD UJ-5 · EXP UJ-5)  
Fix: She enters three amounts and the fourth auto-fills.

**[Cross-document consistency]** — M2. EXP UJ-4 step 3 wrongly cites FR-25 (§ EXP UJ-4)  
Fix: Cite FR-5 instead; FR-25 belongs only in step 5.

**[Cross-document consistency]** — M3. 'Net balance per member' means different things across docs (§ PRD FR-5 · EXP IA · mockup)  
Fix: Pick one meaning and state it.

**[Cross-document consistency]** — M4. The PRD narrows the Home digest rule, and neither doc defines it (§ PRD FR-27 · EXP IA)  
Fix: Add FR-27 consequences for row types and the close-out rule.

**[Cross-document consistency]** — M5. Who confirms a Guest Stub's payment is inconsistent (§ PRD FR-23 vs UJ-3)  
Fix: Name exactly one role.

**[Cross-document consistency]** — M6. Permissions are underspecified and differ between docs (§ PRD FR-4/9/11/12)  
Fix: Add a permissions consequence block.

**[Cross-document consistency]** — M7. The UX implies guest-link expiry that the PRD doesn't state (§ PRD FR-22 · EXP state table)  
Fix: Add lifecycle consequences and a Share link control.

**[Cross-document consistency]** — M8. Paying a creditor with no UPI ID is undefined (§ PRD FR-21/22/26)  
Fix: Define the no-UPI state.

**[Cross-document consistency]** — M9. NFRs live only in the UX (§ EXP a11y/responsive · UX log)  
Fix: Add a short §6.3 'Quality floor'.

**[Cross-document consistency]** — M10. Mark as Paid undo is stated only in UX and architecture (§ PRD FR-23)  
Fix: State the rule in the PRD.

**[Cross-document consistency]** — M11. Account deletion with open obligations is undefined (§ PRD FR-7)  
Fix: Block deletion, or define a handover.

**[Cross-document consistency]** — M12. Broken or stale journey traces (§ PRD §4.4, FR-26, §4.2)  
Fix: §4.4 → UJ-5, and add the missing traces.

**[Cross-document consistency]** — M13. The addendum's Settlement entity conflates the act and the instruction (§ addendum)  
Fix: Split it into Transfer and Payment entities.

### Low (10)

**[Strategic coherence]** — SM-1 has no time window or revert definition (§ §7 SM-1)  
'4 consecutive real shared expenses' has no window, and 'reverting' is undefined.  
Fix: Add 'within 8 weeks of first use' and define a revert as any expense split or settled outside the app.

**[Done-ness clarity]** — 'Events awaiting close-out' is undefined (§ FR-27)  
Fix: Define it in FR-27.

**[Done-ness clarity]** — FR-2 'personal info' is unbounded (§ FR-2)  
Fix: Display name required; UPI ID optional; nothing else collected.

**[Scope honesty]** — No [ASSUMPTION] tags despite the §0 convention (§ §0, §8)  
Untagged premises: deep-link reliability, friends settling honestly, and SMS cost.  
Fix: Tag 2–3 premises inline and list them in §8.

**[Downstream usability]** — §4.4 realizes the wrong journey (§ §4.4, FR-12)  
UJ-1 is Split by Items, and nothing traces to UJ-5.  
Fix: Change §4.4 to 'Realizes UJ-5'.

**[Downstream usability]** — FR-26 claims UJ-1, which never shows Generate QR (§ FR-26)  
Fix: Add a Generate QR beat to UJ-1, or drop the trace.

**[Adversarial review]** — L1. The Settlement model has fields the app can't know (§ addendum)  
Fix: Drop method, and make confirmed_by a participant reference with confirmed_at.

**[Adversarial review]** — L2. Partial payments aren't supported (§ FR-21/23)  
Fix: Defer explicitly in §6.2.

**[Adversarial review]** — L3. The document claims completeness it doesn't have (§ frontmatter, §8, SM-1)  
Fix: Reopen §8.

**[Cross-document consistency]** — L1–L15. Minor reference, naming and state gaps (§ various)  
EXP IA is missing FR refs and a Creditor QR row; stale frontmatter; the backlog misses deferred items; the FR-19 trigger wording; Stub phone states and 'name required'; Stub deletion surface; partial FR-7 copy quote; contributors/participants; 'By Contribution' label; label casing; one vs several UPI IDs; the addendum 'method' field; the Home mockup; split edge cases; close confirmation.  
Fix: See the review file for each fix.

## Mechanical notes

- FR-1–FR-27 are unique with no gaps. FR-26 and FR-27 are out of section order on purpose, and §8 explains why. All FR cross-references resolve.
- 'Contributors' (UJ-1, FR-6, Glossary) and 'participants' are used interchangeably; use 'participants' throughout.
- 'UPI ID' is singular in FR-3/21 but 'one or more UPI IDs' in the Glossary and addendum; pick one, or define a primary ID.
- UJ-3's protagonist is unnamed, and UJ-4 lacks the persona/entry/path structure the other journeys use.
- UJ-5 has Divya enter 2 of 4 amounts before auto-fill, but FR-12 requires all but the last (3 of 4). The same error is in EXPERIENCE.md.
- UJ-1 says the Event appears 'the moment logging finishes', while UJ-5 says 'next time they open the app'. Without push notifications, the second is correct.

## Reviewer files

- `review-rubric.md`
- `review-adversarial-general.md`
- `review-cross-doc-consistency.md`
