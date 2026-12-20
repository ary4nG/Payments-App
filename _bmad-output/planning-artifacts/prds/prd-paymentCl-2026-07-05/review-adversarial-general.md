---
title: Adversarial Review — paymentCl PRD (prd.md + addendum.md), second pass
reviewed: 2026-12-20
target: prd-paymentCl-2026-07-05/prd.md (rev. 2026-12-20), addendum.md
supersedes: the 2026-12-19 adversarial review (3 critical, 9 high, 12 medium, 3 low)
method: bmad-review-adversarial-general (cynical review), with severity/location/scenario/fix added on request
---

# Adversarial Review — paymentCl PRD (second pass)

**Verdict:** The ledger is now the right shape: Payments are the only record, Balances are derived, Transfers are computed live, and Group Events settle only through the Group. Those choices kill the old double-count. But the *write path* into that ledger was never designed. A Payment can only be created by tapping a Transfer that exists nowhere on the server and changes whenever anything else changes, and both sides are invited to tap it. Around that, the revisions added new ways for people to exit the ledger while their Balance can still move: leaving a Group, Stub deletion, account deletion, reopen-any-time and claim/undo-claim. They also added a claim mechanism that anyone holding the code can use. Fix the two critical items before the architecture spine. The highs can be fixed by editing the PRD, without redesign.

**Counts:** 2 critical · 6 high · 8 medium · 7 low (23 total)

---

## CRITICAL

### C1. A Payment can only be recorded against a live, never-saved Transfer, so money paid from a list that has since changed can't be recorded correctly
- **Location:** Glossary "Payment" / "Transfer", FR-23 ("records a Payment of that Transfer's amount"), FR-25 Notes (Transfers never saved, recalculated on every view), FR-22 (guest amount "always current"), §6.2 (partial payments out of scope), UJ-2/UJ-3
- **Problem:** The only way to create a Payment is to mark a Transfer, and a Transfer is a recomputed suggestion that exists only on the screen where it was rendered. The UPI deep link carries the amount and payee from the moment the screen was opened. Mark as Paid happens later, after the user switches to the UPI app and comes back, often hours later because there are no notifications. By then any expense edit, new expense, delete, reopen, unrelated Payment or undo can change the amount, or reroute the debtor to a different creditor, because the deterministic tie-break can pick a different minimal solution for the new Balances. The PRD doesn't say whether the server records the amount the user actually paid or the amount the Transfer shows *now*. There is also no way to record a payment that matches no current Transfer.
- **Failure scenario:** Priya opens the Group settle-up, sees "Priya pays Ary ₹847", and taps GPay. Mobile Chrome discards the backgrounded tab, which is routine when switching apps on low-RAM Android phones. Meanwhile Divya logs a ₹2,000 villa expense. Priya returns, the page reloads, and the list now reads "Priya pays Divya ₹600 · Priya pays Ary ₹347". There is no ₹847 row to Ary. If she marks the ₹347 row, the ledger is short ₹500 and the app asks her for money she already sent. If she marks both, it records ₹947 she never paid. Ary has the same problem when marking the guest's ₹300 cash: Karan's Transfer has been rerouted to Divya, so Ary's view has no row to mark as received.
- **Fix:** Separate "what to pay" from "what was paid". (a) Mark as Paid / Mark as received records the (from, to, amount) the user saw and paid. The client sends it, and the server accepts it as long as both people are in the scope. (b) Add **Record a payment** in the payment history: pick the other person and an amount, prefilled from the last Transfer between them. With a Payment ledger this costs almost nothing, and it also makes "partial payments" a non-issue. (c) Add a testable consequence: "A payment made from a settle-up screen can always be recorded for the amount and payee shown on that screen, even if the list has since changed."

