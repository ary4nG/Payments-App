---
title: Social Finance / UPI Settlement App — PRD
status: final
created: 2026-07-05
updated: 2026-12-20
---

# PRD: Social Finance / UPI Settlement App
*Working title — confirm.*

## 0. Document Purpose

This PRD scopes the MVP of a web-based, UPI-native social expense app for India. It's written for the builder (Ary) and whoever picks up UX/architecture next. Structure: Glossary-anchored vocabulary, features grouped with FRs nested and globally numbered, assumptions tagged inline (`[ASSUMPTION]`) and indexed in §8. Builds on the prior brainstorming session (`brainstorm-output.md`) — this PRD supersedes that document's feature list where the two differ (notably: Events/Groups structure, OCR deferral, web-only scope). Revised 2026-12-13 to reflect decisions made during UX design (`ux-paymentCl-2026-08-09/EXPERIENCE.md`) and early architecture (`architecture-paymentCl-2026-08-10`) so the three documents agree, and again on 2026-12-20 to resolve the PRD validation findings. Revision history is in `.memlog.md` (this folder) and the git log.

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
  - **Path:** Opens the Events tab → creates a new Event → attaches his existing Group (all regular members auto-added as participants) → one friend present has no account, so Ary adds a temporary Guest Stub in their place → chooses **Split by Items** → manually enters each line item from the bill → for the pizza, assigns multiple people and picks **Custom** (uneven slices eaten) → for tax/extra charges, picks **Split by Contribution** (proportional to what each person ordered) → finishes logging.
  - **Climax:** The next time each participant opens the app (there are no push notifications), the Event is there with their exact share.
  - **Resolution:** Once all the bills are in, Ary closes the Event so no further expenses can be added. Only Ary, as creator, can do this. Because the Event belongs to a Group, nobody settles it on its own: everyone pays through the Group's settle-up, before or after the close (see UJ-2).
  - **Edge case:** The friend without an account is represented by a Guest Stub for the whole flow; someone still has to settle their share on their behalf later (see UJ-3).

- **UJ-2. Priya settles her share of the dinner.**
  - **Persona + context:** Priya was at the dinner and has the app.
  - **Entry state:** Authenticated, opens the app herself (no push notification in MVP — she has to check).
  - **Path:** Home shows she owes money in the Group → opens the Group's settle-up → sees "Priya pays Ary ₹847". That is her whole balance with the Group; here the dinner is its only expense. → taps **Pay via UPI** → the settlement screen shows a scannable UPI QR code and separate icons for GPay/PhonePe/Paytm etc. → taps the GPay icon → deep-linked into GPay with Ary's UPI ID, the amount, and a note pre-filled → pays → returns to the app.
  - **Climax:** She taps **"Mark as Paid"** herself, which records a Payment of ₹847 from her to Ary. It's manual because the app never processes or can verify the payment.
  - **Resolution:** Her Transfer disappears from the Group's settle-up, and Ary sees the balances update. Once every balance in the Group reaches ₹0, the Group shows "Settled up".

- **UJ-3. The guest without the app settles via a shared link.**
  - **Persona + context:** Karan, the friend Ary added as a Guest Stub during UJ-1.
  - **Entry state:** No account, no app installed.
  - **Path:** Ary shares the guest's private link with them outside the app (WhatsApp/SMS) → they open it on their own phone → same settlement screen as UJ-2 (QR + per-app deep-link icons), no login required.
  - **Climax:** They pay via whichever UPI app they already have.
  - **Resolution:** Since they have no account, Ary, who is the person owed on the guest's Transfer, taps **Mark as received** back in the app (FR-23).

- **UJ-4. Rahul checks his overall tab with a friend group.**
  - **Persona + context:** Rahul is part of a recurring dinner/trip friend group.
  - **Entry state:** Authenticated; the Group has several Events, some open and some closed.
  - **Path:** Opens the Groups tab → opens the Group.
  - **Climax:** He sees one net number: what he owes or is owed across every Event ever logged in the Group, not just the most recent one.
  - **Resolution:** To settle rather than just check, he taps **Settle up**, which shows the fewest Transfers (who pays whom) needed to bring every Group Balance to ₹0. It is worked out from current Balances at that moment, so payments already made are accounted for.

