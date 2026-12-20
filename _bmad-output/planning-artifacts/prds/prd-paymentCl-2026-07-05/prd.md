---
title: Social Finance / UPI Settlement App — PRD
status: final
created: 2026-07-05
updated: 2026-12-20
---

# PRD: Social Finance / UPI Settlement App
*Working title — confirm.*

## 0. Document Purpose

This PRD scopes the MVP of a web-based, UPI-native social expense app for India. It's written for the builder (Ary) and whoever picks up UX/architecture next. Structure: Glossary-anchored vocabulary, features grouped with FRs nested and globally numbered, assumptions tagged inline (`[ASSUMPTION]`) and indexed in §8. Builds on the prior brainstorming session (`brainstorm-output.md`) — this PRD supersedes that document's feature list where the two differ (notably: Events/Groups structure, OCR deferral, web-only scope). Revised 2026-12-13 to reflect decisions made during UX design (`ux-paymentCl-2026-08-09/EXPERIENCE.md`) and early architecture (`architecture-paymentCl-2026-08-10`) so the three documents agree; see §8.

## 1. Vision

Expense-sharing apps like Splitwise are excellent at *tracking* shared expenses, but settlement happens outside the app — in a separate payment app, with a manually typed amount, to a manually found UPI ID. That handoff is where the friction lives, right at the moment people are most motivated to settle.

This product closes that gap. It's a web app where a group of friends can log a shared expense — itemized or as a simple split — and every participant sees exactly what they owe, with a one-tap path into their own UPI app to pay it. The app never touches money; it calculates, tracks, and hands off to UPI. Groups make it easy to do this repeatedly with the same people (frequent trip/dinner crews); Events are where any given shared expense actually gets logged, split, and closed out.

## 2. Target User

### 2.1 Jobs To Be Done

- *When I've just paid a big shared bill, I want to collect my share without chasing anyone, so I can stop mentally carrying the burden of being the person who paid.* (the payer)
- *When I'm splitting bills with a group, I want to track and pay in one place without app-switching, so settling feels effortless.* (any participant)
- *When a shared expense is done, I want the minimum number of transfers needed to settle everyone, not a tangle of individual payments.* (everyone)
- *When I owe someone money, I want to pay the exact pre-calculated amount with no manual entry, so it's one tap.* (the debtor)
- *When I don't have the app, I still want to be able to pay my share via a QR code or link, so I don't need to install anything to settle a small bill.* (the guest)

### 2.2 Key User Journeys

- **UJ-1. Ary logs a restaurant bill, split by items, inside a group.**
  - **Persona + context:** Ary just paid the full bill for a group dinner with his regular friend group.
  - **Entry state:** Authenticated, on the web app, on his phone's browser.
  - **Path:** Opens the Events tab → creates a new Event → attaches his existing Group (all regular members auto-added as contributors) → one friend present has no account, so Ary adds a temporary Guest Stub in their place → chooses **Split by Items** → manually enters each line item from the bill → for the pizza, assigns multiple people and picks **Custom Split** (uneven slices eaten) → for tax/extra charges, picks **Split by Contribution** (proportional to what each person ordered) → finishes logging.
  - **Climax:** The Event appears on every participant's app the moment logging finishes — each person can immediately see their exact owed amount.
  - **Resolution:** Once all the bills are in, Ary closes the Event so no further expenses can be added. Only Ary, as creator, can do this. Because the Event belongs to a Group, nobody settles it on its own: everyone pays through the Group's settle-up, before or after the close (see UJ-2).
  - **Edge case:** The friend without an account is represented by a Guest Stub for the whole flow; someone still has to settle their share on their behalf later (see UJ-3).