### C2. Both sides marking the same Transfer records two Payments, and FR-26's in-person flow does this by default
- **Location:** FR-23 ("One tap from either side is enough"), FR-26 (creditor QR view has Mark as received), FR-28 "Mark a Transfer as paid", UJ-1 Climax (data appears on next open; no live sync), §6.3
- **Problem:** Either side can create a Payment, and both sides have the button on screen at the same moment. The PRD has no idempotency rule, no "already marked" check, and no live refresh. When the second mark arrives, its Transfer is stale, and per C1 the server can't tell which Transfer it refers to.
- **Failure scenario:** At the restaurant Ary opens **Generate QR** for ₹847 and Priya scans it and pays. Priya taps Mark as Paid on her phone. Ary's QR screen, opened before her mark, still shows the Transfer, and he taps Mark as received. Two Payments of ₹847 are recorded. Priya's Balance goes to +₹847, and the Group settle-up now says "Ary pays Priya ₹847". Undo exists, but only someone who opens the payment history and understands it will use it. Everyone else sees a debt that isn't real, or pays it.
- **Fix:** Before saving, the server checks for a Payment with the same pair and amount marked in the last 24 hours and not undone. If one exists, it returns "Priya already marked ₹847 paid 2 min ago" with **That's the same payment** (no new row) or **Record another payment**. Add this as a testable consequence of FR-23. It works together with C1's client-sent (from, to, amount).

---

## HIGH

### H1. The Balance formula subtracts the person's own share twice, so as written Balances don't sum to zero
- **Location:** Glossary "Balance", addendum "Balance (derived)", memlog ledger decision
- **Problem:** "what they paid for others − their own shares + Payments made − Payments received." Read literally, "paid for others" already excludes the payer's own share, and the formula then subtracts that share again. This is the one equation the whole ledger rests on. Test writers and the architecture spine will copy it as written.
- **Failure scenario:** Ary pays ₹1,000 split four ways. Literal formula: Ary = 750 − 250 = +500. Each of the other three = 0 − 250 = −250. The total is −250, not 0. The engine cannot bring every Balance to ₹0, so "Settled up" is unreachable and the Transfers are wrong by the payer's share.
- **Fix:** Use "**total amount they paid on Expenses** − their own shares + Payments made − Payments received". Add a consequence: "Balances in a scope always sum to exactly ₹0 (in paise)." Make this an invariant test that runs after every write.

### H2. The ₹0 exit gates (leave Group, Stub deletion, account deletion) are checked once, but Balances stay editable forever
- **Location:** FR-4 / FR-28 (leave or remove only at ₹0), FR-20 (Stub deletion when Balance is ₹0), FR-7 (deletion), FR-10 (reopen "at any time"), FR-11, FR-29, FR-23 (undo by either side, no time limit), FR-28 "See a Group: its members"
- **Problem:** Each exit is allowed when the person's Balance is ₹0 *at that moment*. Afterwards, reopen-any-time plus edit/delete, or an undo of an old Payment, can move that Balance again. The PRD never says what happens to someone whose Balance moves after they have left:
  - A member who left can't see the Group (FR-28), so they can't open its settle-up or pay.
  - They are still a participant of the Group's Events, so they *can* see those Events, which link to "Settled through {Group}", a page they can't open.
  - A deleted Stub's link "stops working once … deleted" (FR-22), yet the Stub still has shares in Expenses. Hard-deleting those shares would break each Expense's sum. Soft-deleting them leaves a hidden participant whose Balance can become non-zero.
- **Failure scenario:** Rahul leaves Goa Crew at ₹0 in January. In March, Ary reopens "Goa Trip" (allowed any time) and corrects the cab fare Rahul shared. The Group settle-up now permanently shows "Rahul pays Ary ₹120". Rahul can't see it, can't pay it, and the Group can never show "Settled up" (SM-C1). Ary's only way out is to Mark as received money he never got. The same applies to a cleaned-up Stub when its standalone Event is reopened and edited.
- **Fix:** (a) Keep people who left as **left** members. They keep read access to their own Balance and their own rows in the Group settle-up, and Home shows them any non-zero Balance. (b) Stub "deletion" only hides the Stub. A hidden Stub whose Balance becomes non-zero reappears automatically and gets a working link again. (c) Reopen, edit, delete and undo show a warning when they would change the Balance of a left member, a hidden Stub or a former member ("This changes Rahul's balance; he left the Group").