- **UJ-5. Divya logs a cab ride, split by people, standalone.**
  - **Persona + context:** Divya paid for a cab home with three roommates — a one-off, not worth wrapping in a Group.
  - **Entry state:** Authenticated; all three roommates already have accounts.
  - **Path:** Opens the Events tab → creates a standalone Event (no Group) → adds the three roommates by phone-number search → chooses **Split by People** → enters the ₹640 total and sees the even split → switches to custom amounts because one roommate was dropped off first → enters amounts for three of the four people; the fourth person's amount auto-fills as the remainder → adds a note "dropped off first" on the shorter fare → finishes logging.
  - **Climax:** Each roommate sees a flat per-person amount (plus Divya's note, where relevant) the next time they open the app.
  - **Resolution:** She leaves the Event open; nothing forces a casual Event to be closed.
  - **Edge case:** If her custom amounts exceed the total, so that the remainder would be negative, the app blocks saving.

## 3. Glossary

- **User** — A person with an account. Has at most one UPI ID (optional, editable any time) and can opt in to being paid at their verified phone number.
- **Group** — A persistent, named collection of members (Users and/or Guest Stubs) representing people who share expenses repeatedly (e.g. a friend circle). Exists independently of any Event. Shows an aggregate running net balance across all Events ever logged within it. A Group is the place where its Events are settled: all paying for Events inside a Group happens through the Group's settle-up.
- **Event** — The primary unit for logging a shared expense (or set of expenses). Can be standalone or created inside a Group, in which case all Group members are auto-added as participants. Has a lifecycle: open (expenses can be added) → completed (no more expenses can be added), and can only be completed by its creator. Completing an Event only locks it. It doesn't settle anyone and isn't needed for settling. "Completed" is the internal state name; user-facing copy calls the action **Close event** and the state **Closed**.
- **Expense** — A single logged cost within an Event: amount, payer ("Paid by", which can differ from whoever logged it), participants, split method, and who logged and last edited it.
- **Creator** — The person who created an Event or Group. The role has a few extra powers (FR-28) and passes on automatically if the creator deletes their account.
- **Split by People** — Logging method: list Event participants, then split a total amount evenly or via custom per-person amounts (with optional per-person notes).
- **Split by Items** — Logging method: manually enter each line item, assign participants per item (evenly or custom), then split tax/charges evenly, by Contribution, or custom.
- **Split by Contribution** — Splitting tax/charges proportionally to what each participant's own items cost. The on-screen label may shorten this to "By Contribution".
- **Guest Stub** — A temporary participant profile standing in for someone without a User account. Has a name (required), no phone number, a private guest link (FR-22) and a claim code (FR-18). Can pay for Expenses (be the Paid by) and can have an optional UPI ID so others can pay them. Persists only while it has an uncleared balance or belongs to a Group; otherwise eligible for deletion. Becomes a real account when the actual person claims it through the guest link or the claim code (FR-19).
- **Former member** — What a deleted account becomes (FR-7): a stub shown as first name plus "(left)", keeping only that name and their shares of shared records. Nobody can log in as, find, add or claim it.
- **Payment** — A record that money moved: "Priya paid Ary ₹847", with who marked it and when. Created when either side marks a Transfer: the debtor taps **Mark as Paid**, or the creditor taps **Mark as received**. Payments are the only record of settling. They are never rewritten when expenses change or the Transfer list is recalculated. Either side can undo a Payment; an undone Payment stops counting but stays visible in the payment history.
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

**Consequences (testable):**
- At most 3 OTPs are sent per phone number per 10 minutes, with a resend cooldown between them. Further limits apply per device or network.
- An invisible bot check runs before any OTP is sent.
- A daily SMS spending cap alerts the builder when reached. Sign-up then pauses with a plain message ("Sign-up is busy right now. Try again later."), never a silent failure.

**Notes:** `[ASSUMPTION]` OTP SMS to Indian numbers must go through a DLT-registered sender and approved templates (TRAI). The MVP assumes a managed OTP provider that sends through its own DLT registration, so the builder doesn't register a business for DLT. Confirm the provider during architecture.

#### FR-2: First-run profile setup
On first sign-in, the User sets a display name (required) and optionally their UPI ID. Nothing else is collected.

#### FR-3: Deferred UPI ID setup
A User can add or edit their UPI ID at any point after sign-up. Until a UPI ID is set, the app shows a message that UPI-dependent features (i.e. being paid via deep link/QR) are unavailable to them.

**Consequences (testable):**
- A User with no UPI ID set can still fully participate in Groups/Events (be added, owe money, pay others) — the gap only affects others trying to pay *them*.
- A User has at most one UPI ID, used for every link and QR that pays them. Profile explains where to find it: "Find it in your UPI app under Profile. It looks like name@bank."
- A User with no UPI ID can opt in to **"Let people pay me at my phone number"**. Their verified phone number is then shown only to people who owe them money, on the settlement screen (FR-21). It is never shown otherwise, and it is off by default.

#### FR-27: Home digest
Because there are no push notifications (§6.2), the app's default landing surface summarizes what needs the User's attention: balances they owe, balances owed to them, and Events they created that are awaiting close-out. Realizes UJ-2.

**Consequences (testable):**
- Balances appear as one row per Group or standalone Event where the User's Balance isn't ₹0.

**Consequences (testable):**
- "Awaiting close-out" means an open Event the User created with no new expenses for 7 days. Home suggests closing it ("Goa Dinner: no new expenses for 7 days. Close it?"). The app never closes it automatically.
- When nothing needs attention, Home states this plainly rather than showing an error or a celebratory empty state.
- The Groups and Events tabs remain the exhaustive lists; Home is a summary only.
- A User who is owed money but has no UPI ID sees a nudge: "You're owed ₹600, but people can't pay you by UPI until you add a UPI ID." It links to Profile.

---

### 4.2 Groups
**Description:** Persistent collections of people who transact together repeatedly. Groups exist independently of Events — creating an Event never requires a Group. Realizes UJ-1, UJ-4.

**Functional Requirements:**

#### FR-4: Create and manage a Group
A User can create a Group and add members (existing Users and/or Guest Stubs).

**Consequences (testable):**
- A Group can exist with zero Events logged against it.
- Adding a Guest Stub to a Group is a valid, first-class membership (not just an Event-scoped participant).
- Any member can add members. A member can leave, or be removed by the Group creator, only when their Group Balance is ₹0. Groups cannot be deleted in MVP. (Full permission rules: FR-28.)

#### FR-5: Group aggregate balance
A User can view each member's Group Balance (as defined in the Glossary): what that member is owed or owes across every Event ever logged within that Group. Realizes UJ-4.

**Consequences (testable):**
- A member's Group Balance covers every Event in the Group, open or closed, plus every Payment recorded in the Group. Balances from different Events cancel out against each other.

#### FR-6: Attach a Group to an Event
When creating an Event inside a Group, all current Group members are automatically added as Event participants. Realizes UJ-1.

#### FR-7: Historical data survives account deletion
If a User deletes their account, it becomes a **former member** stub, shown as their first name with "(left)" (e.g. "Priya (left)"). Past Groups, Events, Expenses and Payments they were part of are not deleted or altered. They remain visible to the remaining participants, because they are part of those people's records too.

**Consequences (testable):**
- Deletion removes their login, phone number, UPI ID and settings. A former member can't be found in search, added to anything new, or claimed by anyone.
- Only their first name and their shares of Expenses and Payments are kept.
- Deletion is allowed even with a non-zero Balance, but the confirmation lists any open Balances first ("You still owe ₹500 in Goa Crew. Deleting your account won't cancel it — others will still see it.").
- After deletion, the other side of any Transfer with a former member can still record it. Someone who owed them pays another way (they no longer have a UPI ID) and taps Mark as Paid; someone they paid before leaving taps Mark as received.
- A User can delete their account from Profile. A confirmation step states the consequence in full before deletion can proceed: their first name stays in shared history marked "(left)", open Balances aren't cancelled, and this can't be undone. Exact copy is in EXPERIENCE.md.
- If the deleted User created any Groups or Events, the creator role passes on automatically. For an Event inside a Group, it goes to the Group's creator. Otherwise it goes to the remaining registered participant or member who was added earliest.

---

### 4.3 Events
**Description:** The unit where an actual expense gets logged, split, and eventually closed. Realizes UJ-1, UJ-5.

**Functional Requirements:**

#### FR-8: Create an Event
A User can create an Event, either standalone or nested inside an existing Group. Realizes UJ-1, UJ-5.

#### FR-9: Ad-hoc participants
Any registered participant can add people to an Event beyond (or instead of) a Group's members — existing Users or new Guest Stubs. Only the Event creator can remove a participant, and only if that person has no share in any of the Event's expenses.

**Consequences (testable):**
- As the person adding types a name or number, a dropdown suggests only people they already share a Group or Event with.
- Anyone else is found only by typing their complete 10-digit phone number. This returns at most one match, shown as display name plus masked number ("Karan · •••••• 4321"), or "Not on the app yet. Add as guest?". Partial numbers never return strangers.
- Full-number lookups are limited per User per day (e.g. 50).
- Other Users' phone numbers are never shown anywhere in the app, except through the opt-in payment fallback (FR-3). The app does not access device contacts (§6.2).
- When no match is found, the person can be added as a Guest Stub (FR-17) from the same flow.
- When adding someone who isn't a member of the Group an Event belongs to, the person adding chooses: **Add them to the Group too** (they join the Group and this Event), or **Start a separate Event** (a new standalone Event with the person adding and the new person; others can be added). A non-member is never added to a Group Event without being added to the Group, because Group Events are settled only through the Group (FR-25).

#### FR-10: Close an Event
Only the Event's creator can close it (internal state: completed), and the creator can reopen it at any time. Once closed, no further expenses can be added until it is reopened. Closing is separate from settling: people can pay before or after close (FR-23), and closing changes no Balance. Closing is optional, and an Event may stay open indefinitely.

**Consequences (testable):**
- A non-creator attempting to close the Event is rejected.
- Once completed, expense-logging UI for that Event is disabled.
- The close confirmation reads: "No more expenses can be added. You can reopen it later."
- Reopening re-enables expenses. The Event shows its status history ("Closed by Ary · 20 Dec · Reopened by Ary · 22 Dec"), and a standalone Event's settle-up goes back to provisional. Payments are unaffected.
- Closing and reopening are rejected if they conflict with an expense being saved at the same moment; the later action is retried against the current state.
- An Event is never closed automatically, including when its Balances reach ₹0. A zero balance may be temporary (e.g. mid-trip). The creator is prompted via Home instead (FR-27).

#### FR-11: Edit a logged Expense
While the Event is open, an Expense can be edited or corrected by the person who logged it, the person who paid it, or the Event creator. This holds regardless of whether participants have already viewed or acted on it.

**Consequences (testable):**
- Editing after someone has paid never rewrites their Payment. The difference shows up automatically in Balances. Example: Priya paid ₹300. If her share is corrected to ₹400, she now owes ₹100 more. If it's corrected to ₹250, she is owed ₹50 back.
- An edited Expense shows who last edited it and when ("Edited by Rahul · 20 Dec"), visible to every participant.
- Anyone else attempting to edit is rejected.

**Notes:** `[NOTE FOR PM]` Remaining limitation: only the most recent edit is shown, and there is no warning at edit time when someone affected has already paid. A full edit history and that warning are deferred; see `/PostMvp/post-mvp-features.md` item 1.

#### FR-28: Roles and permissions
Built for friends who trust each other, so it is permissive but every change is visible. Each row is a testable rule; any action not allowed here is rejected.

| Action | Who can do it |
|---|---|
| See an Event | Its participants. For an Event inside a Group, all Group members. |
| See a Group | Its members. |
| Log an Expense | Any registered participant, while the Event is open. **Paid by** defaults to the person logging but can be any participant. |
| Edit or delete an Expense | Whoever logged it, whoever paid it, or the Event creator, while the Event is open (FR-11, FR-29). |
| Add people to an Event or Group | Any registered participant or member (FR-4, FR-9, FR-17). |
| Remove someone from an Event | The Event creator, only if that person has no share in any Expense (FR-9). |
| Remove a Group member, or leave a Group | The Group creator, or the member themselves, only when their Group Balance is ₹0 (FR-4). |
| Close or reopen an Event | The Event creator (FR-10). |
| Mark a Transfer as paid | Either side: the debtor (**Mark as Paid**) or the creditor (**Mark as received**). For a Transfer with a Guest Stub or a former member (FR-7), the registered person on the other side, with the Event or Group creator as a fallback (FR-23). |
| Undo a Payment | Either side of it (FR-23). |

**Consequences (testable):**
- When a creator deletes their account, the role passes on as described in FR-7.

#### FR-29: Delete an Expense
While the Event is open, an Expense can be deleted by the same people who can edit it (FR-11). Deleting it removes its shares from every Balance. It does not remove any Payment, so anyone who already paid toward it is shown as owed money back.

**Consequences (testable):**
- A deleted Expense disappears from the Event for every participant.
- Expenses in a closed Event cannot be deleted.

---

### 4.4 Expense Logging — Split by People
**Description:** The simpler logging mode: no itemization, just an amount split across selected participants. Realizes UJ-5.

**Functional Requirements:**

#### FR-12: Log an expense split by people
The person logging chooses who paid (**Paid by**, defaulting to themselves) and selects Event participants. They then either split a total amount evenly across them or enter a custom amount per person, with the running total updating live as amounts are entered.

**Consequences (testable):**
- One Expense has exactly one payer. A bill paid by two people (e.g. half card, half cash) is logged as two Expenses.
- When entering custom amounts, the person logging only manually enters amounts for all but the last participant; the last participant's amount is auto-computed as the remainder, so entered amounts always sum exactly to the total (no manual-mismatch state is reachable).
- All amounts are stored and calculated in whole paise, and every split's shares add up exactly to the amount being split. Amounts are displayed in full, with paise shown when they aren't zero (₹282.33).
- If an even split does not divide evenly (e.g. ₹847 ÷ 3), the leftover paise go to the payer's own share, not spread across participants. If the payer isn't one of the participants, they go to the first participant in list order.
- If the entered amounts exceed the total, so that the auto-computed remainder would be negative, saving is blocked. A negative share is never shown or saved.

#### FR-13: Per-person notes
The person logging can optionally attach a note to each participant's amount, shown to that participant alongside what they owe.

---

### 4.5 Expense Logging — Split by Items
**Description:** Itemized logging for bills where different people consumed different things. Realizes UJ-1. `[NON-GOAL for MVP]` Automatic item extraction via OCR is out of scope — see §6.2. Manual entry is the only method for MVP.

**Functional Requirements:**

#### FR-14: Manually log line items
The person logging manually enters each line item from a bill (name + amount).

#### FR-15: Assign and split each item
For each item, the person logging assigns one or more participants and splits that item's cost among them, evenly or via custom amounts.

**Consequences (testable):**
- Even per-item splits follow FR-12's leftover-paise rule. Custom per-item splits follow FR-12's auto-fill-last-participant and no-negative-remainder rules.
- Every item must be assigned to at least one participant before the Expense can be saved.

#### FR-16: Split tax and additional charges
The person logging splits tax/additional charges across participants using one of: evenly, by Contribution (proportional to each participant's item subtotal), or custom amounts.

**Consequences (testable):**
- Even and By Contribution splits follow FR-12's leftover-paise rule. Custom splits follow FR-12's auto-fill-last-participant and no-negative-remainder rules.
- Under By Contribution, a participant with no assigned items pays ₹0 of the charges. If no participant has any item subtotal, the By Contribution option is unavailable.
- A **discount** can be entered in the same block, as a negative charge split by the same three methods. A participant's share can never go below ₹0.
- An optional **Bill total** field takes the printed total. If items + charges − discount don't match it, an **Unaccounted ₹40** line appears (negative if the items exceed the bill). It must be split by any of the three methods, or the entries corrected, before saving. Without a Bill total, no check is made.

---

### 4.6 Guest Stub Participants
**Description:** Lets someone without an account still be included in a split and eventually settle. Realizes UJ-1, UJ-3.

**Functional Requirements:**

#### FR-17: Create a Guest Stub
Any registered participant or member can add a temporary Guest Stub in place of someone without an account (FR-28). Realizes UJ-1.

**Consequences (testable):**
- A Guest Stub can be chosen as **Paid by** on an Expense.
- Anyone who can add the Stub can also enter an optional UPI ID for it, at creation or later. With one, others pay the Stub through the usual link and QR. Stubs don't get the phone-number option (FR-3), because the guest never agreed to share their number.
- A Stub's own Transfers are marked by the registered person on the other side (FR-23); the Stub never marks anything itself.

#### FR-18: Guest link and claim code
Guest Stubs carry no phone number, and the app sends no SMS invites. Each Stub instead has a private guest link (FR-22), which members share themselves (e.g. on WhatsApp), and a short **claim code** (e.g. `K7QM-4XPA`).

**Consequences (testable):**
- The claim code is 8 characters, random and not guessable. Code entry is rate-limited.
- Every registered participant or member who can see the Stub can see and copy its code. The code also appears on the guest's own link page.
- **Get a new link** (FR-22) replaces both the link and the code. Once the Stub is claimed, both stop working.

#### FR-19: Claim a Stub
The real person claims a Stub in one of two ways. They can tap **"Use the app to keep track of this yourself"** on their guest link, then sign up or log in. Or, after signing up on their own, they can enter the claim code under Profile → **Claim a guest profile**. Either way they confirm *"Ary added you as 'Karan' in Goa Crew. Is this you?"*, and the Stub becomes their account: Expenses, Payments and Balances move over.

**Consequences (testable):**
- If they decline, nothing changes and the Stub stays a guest.
- If the claiming User is already a participant where the Stub is, their shares are combined into one participant. No one appears twice.
- Everyone in the affected Events and Groups sees "Karan (guest) is now Karan's account."
- The Event or Group creator can undo a wrong claim, which turns the Stub back into a guest with a new link and code.

#### FR-20: Stub lifecycle / deletion eligibility
A Stub is eligible for deletion only when **both** of the following are false: it has a non-zero Balance anywhere; it is a member of a persistent Group. If either is true, the Stub persists.

**Consequences (testable):**
- A Stub tied only to a single settled standalone Event (not part of a Group) becomes eligible for deletion. The cleanup option appears on the Stub's row in that Event.
- A Stub that's a Group member persists indefinitely regardless of balance state.
- An eligible Stub is offered to the Event or Group creator as a cleanup option. It is never deleted automatically or silently. Persistent Stubs show no delete option.

---

### 4.7 UPI-Assisted Settlement
**Description:** How anyone — User or Guest Stub — actually pays what they owe. Realizes UJ-2, UJ-3.

**Functional Requirements:**

#### FR-21: Settlement screen
A participant who owes money can open a settlement screen for a specific debt, showing the exact amount, a scannable UPI QR code, and separate deep-link icons per UPI app (GPay, PhonePe, Paytm, etc.), each pre-filled with payee UPI ID, amount, and a note. It is reached from a Transfer's **Pay via UPI** action in a settle-up view: the standalone Event's (FR-24) or the Group's (FR-25). It is available whether the Event is open or closed. Realizes UJ-2.

**Consequences (testable):**
- If the payee has no UPI ID, the screen shows the amount and "{Name} hasn't added a UPI ID. Pay another way (cash, or ask for their UPI ID), then tap Mark as Paid." It shows no QR and no app icons. Mark as Paid stays available.
- If the payee has no UPI ID but has opted in to phone-number payments (FR-3), the screen instead shows their phone number and the exact amount, each with a copy button, and "Open any UPI app → Pay to phone number." Mark as Paid stays available.
- Whenever the payee has a UPI ID, the screen always also offers **Copy UPI ID**, **Copy amount** and **Save QR image** (so someone paying from the same phone can use their UPI app's "scan from gallery").
- On desktop browsers, per-app icons are hidden and the QR is the primary action, to scan with a phone.
- Any UPI app whose link fails the pre-build test (below) gets no icon.

**Notes:** `[ASSUMPTION]` Per-app UPI links (`upi://pay`, or app-specific schemes) with a pre-filled amount open and complete person-to-person payments from a mobile browser. This is the core "one tap" bet and is unverified. A one-day device test is the first implementation task, before this screen is built; the plan is in the addendum. If links fail broadly, the screen still works through QR and copy buttons, and that is the signal to bring a native Android app forward.

#### FR-22: Guest settlement via shareable link
Guest Stub participants get a public, no-login settlement page reachable via a shareable link, showing the amount owed and event context (e.g. "You owe Ary ₹300 for Goa Dinner"), plus the same QR code and per-app deep links as FR-21. Realizes UJ-3.

**Consequences (testable):**
- The link contains a long random token, never a sequential ID, and the page is not indexed by search engines.
- There is one link per guest per settlement place: each standalone Event, and each Group (Group Events settle through the Group). The page shows only that guest's own information: what they owe or are owed, to whom, the payee's name and UPI ID, and the Event or Group name. Nothing about other participants appears.
- The amount is always current and shows when it was last updated ("Updated 20 Dec"). When the guest's Balance is ₹0, the page says "You're all settled up" instead of an error.
- Any registered participant can tap **Get a new link**, which permanently disables the old one. The link also stops working once the Stub is claimed (FR-19) or deleted. A disabled link shows "This link isn't working — ask whoever sent it to share a new one."
- If the guest is owed money, the page instead lists who owes them and whether each has been marked paid ("Priya owes you ₹300 · marked paid 20 Dec"). It is information only, with no actions.

#### FR-23: Manual settlement confirmation
Either side of a Transfer can record that it was paid. The debtor taps **Mark as Paid** after paying, or the creditor taps **Mark as received** (e.g. after being paid in cash). One tap from either side is enough, and it records a Payment of that Transfer's amount from debtor to creditor, noting who marked it. For a Guest Stub's Transfer (the Stub has no account), the registered person on the other side marks it, with the Event or Group creator as a fallback. Realizes UJ-2, UJ-3.

**Consequences (testable):**
- Mark as Paid and Mark as received work the same way whether the Event is open or closed.
- Either side of a Payment can undo it, whether it was a mistaken tap or a payment that never arrived. Undoing restores the Balances and brings the Transfer back.
- Each standalone Event and Group has a payment history listing every Payment with who marked it and when, including undone ones ("Priya marked ₹847 paid · 20 Dec · undone by Ary · 21 Dec"). Undone Payments stay visible but no longer count.
- A Payment changes Balances immediately. The paid Transfer no longer appears, and the remaining Transfers are recalculated.
- A debt paid before an Event closes is never asked for again after it closes.
- When Balances already cancel out (e.g. A owes B ₹300 for dinner, B owes A ₹300 for the cab, both in one Group), no Transfer appears. Nobody pays or marks anything.

**Notes:** `[NOTE FOR PM]` No automatic payment verification exists in MVP — confirmed as the only viable option given the web-only scope (no native-app intent callback available) and the explicit stance against becoming a payment processor/aggregator. See addendum for the rejected alternatives. A two-step confirmation (both sides must confirm) was considered and is not in MVP (§6.2). One side's mark is enough, and the other side can undo it.

#### FR-26: Creditor QR presentation
In a settle-up view, a User who is owed money in a Transfer can open **Generate QR**: a presentation-friendly view of their own UPI QR for that exact amount, meant to be shown to the debtor to scan in person. Supports the settle-up views in UJ-2 and UJ-4.

**Consequences (testable):**
- The creditor's QR view has no per-app deep-link icons. It has a **Mark as received** control (FR-23), so the creditor can record the payment once the debtor has scanned and paid.
- If the creditor has no UPI ID, **Generate QR** is replaced by **Add your UPI ID to get paid**, which opens Profile. Mark as received stays available.

---

### 4.8 Net Settlement Engine
**Description:** Reduces a tangle of individual debts into the fewest transfers needed. Realizes UJ-2, UJ-4, UJ-5.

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

**Notes:** `[NOTE FOR PM]` Transfers are never saved. They are recalculated from current Balances each time a settle-up view opens, so new expenses and Payments are always reflected and there is never more than one list. "Fewest" means: never more than one fewer Transfer than the number of people with a non-zero Balance; the exact minimum when up to 10 people have a non-zero Balance; and a close approximation above that, since the exact minimum gets expensive to compute for large groups. When several minimal solutions exist, any one is acceptable, but the same Balances must always produce the same list, so it doesn't shuffle between views. This replaces the earlier "save Transfers when computed" decision (architecture memlog, 2026-08-10), which is no longer needed because Payments are recorded separately.

## 5. Non-Goals (Explicit)

- **Not a payment processor or wallet.** The app never holds or moves money — it calculates and hands off to UPI. Everything this rules out (in-house processing, aggregator webhooks, etc.) is itemized with rationale in §6.2.
- **Not aiming for Splitwise feature parity.** Simplicity is a deliberate constraint, not a gap to close later.

## 6. MVP Scope

### 6.1 In Scope
- Groups (persistent, aggregate balance, the place where their Events are settled, historical data survives account deletion) and Events (standalone or Group-nested, with an open→completed lifecycle where closing only locks expenses, edits allowed pre-close)
- Account creation via phone + OTP, with UPI ID as an optional field set up any time after sign-up; account deletion from Profile
- Home digest of what needs attention (in place of notifications)
- Simple roles and permissions (FR-28): any participant can log Expenses with a Paid by field; Expenses can be edited and deleted with a visible last-edit label; either side can mark a Transfer paid or undo it, with a payment history; the creator role passes on automatically
- Split by People (evenly or custom, with per-person notes)
- Split by Items (manual entry, per-item split, tax/charges split evenly/by-contribution/custom)
- Guest Stubs with a private guest link and claim code (no phone number, no SMS invites), claiming into a real account, and balance/Group-based lifecycle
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
- **Two-step payment confirmation** (both the debtor and the creditor must confirm before a Payment counts) — skipped for MVP. Either side's single mark is enough, and either side can undo it (FR-23).
- **Multiple payers for one Expense** — log it as two Expenses (FR-12).
- **Full edit history for Expenses** — only the most recent edit is shown in MVP (FR-11).
- **Device contacts access** (one-at-a-time contact picker or full address-book sync) — not in MVP. Add participant uses connection suggestions and exact-number lookup (FR-9). See `/PostMvp/post-mvp-features.md` item 10.
- **SMS invites for guests** — replaced by the shared guest link and claim code (FR-18).
- **Netting across standalone Events** — balances from separate standalone Events with the same person don't cancel out. The workaround is to put repeat splits in a Group, even a two-person one. Deferred; see `/PostMvp/post-mvp-features.md` item 9.
- **Partial payments** — Mark as Paid records the full amount of a Transfer.
- **In-house payment processing** — never in scope; no RBI Payment Aggregator license needed since the app never holds or moves money.

### 6.3 Quality floor
Detail is in `EXPERIENCE.md`; these are the testable minimums.
- Mobile-browser-first. Every flow, including guest settlement, works in a phone browser with no install. Desktop widths work unoptimized, without breaking.
- Light and dark mode.
- WCAG AA contrast, tap targets of at least 44px, visible focus states, and status never conveyed by colour alone.
- No write action (save expense, mark paid, close) ever fails silently. Failures show an inline message with a retry.
- Phone numbers and UPI IDs appear only where FR-3, FR-9, FR-21 and FR-22 allow.

## 7. Success Metrics

**Primary**
- **SM-1**: Within 8 weeks of first use, Ary's own friend groups use the app for at least 4 consecutive real shared expenses without reverting to plain UPI + WhatsApp. A revert is any shared expense in that friend group that is split or settled outside the app. Validates FR-8, FR-21, FR-24, FR-25.

**Secondary**
- **SM-2**: At least one Guest Stub settlement completes end-to-end (link shared → paid → manually marked) — validates the no-install guest path actually works outside a controlled demo. Validates FR-17, FR-22.

**Counter-metrics (do not optimize)**
- **SM-C1**: Do not optimize for number of Groups/Events created if it comes at the cost of Events and Groups actually reaching a settled state (every Balance ₹0). A pile of stale open Events with unpaid Stubs is a worse outcome than fewer, fully-closed ones. Counterbalances SM-1.

## 8. Open Items

**Open:** all critical and high findings from the 2026-12-19 validation (`validation-report.md`) are resolved. The medium and low findings are still to be worked through.

**Assumptions index:**
- `[ASSUMPTION]` FR-1: a managed OTP provider handles DLT compliance for Indian SMS. Confirm in architecture.
- `[ASSUMPTION]` FR-23: friends mark payments honestly. There is no verification, and the safeguard is visibility (payment history, undo by either side).
- `[ASSUMPTION]` FR-21: per-app UPI links with a pre-filled amount work for person-to-person payments from a mobile browser. Verify with the deep-link test before building the settlement screen.

Revision history: see `.memlog.md` in this folder and the git log.

The product name is still a working title.
