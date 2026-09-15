---
title: Social Finance / UPI Settlement App — PRD
status: final
created: 2026-07-05
updated: 2026-08-09
---

# PRD: Social Finance / UPI Settlement App
*Working title — confirm.*

## 0. Document Purpose

This PRD scopes the MVP of a web-based, UPI-native social expense app for India. It's written for the builder (Ary) and whoever picks up UX/architecture next. Structure: Glossary-anchored vocabulary, features grouped with FRs nested and globally numbered, assumptions tagged inline (`[ASSUMPTION]`) and indexed in §8. Builds on the prior brainstorming session (`brainstorm-output.md`) — this PRD supersedes that document's feature list where the two differ (notably: Events/Groups structure, OCR deferral, web-only scope).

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
  - **Resolution:** Ary later marks the Event complete once he's confident everyone's settled — no further expenses can be added, and everyone sees a final settle-up view. Only Ary, as creator, can do this.
  - **Edge case:** The friend without an account is represented by a Guest Stub for the whole flow; someone still has to settle their share on their behalf later (see UJ-3).

- **UJ-2. Priya settles her share of the dinner.**
  - **Persona + context:** Priya was at the dinner and has the app.
  - **Entry state:** Authenticated, opens the app herself (no push notification in MVP — she has to check).
  - **Path:** Opens the Event → sees "You owe Ary ₹847" → taps into the settlement screen, which shows a scannable UPI QR code and separate icons for GPay/PhonePe/Paytm etc. → taps the GPay icon → deep-linked into GPay with Ary's UPI ID, the amount, and a note pre-filled → pays → returns to the app.
  - **Climax:** She taps **"Mark as Paid"** herself — this is manual because the app never processes or can verify the payment.
  - **Resolution:** Ary sees Priya's balance is settled.

- **UJ-3. The guest without the app settles via a shared link.**
  - **Persona + context:** The friend Ary added as a Guest Stub during UJ-1.
  - **Entry state:** No account, no app installed.
  - **Path:** Ary shares a QR code or link with them outside the app (WhatsApp/SMS) → they open it on their own phone → same settlement screen as UJ-2 (QR + per-app deep-link icons), no login required.
  - **Climax:** They pay via whichever UPI app they already have.
  - **Resolution:** Since they have no account, Ary (or whoever created the stub) manually marks their share as paid on their behalf, back in the app.

- **UJ-4. Rahul checks his overall tab with a friend group.** Rahul, part of a recurring dinner/trip friend group, opens that Group and sees one aggregate net number — what he owes or is owed across every Event ever logged with that group, not just the most recent one.

## 3. Glossary

- **User** — A person with an account, linked to one or more UPI IDs.
- **Group** — A persistent, named collection of members (Users and/or Guest Stubs) representing people who share expenses repeatedly (e.g. a friend circle). Exists independently of any Event. Shows an aggregate running net balance across all Events ever logged within it.
- **Event** — The primary unit for logging a shared expense (or set of expenses). Can be standalone or created inside a Group, in which case all Group members are auto-added as contributors. Has a lifecycle: open (expenses can be added) → completed (locked, final settle-up shown), and can only be completed by its creator.
- **Expense** — A single logged cost within an Event: amount, payer, participants, split method, status.
- **Split by People** — Logging method: list Event participants, then split a total amount evenly or via custom per-person amounts (with optional per-person notes).
- **Split by Items** — Logging method: manually enter each line item, assign participants per item (evenly or custom), then split tax/charges evenly, by Contribution, or custom.
- **Split by Contribution** — Splitting tax/charges proportionally to what each participant's own items cost.
- **Guest Stub** — A temporary participant profile standing in for someone without a User account. Can have a phone number linked and an SMS invite sent. Persists only while it has an uncleared balance or belongs to a Group; otherwise eligible for deletion. Converts into a real account if the invited person signs up.
- **Settlement** — The act of a participant paying their owed amount via UPI and manually marking it paid in-app.
- **Net Settlement Engine** — Computes the minimum number of transfers needed to clear balances, at either the single-Event level or the Group-aggregate level.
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

#### FR-6: Attach a Group to an Event
When creating an Event inside a Group, all current Group members are automatically added as Event contributors.

#### FR-7: Historical data survives account deletion
If a User deletes their account, past Groups/Events/Expenses they were part of are not deleted or altered — they remain visible to remaining participants, with the deleted User shown as a removed/former-member placeholder.