### H3. Anyone with the claim code can claim a Stub, and every participant is shown the code, so money owed to the Stub can be redirected
- **Location:** FR-18 ("Every registered participant or member who can see the Stub can see and copy its code. The code also appears on the guest's own link page."), FR-19, FR-22 (guest link is shared, and forwarded, on WhatsApp)
- **Problem:** The only proof that the claimant is the real guest is possession of the code or link. By design, every co-participant has the code, and anyone the link was forwarded to has it too. The "Is this you?" prompt is answered by the person claiming. The visible notice ("Karan (guest) is now Karan's account") uses the claimant's own display name, which they choose freely. After a claim, the Stub's credit and any Transfers *to* it pay out to the **claimant's** UPI ID.
- **Failure scenario:** Karan's Stub paid the ₹3,000 villa deposit, so the Group owes Karan ₹2,400. The guest link was posted in the trip's WhatsApp group. A roommate of one member taps "Use the app to keep track of this yourself", signs up with display name "Karan", and confirms. Priya's settle-up now says "Pay Karan ₹800" with the impostor's UPI ID in the QR. She pays, and real money goes to the wrong person. The notice looks legitimate, and undo comes only after someone notices.
- **Fix:** (a) Show the claim code only to the Stub's creator, plus on the guest's own page. Remove "every participant can see it". (b) A claim takes effect only after approval by the Stub's creator, or by any registered member when the creator is gone: "An account (•••• 4321) wants to become Karan. Approve?" The masked number lets the approver recognise the real Karan. (c) The public notice includes the claimant's masked number.

### H4. Undoing a claim is required, but there is nothing to undo once shares have been combined, and any creator can trigger it
- **Location:** FR-19 ("shares are combined into one participant"; "The Event or Group creator can undo a wrong claim"), addendum `GuestStub.claimed_by_user` ("reversible by the creator")
- **Problem:** If the claim rewrites rows, meaning the Stub's shares are merged into the User's shares on the same Expense or line item and Stub↔User Payments become self-payments, the pre-claim state can't be reconstructed. After the claim, the merged account keeps logging, paying and being marked, and the PRD doesn't say which of those post-claim records belong to the restored Stub. A Stub can also span several Events and Groups with different creators. "The Event or Group creator" therefore lets any one of them reverse the claim everywhere, including in Groups that creator is not part of.
- **Failure scenario:** Priya already has an account and is in Goa Crew. She claims "Priya (guest)", who was added to two standalone Events by Rahul and to Goa Crew by Ary. Her pizza shares get combined on three line items, and a "guest Priya → Priya" Payment becomes a self-payment and is dropped. A week later Rahul taps Undo claim on one of his Events. The system has to split combined line-item shares it no longer knows how to split, decide whether her new ₹500 Payment belongs to the Stub or to her, and it also reverses the claim in Goa Crew, which Rahul isn't in.
- **Fix:** Store a claim as an identity mapping (stub → user), not as rewritten rows. Balances and participant lists resolve the mapping when they are computed: "combined" is a view, so the PRD's "no one appears twice" still holds. Payments between the two identities are ignored while the mapping exists. Undo deletes the mapping, and records created after the claim stay with the account. Limit undo to the claimant or the Stub's creator, within 30 days. Put this in FR-19 and the addendum.

