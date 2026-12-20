---
title: Adversarial Review — paymentCl PRD (prd.md + addendum.md)
reviewed: 2026-12-19
target: prd-paymentCl-2026-07-05/prd.md (rev. 2026-12-13), addendum.md
method: bmad-review-adversarial-general (cynical review), with severity/location/scenario/fix added on request
---

# Adversarial Review — paymentCl PRD

**Verdict:** The PRD is marked `status: final` and says "No open questions remain." That is not true. The splitting UI is specified carefully. The ledger underneath it, meaning what a "debt" is, when it exists, and how a payment cancels it, is not specified at all. Three separate mechanisms can each record that the same rupee was paid: Mark as Paid on an open Event, Event-close Transfers, and Group Settle-up Transfers. None of them knows about the others. As written, the app will tell friends to pay each other twice. Fix the ledger model before any architecture spine is written on top of it.

**Counts:** 3 critical · 9 high · 12 medium · 3 low (27 total)

---

## CRITICAL

### C1. Event Transfers and Group Transfers double-count the same debt
- **Location:** FR-5, FR-24, FR-25 (+ Notes), addendum `Settlement.scope (Event | Group)`, UJ-4
- **Problem:** An Event nested in a Group produces Event-scoped Transfers when it closes (FR-24). The same Event's expenses also feed the Group aggregate, and Settle up turns that aggregate into Group-scoped Transfers (FR-25, "independent of any single Event's state"). Nothing says a confirmed Event Transfer reduces the Group aggregate. Nothing says a confirmed Group Transfer clears the Event-level balances. These are two parallel ledgers over the same debts.
- **Failure scenario:** Goa Dinner (inside the Group "Trip Crew") closes, and Priya pays Ary ₹847 through the Event Transfer and marks it paid. A week later Rahul taps Settle up on the Group. The Group computation still counts Goa Dinner's expenses in full and produces "Priya pays Ary ₹847" again. Priya pays twice, or she stops trusting every number in the app. It also works the other way: if she settles through the Group, the Goa Dinner close-out view still lists her as owing.
- **Fix:** Define one balance ledger. Balance = (shares owed from expenses) − (confirmed payments), with payments stored as first-class rows between two participants and *not* tied to a computation run. Event and Group views are both projections of that ledger, filtered by scope. A confirmed payment from either view reduces both. State this rule in FR-24/FR-25 as a testable consequence: "A Transfer confirmed in an Event settle-up is reflected in the Group aggregate, and the reverse."

### C2. Group "Settle up" saves a fresh, possibly conflicting Transfer set on every tap and never nets out what was already paid
- **Location:** FR-25 Notes ("Transfers are saved when computed… A Transfer already marked paid stays paid even if a later computation would pair people differently"), addendum `Settlement`
- **Problem:** The computation runs on demand, is explicitly non-deterministic, and its output is saved. So every Settle up tap can save a new set of Transfers with different pairings. The PRD protects paid Transfers from being overwritten, but it never says whether a later computation *subtracts* them. It also doesn't say what happens to the earlier unpaid set: are those rows superseded, kept, or shown together with the new ones? New expenses logged in an open Group Event after Settle up make the saved set stale, and nothing triggers a recompute or marks it stale.
- **Failure scenario:** Run 1 saves {Priya→Ary ₹500, Rahul→Divya ₹300}. Priya pays and marks hers. Rahul taps Settle up again and run 2 saves {Priya→Divya ₹300, Rahul→Ary ₹500}. If run 2 ignored Priya's payment, she now "owes" again. If it accounted for her payment, Ary's ₹500 is counted twice through Rahul. Either way, two different instruction sets now exist for the same Group, and each member may be looking at a different one. Separately, Divya logs a ₹2,000 expense after run 1, and run 1's unpaid Transfers keep showing amounts that are now wrong.
- **Fix:** (a) The computation input is ledger balance *net of confirmed payments* (see C1). (b) A recompute replaces all *unpaid* saved Transfers for that scope atomically. Only confirmed ones survive, and they survive as payments, not as instructions. (c) Saved unpaid Transfers are invalidated (shown as "out of date — recompute") whenever an expense in scope changes. (d) Use a deterministic tie-break, because the "determinism not required" note is the reason saving became necessary in the first place.