---

### 4.3 Events
**Description:** The unit where an actual expense gets logged, split, and eventually closed. Realizes UJ-1.

**Functional Requirements:**

#### FR-8: Create an Event
A User can create an Event, either standalone or nested inside an existing Group. Realizes UJ-1.

#### FR-9: Ad-hoc participants
The Event creator can add participants to an Event beyond (or instead of) a Group's members — existing Users or new Guest Stubs.

#### FR-10: Close an Event
Only the Event's creator can mark it complete. Once completed, no further expenses can be added, and all participants see a final settle-up view.

**Consequences (testable):**
- A non-creator attempting to close the Event is rejected.
- Once completed, expense-logging UI for that Event is disabled.

#### FR-11: Edit a logged Expense
Any already-logged Expense within an open (not-yet-completed) Event can be edited or corrected, regardless of whether participants have already viewed or acted on it.

**Notes:** `[NOTE FOR PM]` Known limitation: since settlement is manually confirmed (no payment verification), editing a participant's amount after they've already marked it paid silently changes what they "owe" with no record of the mismatch. A reconciliation/adjustment mechanism was discussed but is more complex than MVP scope warrants — deferred; see `/PostMvp/post-mvp-features.md` item 1.

---

### 4.4 Expense Logging — Split by People
**Description:** The simpler logging mode: no itemization, just an amount split across selected participants. Realizes UJ-1.

**Functional Requirements:**

#### FR-12: Log an expense split by people
The payer selects Event participants, then either splits a total amount evenly across them or enters a custom amount per person, with the running total updating live as amounts are entered.

**Consequences (testable):**
- When entering custom amounts, the payer only manually enters amounts for all but the last participant; the last participant's amount is auto-computed as the remainder, so entered amounts always sum exactly to the total (no manual-mismatch state is reachable).
- If an even split does not divide the total evenly (e.g. ₹847 ÷ 3), the leftover smallest-currency-unit remainder is absorbed by the payer, not distributed across participants.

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
- Custom per-item splits follow the same auto-fill-last-participant and payer-absorbs-remainder rules as FR-12.