### H5. D1's "Start a separate Event" can't split the shared bill it exists for, and UJ-1 skips the choice entirely
- **Location:** FR-9 last consequence (D1), UJ-1 (Ary adds a Guest Stub for Karan inside a Group Event), FR-16 (By Contribution, Bill total), §6.2 (no netting across standalone Events)
- **Problem:** The case D1 targets is a non-member at a Group occasion, sharing the same bill as Group members. "Start a separate Event" creates a standalone Event, but an Expense lives in exactly one Event. An itemized bill with shared items, By Contribution tax and a Bill total check therefore can't be split across the two Events. The person logging has to work out the guest's share, including proportional tax, by hand, log it as a Split by People Expense in the new Event, and log the rest with an edited total in the Group Event. The Bill total check then fails in both. The separate Event's Balances don't net with the Group (§6.2), so the payer can end up paying a member in one place while that member pays them in the other. Meanwhile UJ-1, the primary journey, adds Karan's Stub to a Group Event with no mention of the D1 choice. The journey contradicts the FR.
- **Failure scenario:** Ary logs UJ-1's dinner. Karan is not a Group member. Ary picks "Start a separate Event" because he doesn't want Karan in the Group permanently. He now has to split one ₹4,200 bill with a shared pizza and service charge across two Events by hand, which is exactly the arithmetic the app promises to do. He gives up, or picks "Add them to the Group too" and lives with M4.
- **Fix:** Recommended: drop "Start a separate Event" from MVP. Keep only **Add them to the Group too**, with plain consequences ("They'll see this Group's history; they can leave once their balance is ₹0"). Rewrite UJ-1 to show that step. If the separate-Event option stays, state that it is for *unrelated* costs only and that the two Events' Balances never net. Then add the "split one bill across two Events" problem to §6.2 as a known gap.

### H6. A solo builder's MVP has roughly doubled in this revision, and there is no cut line or build order
- **Location:** §6.1, FR-1 (bot check, per-device limits, spending cap), FR-7 (former members, creator succession), FR-9 (connection-scoped search, lookup quota, D1 fork), FR-10 (reopen + status history + concurrency rule), FR-16 (discounts, Bill total, Unaccounted line), FR-18/19 (link + code + claim + combine + undo), FR-22 (per-scope tokens, regen), FR-23 (undo + history), FR-25 (exact minimum up to 10 plus deterministic tie-break), FR-3 (phone opt-in), SM-1 (8-week window)
- **Problem:** Each fix to the previous review was reasonable on its own. Together they make a much larger product, and the PRD still presents it as one undivided MVP measured by an 8-week usage metric. The riskiest items for one person, claim merge and undo (H4), reopen interacting with exit gates (H2), D1's fork (H5) and former-member succession, are also the least needed for SM-1. A dinner crew can run four real expenses without any of them.
- **Failure scenario:** Months go into claim/merge edge cases and account deletion before a single real Group has settled a dinner. SM-1's window starts late, or the build stalls with the core loop unfinished.
- **Fix:** Add a build order to §6.1. **Slice 1:** OTP sign-in, Groups and Events, Split by People, the Payment ledger and engine, settle-up, the settlement screen, mark/undo/record with the C1 and C2 fixes, and a read-and-pay-only guest link. Start SM-1 here. **Slice 2:** Split by Items (By Contribution, discount, Bill total) and the Home digest. **Slice 3:** claim via link or code, account deletion and succession, reopen history, phone opt-in. Defer claim *undo* past MVP if H4's mapping model isn't adopted.

---

## MEDIUM

### M1. Former members and abandoned Stubs leave Balances that can never be settled honestly, and there is no write-off
- **Location:** FR-7 (deletion allowed with a non-zero Balance), FR-20, FR-23, Glossary "Settled", SM-C1, FR-4 (leave only at ₹0)
- **Problem:** A former member who is owed money has no UPI ID, phone number or login, but the engine still routes Transfers to them, possibly from people who never dealt with them directly. A Stub who never pays is in the same position. The only way to clear either is for the counterparty to mark a payment that never happened. Until then the Group never shows "Settled up", and anyone whose Balance depends on that person can't leave.
- **Failure scenario:** Divya deletes her account while owed ₹1,200. The engine routes "Rahul pays Divya (left) ₹1,200". Rahul has no way to pay her and can't leave the Group. Eventually someone marks it paid falsely, and the payment history now records money that never moved.
- **Fix:** Add **Forgive / write off** as a third kind of Payment ("Ary wrote off ₹300 owed by Karan"). It is shown differently in the history and can be undone like any Payment. Allow it against Stubs and former members.