- **UJ-2. Priya settles her share of the dinner.**
  - **Persona + context:** Priya was at the dinner and has the app.
  - **Entry state:** Authenticated, opens the app herself (no push notification in MVP — she has to check).
  - **Path:** Home shows she owes money in the Group → opens the Group's settle-up → sees "Priya pays Ary ₹847". That is her whole balance with the Group; here the dinner is its only expense. → taps **Pay via UPI** → the settlement screen shows a scannable UPI QR code and separate icons for GPay/PhonePe/Paytm etc. → taps the GPay icon → deep-linked into GPay with Ary's UPI ID, the amount, and a note pre-filled → pays → returns to the app.
  - **Climax:** She taps **"Mark as Paid"** herself, which records a Payment of ₹847 from her to Ary. It's manual because the app never processes or can verify the payment.
  - **Resolution:** Her Transfer disappears from the Group's settle-up, and Ary sees the balances update. Once every balance in the Group reaches ₹0, the Group shows "Settled up".

- **UJ-3. The guest without the app settles via a shared link.**
  - **Persona + context:** The friend Ary added as a Guest Stub during UJ-1.
  - **Entry state:** No account, no app installed.
  - **Path:** Ary shares a QR code or link with them outside the app (WhatsApp/SMS) → they open it on their own phone → same settlement screen as UJ-2 (QR + per-app deep-link icons), no login required.
  - **Climax:** They pay via whichever UPI app they already have.
  - **Resolution:** Since they have no account, Ary (or whoever created the stub) manually marks their share as paid on their behalf, back in the app.

- **UJ-4. Rahul checks his overall tab with a friend group.** Rahul, part of a recurring dinner/trip friend group, opens that Group and sees one aggregate net number — what he owes or is owed across every Event ever logged with that group, not just the most recent one. If he wants to actually settle rather than just check, he taps **Settle up**, which shows the fewest Transfers (who pays whom) needed to bring every Group balance to ₹0. It is worked out from current balances at that moment, so payments already made are accounted for.