### C3. Settlement before close has nothing to attach to, and UJ-1's flow depends on it
- **Location:** FR-21 ("reached from the participant's own balance row while an Event is open"), FR-23, FR-24, UJ-1 Resolution, FR-27, addendum data model
- **Problem:** Transfers are created only when an Event closes or when Settle up runs. Yet FR-21 lets a debtor open the settlement screen and Mark as Paid while the Event is still open. In that state no Transfer row exists to set `confirmed` on. The data model has no other place to record a payment. "Own balance row" isn't even defined when the debtor owes two different payers (see H1). On top of that, UJ-1 says Ary closes the Event "once he's confident everyone's settled", but the settle-up Transfers only come into existence *at* close. The documented workflow is circular.
- **Failure scenario:** Priya marks her ₹847 paid on the open Event (UJ-2, the PRD's own core journey). Ary closes the Event and FR-24 computes Transfers from expenses only, so "Priya pays Ary ₹847" appears unpaid. If the pre-close Mark as Paid was stored somewhere, nothing says close-time computation reads it. FR-27's "Events awaiting close-out" and FR-20's "fully settled" have no defined input.
- **Fix:** Use the same ledger as C1. Mark as Paid records a payment (from, to, amount) whether or not a Transfer row exists. Close-time and Settle-up computations run on net-of-payments balances. Rewrite UJ-1's Resolution so it matches whichever model you choose: either "close first, then settle", or "settle any time, and close freezes the result."

---

## HIGH

### H1. Multi-payer Events are implied but never specified, and single-bill split payment is impossible
- **Location:** Glossary "Expense" (single payer), FR-12 ("The payer selects…"), FR-21, FR-22 ("You owe Ary ₹300"), UJ-1, addendum `Expense.payer`
- **Problem:** Each Expense has exactly one payer. The PRD never says whether different participants can log different Expenses in the same Event (cab paid by Divya, dinner paid by Ary). It also never says whether one person can log an Expense *paid by someone else*: FR-12 frames the logger as the payer, and there is no "paid by" picker. A bill paid half by card and half by cash cannot be represented. Pre-close, a participant can owe several payers, but the settlement screen and the guest page both assume a single payee and a single amount.
- **Failure scenario:** On a Goa trip Event, Ary pays dinner and Rahul pays the cab. Priya's "own balance row" mixes debts to two people with two UPI IDs, so one QR cannot pay both. The guest link shows "You owe Ary ₹300" when the guest actually owes Ary ₹180 and Rahul ₹220. Separately, Rahul paid but is offline, and Ary can't log the cab on Rahul's behalf.
- **Fix:** Say explicitly that any participant can log Expenses, and add a "Paid by" field that defaults to the logger. Pre-close, show per-payee balance rows, so the settlement screen is always one debtor → one creditor. Either support multiple payers per Expense, or say in §6.2 that it isn't supported and the workaround is two Expenses.

### H2. No authorization model for logging, editing, deleting, participants or Groups
- **Location:** FR-4 ("create and manage"), FR-9, FR-11 (passive "can be edited"), FR-12, FR-17
- **Problem:** Only two permissions are specified: closing an Event and marking paid. Nothing says who can log an Expense in an Event, who can edit one (FR-11 is in passive voice, so anyone?), who can delete one (deletion isn't an FR at all), who can add or remove Group members, who can create Events in a Group, or who can view an Event (participants only? every Group member?).
- **Failure scenario:** Any participant edits Ary's dinner Expense to move their own share onto someone else. Nobody else notices, because there's no edit history and no notifications. Or a developer implements "creator-only edit", and then UJ-1/UJ-5 break as soon as a second person needs to log a cost.
- **Fix:** Add a permission matrix (action × creator / payer / participant / Group member / Group creator) as one FR. Recommended minimum: any participant may log; only the Expense's logger or the Event creator may edit or delete; keep an edit log of who changed what and when (cheap, and it partly offsets H8).

### H3. Mark as Paid is debtor-only and has no undo, no creditor override and no dispute path
- **Location:** FR-23 + Notes, §6.2 (creditor acknowledgement out of scope), UX "No confirmation step, no undo"
- **Problem:** Only the debtor can mark a payment confirmed (or the creator, for Stubs). The creditor cannot record a cash payment they received or a payment the debtor forgot to mark. The creditor also cannot reject a false claim. With no undo, a mistaken tap stays permanent.
- **Failure scenario:** Priya hands Ary ₹847 in cash and never opens the app again. Her Transfer stays unpaid forever, and SM-C1's "fully settled" is never reached through no fault of the product. Or Rohan fat-fingers Mark as Paid on the wrong row, can't undo it, and Ary is shown as paid when he wasn't.
- **Fix:** Allow *either* party to mark paid. A creditor marking "received" is not a payment acknowledgement layer, it's a basic fact. Store who marked it. Allow undo by either party, with an audit line ("Priya marked paid 3 Dec · Ary reverted 4 Dec").

### H4. Transfers can be routed to payees who cannot be paid (Stubs, Users without UPI IDs)
- **Location:** FR-3 consequence ("can fully participate"), FR-17/FR-22, FR-24/FR-25, FR-26
- **Problem:** Minimum-transfer computation picks payees freely. A Guest Stub has no UPI ID, and a User may not have set one. Either can end up as the *creditor* in a Transfer. This happens when the Stub was a payer, which is not forbidden, or simply because the netting routed money through them. FR-21's QR and deep links then have no `pa`. FR-3 claims the gap only affects people paying them. But the engine can *create* such Transfers when another minimal pairing would have avoided them.
- **Failure scenario:** The engine outputs "Priya pays Guest-Sana ₹400; Guest-Sana pays Ary ₹400" collapsed to "Priya pays Guest-Sana ₹400". Sana has no UPI ID and no account, so Priya's Pay via UPI button opens a broken screen.
- **Fix:** Decide whether Stubs can be payers. Recommended: no, for MVP. Add an engine rule: among minimal solutions, prefer payees who have a UPI ID. Define the settlement screen state when the payee has no UPI ID: "Ask Sana for her UPI ID / pay in cash, then mark paid".

### H5. The public guest link has no security or privacy requirements
- **Location:** FR-22, UJ-3
- **Problem:** "Public, no-login settlement page via a shareable link" is the only spec. It sets no requirement for an unguessable token, expiry, revocation, scope (per Stub? per Event? per Transfer?) or rate limiting. The page shows the creditor's UPI ID (often `phone@bank`, i.e. personal data), names, amounts and Event names. Its amount also changes whenever FR-11 edits happen.
- **Failure scenario:** The link uses a sequential `/pay/1234`, and anyone can iterate it to collect names, phone-number VPAs and dinner bills. Or a WhatsApp group forward gets the link to strangers, and it can never be revoked. Or the guest pays ₹300, Ary then edits the bill, and the link now says ₹350 with no hint that it changed.
- **Fix:** Add consequences to FR-22: a link token of at least 128 bits of randomness, scoped to one (Stub, Event) pair. The creator can revoke or regenerate it. It expires when the Event closes and the Stub's balance is cleared. The page shows the amount's last-updated time. Never expose other participants' data on it.

### H6. Guest-Stub merge can be hijacked, can duplicate participants, and locks out existing Users
- **Location:** FR-18, FR-19, glossary "Guest Stub"
- **Problem:** Any creator can attach *any* phone number to a Stub. Whoever signs up with that number is offered other people's ledger history. The PRD leaves several merge cases open:
  - The same phone is on several Stubs, made by different creators. Merge all of them, or one?
  - The new User is already a participant, as a User, in an Event that also contains their Stub. After merging they appear twice, and a self-Transfer (X pays X) becomes possible.
  - A Stub has no phone number. It can never convert.
  - The person already has an account. The creator mistyped the number and created a Stub, and FR-19 fires only on *sign-up*, so they can never claim it.
  - "Prompted once" plus decline is permanent. A mis-tap means no merge, ever.
  - Indian phone numbers are recycled. A new owner of a recycled number inherits the old owner's debts.
  - After a merge, the creator's "mark on behalf" rights over that history are undefined.
- **Failure scenario:** Rahul adds Stub "Sana" with a typo'd phone that belongs to a stranger. The stranger signs up for an unrelated reason and is prompted to accept ₹1,200 of debt to people they've never met. Separately, Priya, who already has an account, was added as a Stub by mistake, and there is no path to fold that Stub into her account.
- **Fix:** Merging requires OTP-verified ownership of the number. Show the stranger *only* creator name + Event names before they accept. Merge every Stub on that number together. When the new User is already present in a shared Event, combine their shares in that Event (and drop the duplicate) instead of creating a second participant row. Add "claim this Stub" for existing Users, triggered by the creator. Keep the merge offer in Profile instead of "once".

### H7. The creator is a single point of failure for closing, on-behalf marking and Stub cleanup
- **Location:** FR-10, FR-17, FR-20, FR-23, UJ-3 ("Ary (or whoever created the stub)") vs FR-23 ("Event/Group creator"), FR-7
- **Problem:** Only the creator can close an Event, mark payments for Guest Stubs, and clean up Stubs. FR-23 and UJ-3 also disagree about *which* creator: the Event creator, the Group creator, or the Stub's creator. These can be three different people. There is no transfer of ownership, and no rule for what happens when the creator deletes their account (FR-7) or simply stops using the app.
- **Failure scenario:** Divya creates a Group Event and the Group creator Rahul added the Stub. The Stub pays Divya. FR-23 says the "Event/Group creator" marks it, so is that Divya or Rahul? Neither one is necessarily the creditor. Later Ary deletes his account, and his five open Events can now never close, so their settle-up views never exist.
- **Fix:** Make the *creditor* of a Stub's debt the one who marks it paid, since they are the person who actually knows. On creator account deletion, transfer ownership to the next participant (or Group creator). Resolve the FR-23/UJ-3 contradiction in a single sentence.

### H8. FR-11 edit-after-paid is described as a "known limitation", but it is silent data corruption, and cheap fixes exist
- **Location:** FR-11 + `[NOTE FOR PM]`, PostMvp item 1
- **Problem:** The full delta/adjustment model is deferred, which is reasonable. But the PRD also skips *every* cheap mitigation, so a confirmed payment can be silently contradicted. With the ledger in C1/C3, a payment is a fixed amount. Editing a share then changes the balance and leaves a visible residue ("you owe ₹100"), so the "delta model" falls out of the ledger for free. Without the ledger, an edit just overwrites the number, and the earlier payment is effectively lost.
- **Failure scenario:** Priya pays ₹500 and marks paid. Ary corrects the bill so her share is ₹600. Depending on implementation, she now shows "settled" while owing ₹100, or "owes ₹600" despite paying ₹500. Neither view shows that she already paid ₹500.
- **Fix:** Store payments as amounts, not as booleans on shares (C1). Then the residue appears automatically. Add a warning at edit time when an affected participant has already paid. The PostMvp item mostly disappears.

### H9. Phone-OTP sign-up and SMS invites are bigger for a solo builder than they look
- **Location:** FR-1, FR-18, §6.1
- **Problem:** Indian SMS delivery means a paid provider and per-message cost. Custom-content SMS from your own sender ID (FR-18's invite) also falls under TRAI DLT registration, which expects a registered entity and pre-approved templates. Abuse protection is needed too: OTP pumping and SMS-toll fraud will run up the bill on an open sign-up form. None of this is acknowledged.
- **Failure scenario:** The builder wires up OTP. Then invite SMS are silently blocked because there's no DLT template. Or a bot hammers the OTP endpoint over a weekend and burns the SMS budget.
- **Fix:** Use a managed phone-auth provider's built-in OTP, and rate-limit by IP and number. Replace FR-18's SMS invite with a share-sheet / WhatsApp invite link that the creator sends themselves. That removes DLT entirely. Add an NFR about OTP rate limits.

---

## MEDIUM

### M1. The money unit and rounding are unspecified
- **Location:** FR-12, FR-15, FR-16, FR-24, addendum `am`
- **Problem:** "Smallest-currency-unit" is never defined: paise or rupees? Proportional (By Contribution) splits and engine netting produce fractions, and the order of rounding is unspecified. UPI's `am` takes rupees with two decimals.
- **Failure scenario:** ₹847 ÷ 3 rounded to paise is 282.33 / 282.33 / 282.34. Rounded to rupees it is 282 / 282 / 283. Client and server choose differently, and the engine's Transfers don't sum to the balances. The result is a ₹0.01 "debt" that never clears and keeps an Event out of "fully settled" forever.
- **Fix:** Use integer paise everywhere. Every split function returns shares that sum exactly to the input. The engine operates on integer paise, and balances under ₹1 count as settled (or round to zero). Make this a testable consequence.

### M2. "Payer absorbs the remainder" breaks when the payer isn't in the split, and has no meaning for custom splits
- **Location:** FR-12, FR-15, FR-16 consequences
- **Problem:** If the payer paid for others but isn't a selected participant (a gift, or a treat for the kids), "absorbs" either creates a share for a non-participant or drops paise so the shares no longer sum to the total. In custom mode the last participant is auto-filled with the remainder, so there is no indivisible remainder to absorb. Copy-pasting both rules into FR-15/16 makes the spec contradict itself. Also, the payer may have a ₹0 subtotal under By Contribution.
- **Fix:** Rule: the remainder goes to the payer *if the payer is a participant*, otherwise to the first participant in a defined order. Drop the absorb rule from the custom-mode clauses.

### M3. By Contribution with zero subtotals is undefined
- **Location:** FR-16
- **Problem:** A participant assigned only to tax (no items) gets ₹0 of tax under By Contribution. That may be intended, but it isn't stated. If every subtotal is zero (all items unassigned, or the only item is ₹0), the split divides by zero.
- **Failure scenario:** The builder implements `share = tax × sub_i / Σsub` and crashes or produces `NaN` paise on an Expense with only a service-charge line.
- **Fix:** Consequence: participants with no items pay ₹0 under By Contribution. If Σ subtotals is 0, the By Contribution option is disabled.

### M4. Itemized Expenses never reconcile to the bill, and discounts or unassigned items are undefined
- **Location:** FR-14, FR-15, FR-16
- **Problem:** There is no bill-total field and no check that items + charges add up to what was paid. It's unspecified whether an item can be left unassigned, and who pays for it if so. Negative lines are unaddressed: discounts, coupons and Dineout offers are routine on Indian bills, and the "no negative" rule as written might block them.
- **Fix:** Optionally capture the printed total and show the mismatch before save. Require every item to be assigned before save. Support a discount line split by the same methods (or state that it's out of scope and the workaround is entering net item prices).

### M5. "Minimum number of Transfers" is NP-hard and untestable as written
- **Location:** FR-24, FR-25 + Notes
- **Problem:** Exact minimum-transfer settlement is equivalent to partitioning balances into the largest number of zero-sum subsets, which is NP-hard. The usual greedy algorithm gives at most n−1 transfers but is *not* minimal. The requirement as written is either quietly violated or forces an exponential search over a Group's full history.
- **Fix:** Restate: "at most (non-zero participants − 1) Transfers; exact minimum where n ≤ 10 (subset DP), greedy otherwise." Test with fixed fixtures where the optimum is known.

### M6. Group membership changes and ad-hoc non-members in Group Events are undefined
- **Location:** FR-4, FR-5, FR-6 ("current" members), FR-9
- **Problem:** FR-6 copies Group members into an Event once, at creation. Members added later aren't in older Events, which is fine but not stated. The PRD doesn't say whether a member with a balance can be removed from the Group. FR-9 allows non-members in a Group Event, but FR-5/FR-25 compute "per member": does a non-member's debt in a Group Event show up in the Group aggregate and the Settle up?
- **Failure scenario:** Ary adds his cousin, a non-member, to a Group Event. Group Settle up either omits the cousin, so the aggregate doesn't sum to zero and the engine produces garbage, or includes a stranger in the Group view.
- **Fix:** Group aggregate = all participants of all Group Events, with non-members listed under "Others". A member with a non-zero balance cannot be removed. Spell out the FR-6 snapshot semantics.

### M7. Expense deletion and participant removal are missing
- **Location:** §4.3, FR-9, FR-11
- **Problem:** The PRD covers editing but not deleting (for example, a duplicate logged twice by two people). It also covers adding participants but not removing them (for example, someone who didn't come). Every real event hits both in the first week.
- **Fix:** Add FR: delete an Expense (same permission as edit; blocked or warned if a share is paid). Add FR: remove an Event participant only if they have no shares.

### M8. Close is irreversible, and races with edits
- **Location:** FR-10, FR-11, FR-24
- **Problem:** The PRD never says whether a closed Event can be reopened. A creator who closes with a wrong amount has no fix, because FR-11 is open-only. The PRD also doesn't require that an edit and a close can't interleave, so close-time Transfers could be computed from a half-saved edit.
- **Fix:** Allow the creator to reopen while no Event Transfer is confirmed (or, with the C1 ledger, always: reopening just invalidates unpaid Transfers). Close must be atomic against expense writes (transaction or version check).

### M9. Real-time vs refresh is contradictory
- **Location:** UJ-1 Climax ("appears on every participant's app the moment logging finishes") vs UJ-5 Climax ("the next time they open the app"), §6.2 no push
- **Problem:** UJ-1 implies live sync, which means websockets or subscriptions and a lot more work for a solo builder. UJ-5 implies data loads on open.
- **Fix:** Pick "visible on next load or refresh" and correct UJ-1.

### M10. Account deletion with open balances or open Events is undefined
- **Location:** FR-7
- **Problem:** Deleting an account while owing ₹2,000 or being owed ₹2,000 is allowed silently. The deleted User's UPI ID may still be inside saved Transfers. Open Events they created become unclosable (H7).
- **Fix:** Block deletion, or warn loudly, while the balance is non-zero. Scrub the UPI ID from future screens. Transfer ownership of their open Events.

### M11. "Settled", "fully settled" and "awaiting close-out" are undefined, so FR-20, FR-27 and SM-C1 are untestable
- **Location:** FR-20, FR-27, SM-C1, UJ-1
- **Problem:** Stub deletion eligibility, the Home digest's "awaiting close-out" list and the counter-metric all depend on a "settled" predicate that is never defined. Is it all Transfers confirmed? All balances zero? Does it count before close?
- **Fix:** Define it in the glossary: "Settled = every participant's net balance in scope is 0 after confirmed payments." "Awaiting close-out = open Event, creator is viewer, settled = true (or N days idle)."

### M12. Viability of per-app deep links from the mobile web is assumed, not verified
- **Location:** FR-21, addendum "UPI technical mechanics"
- **Problem:** Per-app URI schemes (GPay/PhonePe/Paytm) opened from a mobile *browser* behave inconsistently. On iOS the scheme silently fails when the app isn't installed. On desktop, links do nothing. Several UPI apps have also been tightening P2P intent/QR payments with prefilled amounts to non-merchant VPAs (warnings, caps or blocks). The whole value proposition rests on this handoff, and nothing schedules a spike for it.
- **Fix:** Add an early technical spike as an explicit MVP risk: test each target app on Android and iOS browsers, with amounts below and above ₹2,000. Define fallbacks: QR is always shown, and add a "copy UPI ID + amount" button. Hide per-app icons on desktop.

---

## LOW

### L1. The Settlement data model has fields the app cannot know
- **Location:** addendum `Settlement.method`, `confirmed_by`
- **Problem:** The app never learns whether the debtor scanned the QR or tapped GPay, so `method` will always be a guess. `confirmed_by (self | creator)` can't express a creditor confirming (H3) or a merged Stub.
- **Fix:** Drop `method`. Make `confirmed_by` a participant reference and add `confirmed_at`.

### L2. Partial payments aren't supported
- **Location:** FR-21, FR-23
- **Problem:** "I'll send ₹500 now, the rest Friday" has no representation. Mark as Paid is all-or-nothing, so people will either lie or leave it unmarked.
- **Fix:** Fine to defer, but say so in §6.2. With a payment-amount ledger (C1) it's nearly free.

### L3. The document claims completeness it doesn't have, and SM-1 is fuzzy
- **Location:** frontmatter `status: final`, §8 "No open questions", SM-1
- **Problem:** Downstream agents will treat "final" as "safe to build on". SM-1's "without reverting to plain UPI + WhatsApp" has no measurement method.
- **Fix:** Reopen §8 with C1–C3 and H1–H7. For SM-1, count Events that reach settled = true without any off-app correction reported.