### M2. The engine still routes payments to people the debtor can't pay or doesn't know
- **Location:** FR-25 Notes (any minimal solution plus a tie-break), FR-21 no-UPI state, FR-22, UJ-3, previous review H4 fix (preference rule not adopted)
- **Problem:** Among minimal solutions the tie-break is only required to be deterministic. Nothing makes it prefer payees who have a UPI ID, avoid Stub→Stub Transfers (which neither side can mark, see M8), or keep a one-off guest paying the person who invited them. Group netting can send Karan, who came to one dinner, to pay a Group member who wasn't at that dinner.
- **Failure scenario:** Karan's guest link says "You owe Divya ₹300". He has never met Divya, who wasn't at the dinner. Or a Group settle-up shows "Sana (guest) pays Meera (guest) ₹400". Neither has an account, so nobody can mark it.
- **Fix:** Make the tie-break a scoring rule, applied only among minimal solutions: no Stub→Stub or former-member pairs if avoidable, then prefer payees with a UPI ID, then prefer pairs who share an Expense. State the order in FR-25's note.

### M3. Deleting an Expense leaves no trace, which contradicts FR-28's "every change is visible"
- **Location:** FR-28 preamble, FR-29 ("disappears from the Event for every participant"), FR-11 (last-edit label only)
- **Problem:** Edits leave an "Edited by" label, but deletes leave nothing. Balances shift, and a Payment that was correct now shows the payer as "owed back", with no record of why.
- **Failure scenario:** Rahul deletes a ₹1,500 grocery Expense he logged twice, but deletes the wrong copy, one Priya had already paid toward. Priya now shows as owed ₹375 back, the Expense is gone, and nobody can see what happened.
- **Fix:** Deleted Expenses leave a one-line tombstone in the Event ("Rahul deleted 'Groceries ₹1,500' · 20 Dec") visible to all participants. Keep the data, since it is a soft delete anyway, and allow restore by the same people while the Event is open.

### M4. "Add them to the Group too" gives a one-off guest the Group's entire history and every future Event, and any member can do it
- **Location:** FR-9 (D1), FR-4 ("Any member can add members"), FR-6 (all members auto-added to new Group Events), FR-28 ("See an Event: … all Group members"), FR-20 (a Group-member Stub persists indefinitely)
- **Problem:** Joining a Group gives read access to every past Event, Expense and per-person note. FR-6 also adds the newcomer to every future Group Event by default. The person adding decides alone, and D1 pushes them to that option because the alternative doesn't work (H5).
- **Failure scenario:** Rahul's colleague joins one dinner. Rahul picks "Add them to the Group too", and the colleague can now read two years of the friend group's trips, amounts and notes. Months later they are still being auto-added to new Events. A Stub added this way can't be cleaned up until the Group creator removes it.
- **Fix:** Show what joining exposes in the D1 choice. Make sure the Group creator can remove ₹0 members, which already holds, and that removed Stubs then become deletion-eligible. Consider "history visible from join date" as a later option. At minimum, FR-6's auto-add should let the Event creator deselect people at creation.

### M5. The participant-removal rule lets the person who paid be removed
- **Location:** FR-9 ("only if that person has no share in any of the Event's expenses"), FR-12 (the payer need not be a participant), FR-28
- **Problem:** "No share" is the wrong test. A payer who isn't in the split, such as someone who treated the kids or paid for others only, has no share but a large positive Balance. So does someone whose shares were deleted after they paid. Removing that person orphans their Expenses and Payments.
- **Failure scenario:** Ary pays ₹900 for the kids' meals and isn't in the split. The Event creator removes Ary as someone "who didn't come". His ₹900 credit and the Expense he paid for now reference a non-participant.
- **Fix:** The creator can remove a participant only if they have no share, are not Paid by on any Expense, and have no Payments in the scope. In practice that means they are absent from the Event's records.