#### FR-16: Split tax and additional charges
The payer splits tax/additional charges across participants using one of: evenly, by Contribution (proportional to each participant's item subtotal), or custom amounts.

**Consequences (testable):**
- Same auto-fill-last-participant and payer-absorbs-remainder rounding rules as FR-12 apply here.

---

### 4.6 Guest Stub Participants
**Description:** Lets someone without an account still be included in a split and eventually settle. Realizes UJ-1, UJ-3.

**Functional Requirements:**

#### FR-17: Create a Guest Stub
The Event/Group creator can add a temporary Guest Stub in place of someone without an account. Realizes UJ-1.

#### FR-18: Link a phone number and invite
A phone number can optionally be linked to a Stub, with an option to send an SMS invite to create a real account.

#### FR-19: Convert a Stub to a real account
If the invited phone number signs up, the new User is prompted to merge the Stub's history into their account.

#### FR-20: Stub lifecycle / deletion eligibility
A Stub is eligible for deletion only when **both** of the following are false: it has an uncleared debt or is owed money; it is a member of a persistent Group. If either is true, the Stub persists.

**Consequences (testable):**
- A Stub tied only to a single completed, fully-settled standalone Event (not part of a Group) becomes eligible for deletion.
- A Stub that's a Group member persists indefinitely regardless of balance state.

---

### 4.7 UPI-Assisted Settlement
**Description:** How anyone — User or Guest Stub — actually pays what they owe. Realizes UJ-2, UJ-3.

**Functional Requirements:**

#### FR-21: Settlement screen
A participant who owes money can open a settlement screen showing the exact amount, a scannable UPI QR code, and separate deep-link icons per UPI app (GPay, PhonePe, Paytm, etc.), each pre-filled with payee UPI ID, amount, and a note. Realizes UJ-2.

#### FR-22: Guest settlement via shareable link
Guest Stub participants get a public, no-login settlement page reachable via a shareable link, showing the amount owed and event context (e.g. "You owe Ary ₹300 for Goa Dinner"), plus the same QR code and per-app deep links as FR-21. Realizes UJ-3.

#### FR-23: Manual settlement confirmation
After paying externally, the participant marks their own debt as settled in-app. For a Guest Stub (no account to log into), the Event/Group creator marks it on their behalf. Realizes UJ-2, UJ-3.

**Notes:** `[NOTE FOR PM]` No automatic payment verification exists in MVP — confirmed as the only viable option given the web-only scope (no native-app intent callback available) and the explicit stance against becoming a payment processor/aggregator. See addendum for the rejected alternatives.

---

### 4.8 Net Settlement Engine
**Description:** Reduces a tangle of individual debts into the fewest transfers needed. Realizes UJ-1, UJ-4.

**Functional Requirements:**

#### FR-24: Per-event minimum transfers
When an Event is completed, the system computes the minimum number of transfers needed to settle all balances within that Event alone. Realizes UJ-1.

#### FR-25: Group-aggregate minimum transfers
Independent of any single Event's state, the system computes the minimum number of transfers needed to settle a Group's aggregate running balance across all its Events. Realizes UJ-4.

**Notes:** `[NOTE FOR PM]` When multiple minimal-transfer solutions exist (a tie), any one of them is acceptable — the requirement is on the transfer *count* being minimal, not on which specific pairing is chosen. Determinism across runs is not required. Left as an open implementation choice for architecture.

## 5. Non-Goals (Explicit)

- **Not a payment processor or wallet.** The app never holds or moves money — it calculates and hands off to UPI. Everything this rules out (in-house processing, aggregator webhooks, etc.) is itemized with rationale in §6.2.
- **Not aiming for Splitwise feature parity.** Simplicity is a deliberate constraint, not a gap to close later.

## 6. MVP Scope

### 6.1 In Scope
- Groups (persistent, aggregate balance, historical data survives account deletion) and Events (standalone or Group-nested, with a real open→completed lifecycle, edits allowed pre-close)
- Account creation via phone + OTP, with UPI ID as an optional field set up any time after sign-up
- Split by People (evenly or custom, with per-person notes)
- Split by Items (manual entry, per-item split, tax/charges split evenly/by-contribution/custom)
- Guest Stubs with phone-linked invite, account conversion, and balance/Group-based lifecycle
- UPI settlement screen (QR + per-UPI-app deep links) with manual "mark as paid"; Guest Stub settlement via a public link showing amount + event context
- Net Settlement Engine at both per-Event and Group-aggregate level

### 6.2 Out of Scope for MVP
- **Social acknowledgment layer** (reactions, settlement celebration, nudge) — removed from scope, not deferred. Present in the original brainstorm but cut during this PRD pass.
- **OCR itemized bill scanning** — deferred to a future release; manual item entry is the MVP path. `[NOTE FOR PM]` This was the single most-requested "nice to have" in discovery — revisit first if timeline permits a v1.1.
- **Native mobile apps** — v2, once the web MVP is validated.
- **Push notifications** — depends on native apps; not achievable from a pure web app.
- **Automatic settlement verification** — would require either a native-app UPI intent callback (available only once a native app exists) or a payment aggregator relationship (rejected — contradicts the never-a-processor stance). See addendum.
- **UPI/SMS auto-import** — privacy concern; revisit only under a fully opt-in, on-device-only model.
- **Pre-split mode** — rejected outright, not deferred.
- **In-house payment processing** — never in scope; no RBI Payment Aggregator license needed since the app never holds or moves money.

## 7. Success Metrics

**Primary**
- **SM-1**: Ary's own friend groups use the app for at least 4 consecutive real shared expenses without reverting to plain UPI + WhatsApp for the split/settle handoff. Validates FR-8, FR-21, FR-24.

**Secondary**
- **SM-2**: At least one Guest Stub settlement completes end-to-end (link shared → paid → manually marked) — validates the no-install guest path actually works outside a controlled demo. Validates FR-17, FR-22.

**Counter-metrics (do not optimize)**
- **SM-C1**: Do not optimize for number of Groups/Events created if it comes at the cost of Events actually reaching a completed, fully-settled state. A pile of stale open Events with unpaid Stubs is a worse outcome than fewer, fully-closed ones. Counterbalances SM-1.

## 8. Open Items

No open questions or unresolved `[ASSUMPTION]` tags remain as of this revision — all items raised in earlier drafts (social acknowledgment scope, auth/UPI setup, expense editing, account deletion, guest settlement page) were resolved and folded into §4. Further items may surface during downstream UX/architecture work.