- **UJ-5. Divya logs a cab ride, split by people, standalone.**
  - **Persona + context:** Divya paid for a cab home with three roommates — a one-off, not worth wrapping in a Group.
  - **Entry state:** Authenticated; all three roommates already have accounts.
  - **Path:** Opens the Events tab → creates a standalone Event (no Group) → adds the three roommates by phone-number search → chooses **Split by People** → enters the ₹640 total and sees the even split → switches to custom amounts because one roommate was dropped off first → enters amounts for two people; the last person's amount auto-fills as the remainder → adds a note "dropped off first" on the shorter fare → finishes logging.
  - **Climax:** Each roommate sees a flat per-person amount (plus Divya's note, where relevant) the next time they open the app.
  - **Resolution:** She leaves the Event open; nothing forces a casual Event to be closed.
  - **Edge case:** If her custom amounts exceed the total, so that the remainder would be negative, the app blocks saving.

## 3. Glossary

- **User** — A person with an account, linked to one or more UPI IDs.
- **Group** — A persistent, named collection of members (Users and/or Guest Stubs) representing people who share expenses repeatedly (e.g. a friend circle). Exists independently of any Event. Shows an aggregate running net balance across all Events ever logged within it. A Group is the place where its Events are settled: all paying for Events inside a Group happens through the Group's settle-up.
- **Event** — The primary unit for logging a shared expense (or set of expenses). Can be standalone or created inside a Group, in which case all Group members are auto-added as contributors. Has a lifecycle: open (expenses can be added) → completed (no more expenses can be added), and can only be completed by its creator. Completing an Event only locks it. It doesn't settle anyone and isn't needed for settling. "Completed" is the internal state name; user-facing copy calls the action **Close event** and the state **Closed**.
- **Expense** — A single logged cost within an Event: amount, payer, participants, split method, status.
- **Split by People** — Logging method: list Event participants, then split a total amount evenly or via custom per-person amounts (with optional per-person notes).
- **Split by Items** — Logging method: manually enter each line item, assign participants per item (evenly or custom), then split tax/charges evenly, by Contribution, or custom.
- **Split by Contribution** — Splitting tax/charges proportionally to what each participant's own items cost. The on-screen label may shorten this to "By Contribution".
- **Guest Stub** — A temporary participant profile standing in for someone without a User account. Can have a phone number linked and an SMS invite sent. Persists only while it has an uncleared balance or belongs to a Group; otherwise eligible for deletion. Converts into a real account if the invited person signs up.
- **Payment** — A record that money moved: "Priya paid Ary ₹847", with who marked it and when. Created by Mark as Paid. Payments are the only record of settling. They are never deleted or rewritten when expenses change or the Transfer list is recalculated.
- **Balance** — What a participant is owed (positive) or owes (negative) in a scope (a standalone Event, or a Group with all its Events). It is calculated, never stored: what they paid for others − their own shares + Payments they made − Payments they received.
- **Settled** — Every balance in the scope is ₹0. Calculated automatically and shown as "Settled up". Nobody marks it.
- **Transfer** — One "X pays Y ₹N" suggestion produced by the Net Settlement Engine from current Balances. Transfers are worked out fresh each time a settle-up view opens and are never saved. Once paid, a Transfer simply stops appearing. A participant may appear in more than one Transfer (e.g. owing two different people).
- **Settlement** — The act of a debtor paying a Transfer via UPI and marking it paid in-app, which records a Payment.
- **Net Settlement Engine** — Computes the fewest Transfers needed to bring every Balance in a scope to ₹0, for a standalone Event or for a Group.
- **Home digest** — The default landing surface: a curated summary of what needs the User's attention (open balances, Events awaiting close-out). Not an exhaustive list.
- **UPI Deep Link** — A link/QR that opens a specific UPI app (or a chooser) with payee, amount, and note pre-filled, so the user only needs to authenticate and confirm.

## 4. Features

### 4.1 Account Creation & UPI Setup
**Description:** How a new person gets into the app and, separately, how the app learns their UPI ID so others can pay them. Foundational to every other feature below. Realizes UJ-1 (as a precondition), UJ-2.

**Functional Requirements:**

#### FR-1: Sign up via phone OTP
A new User creates an account using only their phone number and an OTP — no password, no email required.

#### FR-2: First-run profile setup
On first sign-in, the User sets up personal info. UPI ID is an optional field at this stage.

#### FR-3: Deferred UPI ID setup
A User can add or edit their UPI ID at any point after sign-up. Until a UPI ID is set, the app shows a message that UPI-dependent features (i.e. being paid via deep link/QR) are unavailable to them.

**Consequences (testable):**
- A User with no UPI ID set can still fully participate in Groups/Events (be added, owe money, pay others) — the gap only affects others trying to pay *them*.

#### FR-27: Home digest
Because there are no push notifications (§6.2), the app's default landing surface summarizes what needs the User's attention: balances they owe, balances owed to them, and Events they created that are awaiting close-out. Realizes UJ-2.

**Consequences (testable):**
- "Awaiting close-out" means an open Event the User created with no new expenses for 7 days. Home suggests closing it ("Goa Dinner: no new expenses for 7 days. Close it?"). The app never closes it automatically.
- When nothing needs attention, Home states this plainly rather than showing an error or a celebratory empty state.
- The Groups and Events tabs remain the exhaustive lists; Home is a summary only.

---

### 4.2 Groups
**Description:** Persistent collections of people who transact together repeatedly. Groups exist independently of Events — creating an Event never requires a Group. Realizes UJ-4.

**Functional Requirements:**

#### FR-4: Create and manage a Group
A User can create a Group and add members (existing Users and/or Guest Stubs).

**Consequences (testable):**
- A Group can exist with zero Events logged against it.
- Adding a Guest Stub to a Group is a valid, first-class membership (not just an Event-scoped participant).

#### FR-5: Group aggregate balance
A User can view a Group's running net balance per member, aggregated across every Event ever logged within that Group. Realizes UJ-4.

**Consequences (testable):**
- A member's Group Balance covers every Event in the Group, open or closed, plus every Payment recorded in the Group. Balances from different Events cancel out against each other.

#### FR-6: Attach a Group to an Event
When creating an Event inside a Group, all current Group members are automatically added as Event contributors.

#### FR-7: Historical data survives account deletion
If a User deletes their account, past Groups/Events/Expenses they were part of are not deleted or altered — they remain visible to remaining participants, with the deleted User shown as a removed/former-member placeholder.

**Consequences (testable):**
- A User can delete their account from Profile. A confirmation step states the consequence in full ("Your name will show as removed in past Groups and Events others can still see — this can't be undone") before deletion can proceed.

---

### 4.3 Events
**Description:** The unit where an actual expense gets logged, split, and eventually closed. Realizes UJ-1.

**Functional Requirements:**

#### FR-8: Create an Event
A User can create an Event, either standalone or nested inside an existing Group. Realizes UJ-1.

#### FR-9: Ad-hoc participants
The Event creator can add participants to an Event beyond (or instead of) a Group's members — existing Users or new Guest Stubs.

**Consequences (testable):**
- Existing Users are found by typing a phone number, which searches the app's own registered-user directory (autocomplete). The app does not access device contacts.
- When no match is found, the creator can add the person as a Guest Stub (FR-17) from the same flow.

#### FR-10: Close an Event
Only the Event's creator can close it (internal state: completed). Once closed, no further expenses can be added. Closing is separate from settling: people can pay before or after close (FR-23), and closing changes no Balance. Closing is optional, and an Event may stay open indefinitely.

**Consequences (testable):**
- A non-creator attempting to close the Event is rejected.
- Once completed, expense-logging UI for that Event is disabled.
- An Event is never closed automatically, including when its Balances reach ₹0. A zero balance may be temporary (e.g. mid-trip). The creator is prompted via Home instead (FR-27).

#### FR-11: Edit a logged Expense
Any already-logged Expense within an open (not-yet-completed) Event can be edited or corrected, regardless of whether participants have already viewed or acted on it.

**Consequences (testable):**
- Editing after someone has paid never rewrites their Payment. The difference shows up automatically in Balances. Example: Priya paid ₹300. If her share is corrected to ₹400, she now owes ₹100 more. If it's corrected to ₹250, she is owed ₹50 back.

**Notes:** `[NOTE FOR PM]` Remaining limitation: an edit shows no warning and keeps no history, so a participant may not notice why their Balance changed. A warning and an edit history are deferred; see `/PostMvp/post-mvp-features.md` item 1.

---

### 4.4 Expense Logging — Split by People
**Description:** The simpler logging mode: no itemization, just an amount split across selected participants. Realizes UJ-1.

**Functional Requirements:**

#### FR-12: Log an expense split by people
The payer selects Event participants, then either splits a total amount evenly across them or enters a custom amount per person, with the running total updating live as amounts are entered.

**Consequences (testable):**
- When entering custom amounts, the payer only manually enters amounts for all but the last participant; the last participant's amount is auto-computed as the remainder, so entered amounts always sum exactly to the total (no manual-mismatch state is reachable).
- If an even split does not divide the total evenly (e.g. ₹847 ÷ 3), the leftover smallest-currency-unit remainder is absorbed by the payer, not distributed across participants.
- If the entered amounts exceed the total, so that the auto-computed remainder would be negative, saving is blocked. A negative share is never shown or saved.

#### FR-13: Per-person notes
The payer can optionally attach a note to each participant's amount, shown to that participant alongside what they owe.

---

### 4.5 Expense Logging — Split by Items
**Description:** Itemized logging for bills where different people consumed different things. Realizes UJ-1. `[NON-GOAL for MVP]` Automatic item extraction via OCR is out of scope — see §6.2. Manual entry is the only method for MVP.

**Functional Requirements:**

#### FR-14: Manually log line items
The payer manually enters each line item from a bill (name + amount).

#### FR-15: Assign and split each item
For each item, the payer assigns one or more participants and splits that item's cost among them, evenly or via custom amounts.

**Consequences (testable):**
- Custom per-item splits follow the same auto-fill-last-participant, payer-absorbs-remainder and no-negative-remainder rules as FR-12.

#### FR-16: Split tax and additional charges
The payer splits tax/additional charges across participants using one of: evenly, by Contribution (proportional to each participant's item subtotal), or custom amounts.

**Consequences (testable):**
- Same auto-fill-last-participant, payer-absorbs-remainder and no-negative-remainder rules as FR-12 apply here.

---

### 4.6 Guest Stub Participants
**Description:** Lets someone without an account still be included in a split and eventually settle. Realizes UJ-1, UJ-3.

**Functional Requirements:**

#### FR-17: Create a Guest Stub
The Event/Group creator can add a temporary Guest Stub in place of someone without an account. Realizes UJ-1.

#### FR-18: Link a phone number and invite
A phone number can optionally be linked to a Stub, with an option to send an SMS invite to create a real account.

#### FR-19: Convert a Stub to a real account
If the invited phone number signs up, the new User is prompted once to merge the Stub's history into their account.

**Consequences (testable):**
- If the new User declines, the Stub and the account stay separate.

#### FR-20: Stub lifecycle / deletion eligibility
A Stub is eligible for deletion only when **both** of the following are false: it has a non-zero Balance anywhere; it is a member of a persistent Group. If either is true, the Stub persists.

**Consequences (testable):**
- A Stub tied only to a single completed, settled standalone Event (not part of a Group) becomes eligible for deletion.
- A Stub that's a Group member persists indefinitely regardless of balance state.
- An eligible Stub is offered to the creator as a cleanup option. It is never deleted automatically or silently. Persistent Stubs show no delete option.

---

### 4.7 UPI-Assisted Settlement
**Description:** How anyone — User or Guest Stub — actually pays what they owe. Realizes UJ-2, UJ-3.

**Functional Requirements:**

#### FR-21: Settlement screen
A participant who owes money can open a settlement screen for a specific debt, showing the exact amount, a scannable UPI QR code, and separate deep-link icons per UPI app (GPay, PhonePe, Paytm, etc.), each pre-filled with payee UPI ID, amount, and a note. It is reached from a Transfer's **Pay via UPI** action in a settle-up view: the standalone Event's (FR-24) or the Group's (FR-25). It is available whether the Event is open or closed. Realizes UJ-2.

#### FR-22: Guest settlement via shareable link
Guest Stub participants get a public, no-login settlement page reachable via a shareable link, showing the amount owed and event context (e.g. "You owe Ary ₹300 for Goa Dinner"), plus the same QR code and per-app deep links as FR-21. Realizes UJ-3.

#### FR-23: Manual settlement confirmation
After paying externally, the debtor taps **Mark as Paid** on the Transfer. This records a Payment of that Transfer's amount from debtor to creditor. For a Guest Stub (no account to log into), the Event/Group creator records it on their behalf. Realizes UJ-2, UJ-3.

**Consequences (testable):**
- Mark as Paid works the same way whether the Event is open or closed.
- A Payment changes Balances immediately. The paid Transfer no longer appears, and the remaining Transfers are recalculated.
- A debt paid before an Event closes is never asked for again after it closes.
- When Balances already cancel out (e.g. A owes B ₹300 for dinner, B owes A ₹300 for the cab, both in one Group), no Transfer appears. Nobody pays or marks anything.

**Notes:** `[NOTE FOR PM]` No automatic payment verification exists in MVP — confirmed as the only viable option given the web-only scope (no native-app intent callback available) and the explicit stance against becoming a payment processor/aggregator. See addendum for the rejected alternatives. Only the debtor (or the creator, on a Guest Stub's behalf) confirms payment. A separate acknowledgement by the creditor was considered and is not in MVP (§6.2).

#### FR-26: Creditor QR presentation
In a settle-up view, a User who is owed money in a Transfer can open **Generate QR**: a presentation-friendly view of their own UPI QR for that exact amount, meant to be shown to the debtor to scan in person. Realizes UJ-1.

**Consequences (testable):**
- The creditor's QR view has no per-app deep-link icons and no Mark as Paid control. The creditor is not the one confirming payment.

---

### 4.8 Net Settlement Engine
**Description:** Reduces a tangle of individual debts into the fewest transfers needed. Realizes UJ-1, UJ-4.

**Functional Requirements:**

#### FR-24: Standalone-Event settle-up
A standalone Event (not in a Group) has its own settle-up view, available at any time. It lists the fewest Transfers needed to bring every Balance in that Event to ₹0. It is labelled provisional while the Event is open and final once it's closed. Realizes UJ-5.

**Consequences (testable):**
- The settle-up view lists individual Transfers ("Priya pays Ary ₹847"), not just one net number per person.
- Each Transfer row shows one action, chosen by the viewer's role in it: **Pay via UPI** if the viewer owes (opens FR-21), **Generate QR** if the viewer is owed (FR-26), and no action if the viewer is neither party.
- When every Balance is ₹0, the view shows "Settled up" and no Transfers.
- An Event inside a Group has no settle-up of its own. It shows what was spent and each person's share of that Event, plus "Settled through {Group}" with the viewer's Group Balance and a link to the Group's settle-up (FR-25).

#### FR-25: Group settle-up
Tapping **Settle up** on Group detail shows the fewest Transfers needed to bring every Balance in the Group to ₹0. The calculation covers all the Group's Events, open or closed, and every Payment recorded in the Group. Realizes UJ-1, UJ-2, UJ-4.

**Consequences (testable):**
- The everyday Group view shows only each member's net Balance (FR-5). Transfers appear when **Settle up** is tapped.
- Group Transfers use the same row format, role-based actions and "Settled up" state as FR-24.
- A Payment marked from the Group's settle-up counts once. No Event view can ask for the same money again.

**Notes:** `[NOTE FOR PM]` Transfers are never saved. They are recalculated from current Balances each time a settle-up view opens, so new expenses and Payments are always reflected and there is never more than one list. When several minimal solutions exist, any one is acceptable, but the same Balances must always produce the same list, so it doesn't shuffle between views. This replaces the earlier "save Transfers when computed" decision (architecture memlog, 2026-08-10), which is no longer needed because Payments are recorded separately.

## 5. Non-Goals (Explicit)

- **Not a payment processor or wallet.** The app never holds or moves money — it calculates and hands off to UPI. Everything this rules out (in-house processing, aggregator webhooks, etc.) is itemized with rationale in §6.2.
- **Not aiming for Splitwise feature parity.** Simplicity is a deliberate constraint, not a gap to close later.

## 6. MVP Scope

### 6.1 In Scope
- Groups (persistent, aggregate balance, the place where their Events are settled, historical data survives account deletion) and Events (standalone or Group-nested, with an open→completed lifecycle where closing only locks expenses, edits allowed pre-close)
- Account creation via phone + OTP, with UPI ID as an optional field set up any time after sign-up; account deletion from Profile
- Home digest of what needs attention (in place of notifications)
- Split by People (evenly or custom, with per-person notes)
- Split by Items (manual entry, per-item split, tax/charges split evenly/by-contribution/custom)
- Guest Stubs with phone-linked invite, account conversion, and balance/Group-based lifecycle
- UPI settlement screen (QR + per-UPI-app deep links) with manual "mark as paid"; Guest Stub settlement via a public link showing amount + event context; creditor-side "Generate QR" for in-person settlement
- Payment records with live-calculated Balances; Net Settlement Engine for standalone Events and for Groups, shown as a live list of Transfers with role-based actions and an automatic "Settled up" state

### 6.2 Out of Scope for MVP
- **Social acknowledgment layer** (reactions, settlement celebration, nudge) — removed from scope, not deferred. Present in the original brainstorm but cut during this PRD pass.
- **OCR itemized bill scanning** — deferred to a future release; manual item entry is the MVP path. `[NOTE FOR PM]` This was the single most-requested "nice to have" in discovery — revisit first if timeline permits a v1.1.
- **Native mobile apps** — v2, once the web MVP is validated.
- **Push notifications** — depends on native apps; not achievable from a pure web app.
- **Automatic settlement verification** — would require either a native-app UPI intent callback (available only once a native app exists) or a payment aggregator relationship (rejected — contradicts the never-a-processor stance). See addendum.
- **UPI/SMS auto-import** — privacy concern; revisit only under a fully opt-in, on-device-only model.
- **Pre-split mode** — rejected outright, not deferred.
- **Creditor-side payment acknowledgement** (the person owed confirming receipt separately from the debtor's Mark as Paid) — skipped for MVP; the debtor's own Mark as Paid (FR-23) is the only confirmation.
- **Device contacts access** — Add participant searches only the app's own user directory (FR-9).
- **Netting across standalone Events** — balances from separate standalone Events with the same person don't cancel out. The workaround is to put repeat splits in a Group, even a two-person one. Deferred; see `/PostMvp/post-mvp-features.md` item 9.
- **Partial payments** — Mark as Paid records the full amount of a Transfer.
- **In-house payment processing** — never in scope; no RBI Payment Aggregator license needed since the app never holds or moves money.

## 7. Success Metrics

**Primary**
- **SM-1**: Ary's own friend groups use the app for at least 4 consecutive real shared expenses without reverting to plain UPI + WhatsApp for the split/settle handoff. Validates FR-8, FR-21, FR-24.

**Secondary**
- **SM-2**: At least one Guest Stub settlement completes end-to-end (link shared → paid → manually marked) — validates the no-install guest path actually works outside a controlled demo. Validates FR-17, FR-22.

**Counter-metrics (do not optimize)**
- **SM-C1**: Do not optimize for number of Groups/Events created if it comes at the cost of Events and Groups actually reaching a settled state (every Balance ₹0). A pile of stale open Events with unpaid Stubs is a worse outcome than fewer, fully-closed ones. Counterbalances SM-1.

## 8. Open Items

**Open:** the high-severity findings from the 2026-12-19 validation (`validation-report.md`) are being worked through: permissions, payees without a UPI ID, guest-link security, phone-number search privacy, guest-stub merge, creator handover, deep-link viability and SMS cost. The medium and low findings follow after.

**2026-12-20 ledger revision** (fixes the three critical validation findings). Payments are now their own records, and Balances are always calculated from expenses and Payments. Transfers are worked out live and never saved. Events inside a Group are settled only through the Group. Closing an Event only locks expenses. Changed: Glossary (new Payment, Balance and Settled entries), UJ-1, UJ-2, UJ-4, FR-10, FR-11, FR-20, FR-21, FR-23, FR-24, FR-25, FR-27, §6.1, §6.2 and SM-C1.

**2026-12-13 consistency revision.** These changes bring the PRD in line with the final UX spine (`EXPERIENCE.md`) and the architecture memlog. Existing FR numbers are unchanged, so references elsewhere stay valid:
- Added UJ-5 (standalone Split by People) and a Settle up step to UJ-4.
- New FRs: FR-26 (Creditor QR presentation) and FR-27 (Home digest). FR-27 sits in §4.1 but is numbered last so existing numbers don't shift.
- FR-24/FR-25 now specify that settle-up shows Transfers with role-based actions, that the Group computation runs on demand, and that Transfers are saved once computed. *(Saving was superseded by the 2026-12-20 ledger revision.)*
- New consequences: account-deletion entry point (FR-7), phone-directory search (FR-9), optional close (FR-10), negative-remainder guard (FR-12/15/16), decline-merge path (FR-19), and no silent Stub deletion (FR-20).
- Glossary: added Transfer and Home digest; recorded the closed/completed and "By Contribution" naming conventions.
- Out of scope: added creditor-side acknowledgement and device contacts access.

The product name is still a working title.