### M6. The ₹0 floor on discounts breaks the "shares add up exactly" rule
- **Location:** FR-16 (a discount is a negative charge split three ways; "A participant's share can never go below ₹0"), FR-12 (shares sum exactly), FR-16 Unaccounted line (can be negative)
- **Problem:** If a person's share of an even or custom discount, or of a negative Unaccounted line, is larger than their item subtotal, clamping it at ₹0 means the discount isn't fully applied. The shares then no longer add up to the amount paid. The PRD doesn't say whether to redistribute the excess, block saving, or let the payer absorb it.
- **Failure scenario:** A ₹300 flat coupon is split evenly among three people. Divya only had a ₹60 drink, so her share is clamped at ₹0 instead of −₹40. The shares total ₹40 more than Ary actually paid, and the Group's Balances no longer sum to ₹0 (H1's invariant fails).
- **Fix:** Pick a rule. Recommended: when an even or custom split of a negative line would push someone below ₹0, block saving with "Divya's discount is more than her items. Split the discount By Contribution instead." By Contribution never goes negative.

### M7. The phone-number opt-in can be extracted by any co-participant and leaks through forwarded guest links
- **Location:** FR-3 ("shown only to people who owe them money"), FR-21, FR-22 ("the same … as FR-21"), FR-28 (any participant logs any Expense with any Paid by)
- **Problem:** Being someone who "owes them money" costs nothing to arrange. Any participant can log a ₹1 Expense paid by the target and split to themselves, then open the settlement screen. The guest page is public and gets forwarded, and if the payee has opted in, FR-22 inherits FR-21's phone display.
- **Failure scenario:** A loosely connected Group member logs "Chai ₹10, Paid by Meera", owes her ₹10, reads her phone number, and deletes the Expense. Or Karan forwards his guest link to a stranger, who now sees Meera's phone number.
- **Fix:** Never show the phone fallback on the public guest page; show "Ask {name} how to pay" instead. On the settlement screen, show the phone number only when the debt is at least a small threshold and the Expenses behind it are older than an hour. Simpler alternative: drop the opt-in from MVP; the "Pay another way" text already covers it.

### M8. Mark and undo authority is undefined for Transfers where neither side, or only a creator, can act
- **Location:** FR-23 ("the registered person on the other side … with the Event or Group creator as a fallback"), FR-28 "Undo a Payment: either side of it", FR-7
- **Problem:** "Fallback" isn't defined. Is it used only when no registered person is on the other side, or can the creator always act? For a Group Transfer, the PRD doesn't say which creator it means. Undo is "either side", which leaves no one able to undo a Payment between a Stub and a former member, or between two Stubs. A creator who marked a Payment as the fallback can't undo it, because they aren't a side of it.
- **Failure scenario:** The Group creator marks "Sana (guest) pays Meera (guest) ₹400" as the fallback, by mistake. No rule lets anyone undo it.
- **Fix:** One rule in FR-28: "Whoever may mark a Payment may undo it. For a Payment with no registered person on either side, that is the creator of the scope: the standalone Event's creator, or the Group's creator."

---

## LOW

### L1. Frontmatter says `status: final` while §8 says medium and low findings are still open
- **Location:** frontmatter, §8
- **Fix:** Use `status: revised (validation in progress)` until the medium and low items close.

### L2. The addendum data model lags this revision
- **Location:** addendum "Data model sketch"
- **Problem:** It has no Event status history (FR-10), no membership state for people who left (H2), no claim provenance (H4), no charges, discount, Bill total or Unaccounted fields on Expense (FR-16), and no deleted-Expense tombstone (M3).
- **Fix:** Add these fields so the architecture spine doesn't rediscover them.

### L3. "First name" is never collected, and "(left)" names can collide
- **Location:** FR-2 (display name only), FR-7, addendum `User`
- **Problem:** There is no first-name field, so "{first name} (left)" depends on guessing from a free-text display name ("Dr Priya S."). Two former Priyas, or a live Priya next to "Priya (left)", look identical.
- **Fix:** Keep the display name as it was and append "(left)". Disambiguate with an initial when names collide in a scope. Also put the retention statement in the privacy notice (DPDP, already noted in memlog).

### L4. Creator succession has unhandled edge cases
- **Location:** FR-7 last consequence, FR-28
- **Problem:** The PRD doesn't say what happens when the Group creator is the one deleting. Order matters, because their Group Events hand off to "the Group's creator". It also doesn't say what happens to a standalone Event whose only other participants are Stubs or former members, which leaves it with no creator. Nobody could then close or reopen it, or act as the fallback marker.
- **Fix:** Pass the Group role first, then the Group Events. If no registered participant remains, the Event becomes read-only and closed.

### L5. The guest page contradicts itself and the Transfer model
- **Location:** FR-22 ("Nothing about other participants appears" vs. listing "who owes them"; "Priya owes you ₹300 · marked paid 20 Dec")
- **Problem:** A paid Transfer "simply stops appearing", so the page can't show a marked-paid Transfer row. Separately, payer and debtor names are other participants' information.
- **Fix:** Build the owed-guest view from current Transfers plus the guest's Payments from history. Reword the restriction to "No other participant's amounts, contact details or unrelated Expenses."

### L6. One claim code per Stub vs. one link per scope
- **Location:** FR-18 ("Get a new link replaces both the link and the code"), FR-22 (one link per scope), addendum `GuestStub.claim_code`, `GuestLink`
- **Problem:** A Stub that appears in a Group and in a standalone Event has two links but one code. Regenerating one link changes the code shown on the other link's page. The claim prompt also names only one context ("in Goa Crew").
- **Fix:** Regenerating replaces only that scope's link. Rotate the code separately, from the Stub's own row. The claim prompt lists every scope the claim will move.

### L7. Reopen-any-time makes "final" meaningless
- **Location:** FR-24 ("final once it's closed"), FR-10
- **Problem:** A list that can reopen and change at any time isn't final. The label invites people to treat a closed Event as settled history.
- **Fix:** Label it "Closed" rather than "final". The H2 warnings cover the real risk.

---

## Resolved from previous review

- **C1** Event vs Group double-count: resolved. Group Events have no settle-up of their own, and there is one Payment ledger.
- **C2** Saved, conflicting Transfer sets: resolved. Transfers are never saved and use a deterministic tie-break. (The write path it left open is new finding C1.)
- **C3** Settlement before close had no record: resolved. Payments can be marked whether the Event is open or closed, and close only locks.
- **H1** Multi-payer: resolved. Paid by field, one payer per Expense, two-Expense workaround stated.
- **H2** Authorization model: resolved by FR-28, with remaining gaps in new M5 and M8.
- **H3** Debtor-only marking, no undo: resolved. Either side marks, either side undoes, payment history added.
- **H4** Unpayable payees: partly resolved. A no-UPI screen and Stub UPI IDs were added. The engine preference rule was not, see M2.
- **H5** Guest link security: resolved. Random token, no indexing, per-scope link, regeneration, updated date.
- **H6** Phone-based Stub merge hijack: resolved as specified (no phone, claim by link or code, combining, non-permanent decline). The replacement has new holes, see H3 and H4.
- **H7** Creator single point of failure: resolved. The creditor marks, the role passes on, and the FR-23/UJ-3 contradiction is gone.
- **H8** Edit-after-paid corruption: resolved by the ledger. The edit-time warning is deferred, which is acceptable.
- **H9** OTP/SMS scope: resolved. SMS invites dropped, rate limits and spending cap added, DLT assumption indexed.
- **M1–M5, M7–M12:** resolved (integer paise, leftover rule, By Contribution with zero subtotals, Bill total and discount, "fewest" defined, FR-29 delete and FR-9 removal, reopen and race rule, next-open sync, deletion behaviour, Settled and awaiting close-out defined, deep-link spike with fallbacks).
- **M6** Non-members in Group Events: resolved by D1, which introduced new H5 and M4.
- **L1** Settlement fields: resolved. The entity was replaced by Payment, and `method` was dropped.
- **L2** Partial payments: resolved by stating them out of scope. C1's fix makes them nearly free anyway.
- **L3** False completeness: partly resolved. §8 is honest, but the frontmatter still says final (L1).
