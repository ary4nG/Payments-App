---
name: Social Finance / UPI Settlement App — Experience
status: final
created: 2026-08-09
updated: 2026-12-20
sources:
  - _bmad-output/planning-artifacts/prds/prd-paymentCl-2026-07-05/prd.md
  - _bmad-output/planning-artifacts/prds/prd-paymentCl-2026-07-05/addendum.md
---

# Social Finance / UPI Settlement App — Experience Spine

> Web-only, mobile-browser-first, consumer/hobby-build stakes. Paired with `DESIGN.md` (visual identity, tokens, component visual specs). This document is the experience: what happens, in what order, under what conditions. `DESIGN.md` is the source of truth for how it looks.

## Foundation

Single-surface responsive web app, mobile-browser-first. No native apps in MVP (native is a post-MVP consideration once the web MVP is validated) — every flow, including guest settlement, must work end-to-end in a mobile browser with no install step. `DESIGN.md` is the visual identity reference (Warm Terracotta palette, Editorial serif/sans pairing, Hairline Modular direction); this spine is the experience.

The app never touches money — it calculates, tracks, and hands off to UPI. That posture shapes the experience directly: settlement is always "app shows the amount and the payee, user pays externally, user confirms manually" — never an in-app payment step. There is no push notification channel in MVP, so the app cannot reach out to a user; the Home surface (see Information Architecture) exists specifically to make "what needs my attention" obvious the moment someone opens the app on their own initiative.

Voice is plain and neutral throughout (see Voice and Tone) — this is a money-adjacent product for real friend groups, and the tone needs to read as trustworthy and matter-of-fact, not playful.

## Information Architecture

| Surface | Reached from | Purpose |
|---|---|---|
| Sign up / OTP | App open, unauthenticated | Phone number + OTP entry, no password/email (FR-1) |
| Profile setup | First sign-in only | Name + optional UPI ID (FR-2, FR-3) |
| Home | Bottom tab bar (default landing) | Curated digest: open balances owed/owed-to-you and events awaiting close-out. Not exhaustive — a summary of what needs attention (FR-27) |
| Groups | Bottom tab bar | Exhaustive list of every Group the user belongs to, each with its aggregate net balance (FR-4, FR-5) |
| Group detail | Groups row tap / Home digest row | Group's member list, aggregate net balance per member, its Events, "Create Event in this Group" entry point (FR-5, FR-6, FR-25) |
| Events | Bottom tab bar | Exhaustive list of every Event (open + completed), standalone and Group-nested (FR-8, FR-10) |
| Event detail | Events row tap / Group detail / Home digest | Participants, logged expenses, each participant's share, "Add expense" entry point, "Close event" (creator only). Standalone Event: its own settle-up view. Group Event: a "Settled through {Group}" line with the viewer's Group balance and a link to the Group's settle-up (FR-8, FR-9, FR-10, FR-11, FR-24) |
| Add expense — Split by People | Event detail → Add expense → People | Participant selection + even/custom amount entry (FR-12, FR-13) |
| Add expense — Split by Items | Event detail → Add expense → Items | Line-item entry, per-item avatar assignment, tax/charges split (FR-14, FR-15, FR-16) |
| Add participant | Event detail / Group detail → Add participant (any registered participant or member) | Connected-people dropdown plus exact full-number lookup (see Add-participant search), or **Add as guest** by name directly, without searching first (FR-9, FR-17, FR-28). When the Event belongs to a Group and the person isn't a member: choose "Add them to the Group too" or "Start a separate Event" (FR-9). |
| Payment history | Standalone Event detail / Group detail | Every Payment with who recorded it and when, including undone ones and write-offs (shown distinctly: "Ary wrote off ₹300 owed by Karan"); undo control for whoever could record it (FR-23, FR-30) |
| Record a payment | Settle-up view (standalone Event or Group) | Free-form: who paid whom and how much, for cash, part-payments or anything that doesn't match a row (FR-23) |
| Mark as Paid form | "Mark as Paid" on a Transfer row or the Settlement screen | Pre-filled with the payee and amount shown when the debtor tapped Pay via UPI; amount editable. Overpaying shows "You paid ₹100 more than you owed. You're now owed ₹100." (FR-21, FR-23) |
| Settlement screen | "Pay via UPI" on a Transfer row in a settle-up view (standalone Event or Group) | Exact amount, QR, per-app deep links, Mark as Paid (FR-21, FR-23) |
| Creditor QR view | "Generate QR" on a Transfer row where the viewer is owed | Presentation-friendly QR for that exact amount, with no payment control. A live status reads "Waiting for Priya to mark this paid…", then "Priya marked ₹847 paid ✓". Replaced by "Add your UPI ID to get paid" when the viewer has no UPI ID (FR-26) |
| Guest settlement page | Guest link (WhatsApp/SMS, no login) | Same settlement layout plus a context line naming the standalone Event or the Group, no account needed. If the payee has no UPI ID: "Ask {name} how to pay" (never a phone number). If the guest is owed money instead, an information-only list of who owes them and what has been marked paid (FR-22, FR-23) |
| Profile / Account | Bottom tab bar | One UPI ID (add/edit any time, with the hint "Find it in your UPI app under Profile. It looks like name@bank."), the opt-in toggle "Let people pay me at my phone number" (off by default), account details, sign out, delete account (FR-2, FR-3, FR-7) |
| Claim a guest profile | "Use the app to keep track of this yourself" on a guest link (then sign up or log in), or Profile → Claim a guest profile (enter claim code) | "Ary added you as 'Karan' in Goa Crew. Is this you?", listing every Event and Group covered. After confirming: "Waiting for Ary to approve." The Stub's creator gets an approval prompt showing the claimant's name and masked number; once approved, the Stub is linked to the account. Decline or rejection changes nothing (FR-18, FR-19) |

Bottom tab bar, four tabs: **Home / Groups / Events / Profile**. No drawer, no secondary nav. Modal/sheet stacks one level deep — e.g. Add expense can open Add participant inline, but never a third layer on top of that.

→ Visual references: [Home + Settlement](mockups/home-and-settlement.html) · [Split by Items entry](mockups/split-by-items.html) · [Group detail](mockups/group-detail.html) · [Final settle-up view](mockups/final-settle-up.html). All other IA surfaces are spine-only by deliberate choice — no mockup, built from the tables below. This spine wins on conflict with any mockup; a mockup is a visual/layout cue, not the interaction contract.

## Voice and Tone

Microcopy only. Brand voice and aesthetic posture live in `DESIGN.md`.

| Do | Don't |
|---|---|
| "You owe Ary ₹847." | "Uh oh, you still owe Ary! 💸" |
| "Saved." | "✓ Expense logged successfully!" |
| "No UPI ID set — others can't pay you until you add one." | "Oops! You're missing something important." |
| "Event closed by Ary. No more expenses can be added." | "This event is officially locked forever!" |
| "No groups yet." | "Looks like it's a little empty here..." |
| State the fact, then (if relevant) the one thing the user can do about it. | Apologize, hedge, or add exclamation marks to routine states. |

Money amounts are always stated in full (₹847, never "~₹850" or rounded display) — precision is part of trust here. Status language ("you owe" / "you're owed" / "settled up") is fixed vocabulary, never varied for flavor.

## Component Patterns

Behavioral. Visual specs (color, radius, shadow, type scale) live in `DESIGN.md.Components` — referenced here by token name only.

| Component | Use | Behavioral rules |
|---|---|---|
| Balance row (`{components.list-row}`) | Home digest, Groups list, Group detail, Event detail | Flat list row (no card boundary), hairline divider between rows. Tap opens the relevant detail (Group/Event/Settlement). Status conveyed by typography treatment (weight/underline/italic) tied to `{colors.success}` / `{colors.danger}` / `{colors.text-secondary}` — never a pill/badge shape. Status text label always present alongside color (e.g. "you're owed", "you owe", "settled up") so meaning never depends on color alone. |
| Split-method selector | Add expense entry point | Two-way choice, People vs Items, shown once per expense before any entry fields render. Switching after partial entry discards that entry's fields (fresh start, no silent carry-over of mismatched shapes). |
| Amount field (People split) (`{components.text-field}`) | Split by People | Custom-amount mode: user enters amounts for all participants except the last; last participant's field is read-only and auto-computed as the remainder. Running total updates live as each amount is entered (FR-12). Even-split mode: single total field, amounts computed and shown per participant, remainder from indivisible totals silently absorbed into the payer's own share, not distributed. |
| Per-person note field (`{components.text-field}`) | People split, per participant | Optional single-line note attached to that participant's amount, shown to them wherever their balance appears (FR-13). |
| Item row (name/amount: `{components.text-field}`, avatars: `{components.avatar}`) — [mockup](mockups/split-by-items.html) | Split by Items | Name + amount entry per line item. Below each item, a row of participant avatars. Tapping an avatar toggles that person's inclusion in the item (on/off) — no drag, no long-press, single tap per avatar (FR-15). Included avatars are visually distinguished from excluded ones per `{components.avatar}` (DESIGN.md). |
| Item split-amount mode | Per item, once ≥1 avatar is toggled on | Evenly (default) or Custom, matching the same auto-fill-last-participant + payer-absorbs-remainder rule as the People split. |
| Tax/charges block | Split by Items, after all line items entered | Three-way choice: Evenly, Split by Contribution (auto-computed, proportional to each participant's own item subtotal — read-only once selected), Custom (manual per-person entry, same remainder rule). The same block takes an optional discount (a negative charge, split by the same three methods) and an optional Bill total; if entries don't match the Bill total, an "Unaccounted ₹40" line appears and must be split or the entries fixed before saving (FR-16). |
| Add-participant search (`{components.text-field}`) | Add participant (Event or Group) | As the user types a name or number, a dropdown suggests only people they already share a Group or Event with. Anyone else is found only by a complete 10-digit number, which shows at most one match as name plus masked number ("Karan · •••••• 4321"). Partial numbers never surface strangers. No device-contacts access. If there's no match, the field offers "Add as guest", which opens Guest Stub creation (name required; no phone field) (FR-9, FR-17). |
| Guest Stub marker | Anywhere a participant appears in a list | Distinguished from a registered User by a typography treatment (not a badge/pill) — italic `{typography.item-meta}` label — plus, for members, a "Share link" action (OS share sheet or copy) and the Stub's UPI ID field with "UPI ID added by {name} · {date}". The claim code, with copy and replace buttons, is shown only to the Stub's creator (FR-17, FR-18, FR-22). |
| Paid by selector | Add expense (People and Items), above the split | Defaults to the person logging; tap to pick any participant, including Guest Stubs (FR-12, FR-17) |
| Remove / leave controls | Event participant list (creator), Group member list (creator; "Leave group" for self) | Shown only when allowed: remove from an Event only if the person appears in no record; leave or remove from a Group only at a ₹0 Group balance. Otherwise hidden, with a one-line reason on tap (FR-4, FR-9, FR-28) |
| Settlement module | Settlement screen, Guest settlement page | Fixed layout: exact amount header → QR code (client-generated, standard UPI QR) → row of per-app deep-link icons (GPay/PhonePe/Paytm; only apps that passed the pre-build link test; hidden on desktop, where the QR is the primary action) → Copy UPI ID · Copy amount · Save QR image (always shown) → Mark as Paid action. Tapping a deep-link icon hands off to that app with payee UPI ID, amount, and note pre-filled; tapping the QR area does nothing (it's scanned by another device, not tapped). Save QR image supports paying from the same phone via the UPI app's "scan from gallery" (FR-21, FR-22). |
| Mark as Paid / Mark as received / Write off | Transfer row and Settlement module (debtor: Mark as Paid); Transfer row (creditor: Mark as received, Write off) | Manual, user-initiated only — the app cannot verify payment. One side's action is enough. Duplicate check: a second matching record within 24 hours asks "Priya already marked ₹847 paid 2 min ago. Same payment?" (Yes, same payment / No, a different payment). For a Guest Stub or former member, the registered person on the other side acts; rows with no registered party show controls to the scope's creator. No control exists on the guest's page (FR-23, FR-28, FR-30). |
| Primary action button | New Group, New Event, Save expense, Mark as Paid, UPI app tiles | Reserved for the single committing action on a surface — the tactile/modular treatment (`DESIGN.md` asymmetric-corner + shadow tokens) marks "this changes something real," never used for navigation-only taps. |
| Event status header | Event detail | Shows open/completed state as a fact ("Open" / "Closed by {creator} on {date}", plus "Reopened by {creator} on {date}" when applicable), not a colored pill. The creator sees "Close event" while open and "Reopen event" while closed; the close confirmation reads "No more expenses can be added. You can reopen it later." When completed, all expense-entry affordances are hidden/disabled, not just visually muted (FR-10). Note: "closed"/"close" is the user-facing verb and copy throughout this spine; "completed" is the PRD Glossary's internal state name for the same thing — same concept, register differs by audience. |
| Settle-up view — [mockup](mockups/final-settle-up.html) | Standalone Event detail, at any time (labelled provisional while open, final once closed); Group detail via "Settle up". Events inside a Group have no settle-up view of their own. | Recalculated from current balances, net of recorded Payments, every time it opens; never a saved list. When every balance is ₹0 it shows "Settled up" and no rows. Lists specific transfer pairs, not just a net number per person — e.g. "Priya pays Ary ₹847," "Rohan pays Ary ₹210" — one row per transfer computed by the Net Settlement Engine's minimum-transfer result. Each row's action is role-based relative to the viewer, one button per row, never both: if the viewer owes in that pair, the row shows **"Pay via UPI"** (`{components.button-primary}` compact size), opening the Settlement module for that pair (QR + per-app deep links + Mark as Paid); if the viewer is owed in that pair, the row shows **"Generate QR"** instead — a presentation-friendly view of their own UPI QR for that exact amount, meant to be shown to the debtor to scan in person. The creditor's QR view has no app icons; it has a "Mark as received" control so the creditor can record the payment once the debtor has paid. If the viewer is neither party in a given pair (e.g. Ary viewing "Sana pays Priya" when he's settled up with both), that row shows no action button at all — plain informational text only (FR-24, FR-26). |
| Group "Settle up" action — [mockup](mockups/group-detail.html) | Group detail | On-demand only — the everyday Group detail view stays a quick per-member net balance row, not a transfer list. Tapping "Settle up" calculates and reveals the Group's transfer pairs, with the same row format and role-based Pay via UPI / Generate QR pattern as the standalone Event settle-up view. The calculation covers every Event in the Group, open or closed, and every recorded Payment. This is the only place to pay for Events inside a Group (FR-25). |
| Delete account (`{components.button-danger}`) | Profile | Single "Delete account" action, tactile/modular treatment (a destructive action, not a navigation tap). Opens a plain confirmation step stating the consequence in full before any button is enabled: "Your account will be deleted. Your first name will stay in past Groups and Events others can still see, shown as '{first name} (left)'. Your phone number and UPI ID will be removed. This can't be undone." If the user has open balances, they are listed first: "You still owe ₹500 in Goa Crew. Deleting your account won't cancel it — others will still see it." No soft "are you sure" without content; the confirmation IS the content (FR-7). |

## State Patterns

| State | Surface | Treatment |
|---|---|---|
| Unauthenticated cold open | Sign up / OTP | Phone entry first; OTP screen only after a number is submitted. Invalid/expired OTP: "That code didn't work. Resend?" — resend re-enables after a short cooldown, no silent retry limit shown as an error wall. After 3 codes in 10 minutes: "Too many codes requested. Try again in a few minutes." If the daily SMS cap is hit: "Sign-up is busy right now. Try again later." (FR-1). |
| No UPI ID set | Profile, and anywhere the user would otherwise be shown as payable | "No UPI ID set — others can't pay you until you add one." User can still fully participate (be added, owe, pay others) — the gap only blocks others paying *them* (FR-3). When they are owed money, Home adds "You're owed ₹600, but people can't pay you by UPI until you add a UPI ID." and their Generate QR is replaced by "Add your UPI ID to get paid" (FR-26, FR-27). |
| Payee has no UPI ID | Settlement module (debtor side) | Amount plus "{Name} hasn't added a UPI ID. Pay another way (cash, or ask for their UPI ID), then tap Mark as Paid." No QR, no app icons; Mark as Paid stays. If the payee opted in to phone payments: their phone number and the amount, each with a copy button, plus "Open any UPI app → Pay to phone number." (FR-21). |
| Cold load / fetching | Home, Groups, Events (initial data fetch) | Plain loading indication while balances/lists load — no skeleton animation implying content shape that isn't there yet; a simple, static loading state consistent with the "no decorative animation on load" interaction rule. |
| Empty Groups | Groups tab | "No groups yet." Single primary action to start one. |
| Empty Events | Events tab | "No events yet." Single primary action to create one. |
| Empty Home digest | Home tab | Nothing needs attention — no open balances, no events awaiting close-out. Plain statement, not styled as a celebratory zero-state. |
| Group with zero Events | Group detail | Net balance shows ₹0 with no per-member breakdown — not an error state, just the honest empty case (a Group can exist before any Event is logged against it, FR-4). |
| Event open | Event detail | Add-expense entry point visible and enabled. Balances shown are live; a standalone Event's settle-up is labelled provisional. Paying is already possible. |
| Event completed | Event detail | Add-expense entry point hidden. A standalone Event's settle-up is labelled final; paying works exactly as before close. Closing changes no balance. Only the creator sees "Close event" (while open) and "Reopen event" (while closed) (FR-10). Never closed automatically. Reopening restores the add-expense entry point and returns a standalone settle-up to provisional. |
| Awaiting close-out | Home digest (creator only) | Open Event with no new expenses for 7 days: "Goa Dinner: no new expenses for 7 days. Close it?" with a link to Event detail (FR-27). |
| Settled | Standalone Event settle-up, Group detail | Every balance is ₹0: plain "Settled up" statement, no Transfer rows, nothing to mark. Shown automatically, including when balances cancel out with no Payment at all. |
| Editing or deleting a logged expense | Event detail → existing expense row | Allowed only while the Event is open, and only for whoever logged it, whoever paid it, or the Event creator; others don't see the edit/delete controls. No "are you sure, someone already saw this" gate. After an edit the row shows "Edited by {name} · {date}" to every participant. A deleted expense leaves a one-line record in its place: "Rahul deleted 'Groceries ₹1,500' · 20 Dec" (FR-11, FR-28, FR-29). |
| Left member | Group detail and Home, for someone who left | They don't see new Events. If their Group balance becomes non-zero again, Home and the Group show their balance and own Transfer rows until it's ₹0 (FR-4, FR-27) |
| Guest Stub — claimed | Anywhere the former Stub appears | "Karan (guest) is now Karan's account." shown to everyone in the affected Events/Groups. The Stub's creator sees "Undo claim", which reverts it to a guest with new links and a new code (FR-19). |
| Guest link replaced | Stub row (member view) | After "Get a new link", the old link shows the invalid-link state; a fresh link and claim code are ready to share (FR-18, FR-22). |
| Guest Stub — deletion-eligible vs persistent | Group/Event member management | A Stub with no uncleared balance and no Group membership becomes eligible for deletion (surfaced as a cleanup option, not auto-deleted silently); a Stub in any Group, or with any uncleared balance, persists with no deletion option shown (FR-20). |
| Former member (account deleted) | Any Group/Event/Expense list | Shown as "{first name} (left)" in place of their name. Past amounts and history remain intact and visible to remaining participants. Transfers with them stay; the other side can Mark as Paid or Mark as received. Not searchable or addable (FR-7). |
| Settlement — pending | Settlement module, balance rows | Owed/owe language + typography treatment as in Component Patterns; no automatic status, since there is no payment verification. |
| Settlement — paid | Settle-up view, balance rows | The moment a Payment is recorded (Mark as Paid, Mark as received, Record a payment or Write off), balances update and the Transfer row shrinks or disappears. No confirmation step except the duplicate check. Whoever could record it can undo it from the payment history; the Transfer then reappears. |
| Offline / network failure | Any write action (save expense, mark as paid, close event) | Action does not silently succeed. Plain inline message ("Couldn't save — check your connection.") with a retry on the same action; no toast that disappears before the user could act on it. |
| Invalid/expired Guest settlement link | Guest settlement page | Plain statement, not a generic browser error: "This link isn't working — ask whoever sent it to share a new one." No account, no retry-login, since the page never required one; the only recovery path is getting a fresh link from the sender. |

## Interaction Primitives

- **Tap to act.** No hover-dependent affordances — this is mobile-browser-first; any control must be reachable and legible without a pointer hover state.
- **Avatar tap-to-toggle** is the one micro-gesture unique to this product: tapping a participant's avatar under a line item toggles their inclusion for that item. No drag, no multi-select gesture, no long-press — it must be discoverable by a first-time user with no onboarding tour.
- **Bottom tab bar** is the only primary navigation; it is persistent and thumb-reachable on every authenticated surface.
- **Deep-link handoff**: tapping a UPI app icon leaves the browser tab (app switch or app-open); returning is via the OS/browser back gesture, not a custom "return to app" flow — the app makes no assumption about what happens in the external app.
- **QR is display-only** — it is generated and shown for another device/camera to scan; it is never a tappable or scannable-by-self control.
- **No swipe gestures** are defined for MVP (no swipe-to-settle, no swipe-to-delete) — every state change is an explicit tap on a labeled control.
- **Banned:** push-notification re-engagement (not feasible from a pure web app, and not the product's posture even once it were), decorative animation on load, infinite scroll on list surfaces (Groups/Events are bounded, real lists — plain scroll, no pagination gimmicks needed at this scale). (Visual bans — pill/badge shapes, gradients, etc. — live in `DESIGN.md`'s Do's and Don'ts.)

## Accessibility Floor

Behavioral. Visual contrast values live in `DESIGN.md` (palette already checked for AA text contrast).

- WCAG AA baseline across every surface, including the public, no-login Guest settlement page (it is often a stranger's first and only contact with the product — it must not assume familiarity or a screen reader-free context).
- Tap targets ≥ 44px on every interactive element, including individual avatar-toggle targets in the item-assignment row — these are small by nature and must not shrink below the floor even when many participants are shown per item.
- Status is never color-only: every "you owe / you're owed / settled" state carries a text label, not just a color or typography flourish, so it reads correctly under grayscale, color-blindness, or screen-reader traversal.
- Visible focus states on every interactive element (buttons, avatar toggles, tab bar items, form fields).
- Readable font sizes at default browser zoom; layout must not truncate or overlap at larger zoom levels (no formal audit process for this hobby-stakes build, but nothing may block basic browser zoom/reflow).
- Tab order (keyboard/assistive) follows visual reading order on every surface, including the item-assignment avatar row (left-to-right, top-to-bottom) and the settlement module (amount → QR → app icons → Mark as Paid).
- No formal accessibility audit is planned for MVP — this is a floor enforced by discipline during build, not by process.

## Responsive & Platform

Mobile-browser-first is the only designed target for MVP — there is no separate desktop layout in scope. The app must still function (not necessarily be optimized) at wider viewports, because two flows put a URL in front of people on whatever device they happen to be using:

- The Guest settlement link (FR-22) is shared via WhatsApp/SMS and may be opened on a desktop browser (e.g. WhatsApp Web) as often as on a phone — the settlement module must remain legible and usable un-optimized at that width, not break.
- Any authenticated surface opened in a desktop browser tab must not error out or block the user — it renders the same mobile-first layout, simply unconstrained to a narrower column, rather than a bespoke desktop IA.

No native app, no platform-specific gesture set (no iOS/Android parity concerns) — this is one web surface.

## Key Flows

### UJ-1 — Ary logs a restaurant bill, split by items, inside a group

1. Ary opens the Events tab and taps the primary action to create a new Event.
2. He attaches his existing Group — all regular members are auto-added as Event contributors (FR-6).
3. One friend at dinner, Karan, has no account. Ary opens Add participant and taps **Add as guest**, typing just the name "Karan". Because the Event is in a Group, he picks **Add them to the Group too** (FR-9, FR-17).
4. He chooses **Split by Items** on the split-method selector.
5. He manually enters each line item from the bill: name + amount, one row at a time (FR-14).
6. For the pizza, he taps the avatars of the people who shared it, toggling each on; he picks **Custom Split** for that item and enters uneven amounts reflecting who ate more, leaving the last person's share to auto-fill as the remainder (FR-15).
7. For every other item, he leaves the default evenly-split assignment.
8. For tax/extra charges, he picks **Split by Contribution** — the app computes each person's share proportional to their own item subtotal automatically (FR-16).
9. He finishes logging.
10. **Climax:** The Event appears on every participant's app the instant logging finishes — each person, the next time they open the app themselves (no push notification exists to tell them), sees their exact owed amount waiting on Home and in Event detail.
11. **Resolution:** Once all the bills are in (or when Home prompts him after 7 quiet days), Ary opens Event detail and taps "Close event." Only he, as creator, has that control. Once closed, no further expenses can be added. Because the Event is in a Group, settling happens in the Group's settle-up, before or after close (FR-10, FR-25).

Failure: if Ary backs out mid-entry, nothing is saved — expenses only exist once explicitly saved; there's no draft-recovery state to design for at MVP scope.

### UJ-2 — Priya settles her share of the dinner

1. Priya, unprompted (no push notification exists), opens the app herself sometime later.
2. Home shows she owes money in the Group; she taps into it and opens the Group's settle-up, where a row reads "Priya pays Ary ₹847". That is her whole balance with the Group; here the dinner is its only expense.
3. She taps **Pay via UPI** on that row, opening the Settlement screen.
4. It shows the exact amount, a scannable UPI QR code, and separate icons for GPay/PhonePe/Paytm (FR-21).
5. She taps the GPay icon, deep-linking into GPay with Ary's UPI ID, the amount, and a note pre-filled.
6. She pays inside GPay, then returns to the browser tab (own back gesture, no app-orchestrated return).
7. **Climax:** She taps **Mark as Paid** herself on the Settlement screen — deliberately manual, since the app never processes or can verify the payment (FR-23).
8. **Resolution:** Her Payment is recorded and her Transfer row disappears. Ary opens the app later and sees the Group balances updated; once every balance is ₹0, the Group shows "Settled up."

Failure: if she closes the tab without tapping Mark as Paid, her balance stays "you owe" indefinitely — there is no reminder, since there's no notification channel; the state simply waits for her next visit.

### UJ-3 — The guest without the app settles via a shared link

1. Ary shares Karan's guest link with him outside the app entirely (WhatsApp/SMS).
2. The friend opens it on their own phone — no login, no account.
3. It's the same Settlement module layout as UJ-2 (QR + per-app deep-link icons), with context copy up top: "You owe Ary ₹300 in Goa Crew" (FR-22).
4. **Climax:** They pay via whichever UPI app they already have, using the same deep-link handoff pattern.
5. **Resolution:** Since a Guest Stub has no account to log back into and confirm anything, there is no Mark as Paid control on this public page for them. Ary, who is owed on the guest's Transfer, returns to the app and taps "Mark as received" on that row (FR-23). If Karan later wants to track things himself, he taps "Use the app to keep track of this yourself" on the same page, signs up, and Ary approves the claim (FR-19).

Failure: if the friend never pays and Ary never manually marks it, the Stub persists indefinitely — it's ineligible for deletion while it carries an uncleared balance (FR-20).

### UJ-4 — Rahul checks his overall tab with a friend group

1. Rahul, part of a recurring dinner/trip group, opens the Groups tab (exhaustive list, not the curated Home digest).
2. He taps into that Group, landing on Group detail.
3. **Climax:** Instead of scanning individual Events, he sees one aggregate net number — what he owes or is owed across every Event ever logged with that Group, the sum of his balances across all the Group's Events and Payments, independent of any single Event's open/completed state (FR-5).
4. He can drill into the Group's Event list from the same surface if he wants the per-Event detail, but the aggregate is the headline, not a list he has to total himself.
5. **Resolution:** If he wants to actually settle up rather than just check the number, a "Settle up" action reveals the Group's transfer pairs, calculated live from current balances. It uses the same "who pays whom" format as a standalone Event's settle-up (FR-25).

Failure: a Group with zero Events logged shows a net of ₹0 with no per-member breakdown — not an error state, just the honest empty case (FR-4 confirms a Group can exist with no Events yet).

### UJ-5 — Divya logs a cab ride, split by people, standalone

1. Divya pays for a cab home with three roommates after a night out — a one-off, not worth wrapping in a Group.
2. She opens the Events tab and creates a new standalone Event (no Group attached).
3. She adds her three roommates as ad-hoc participants by picking them from the connected-people dropdown (they share another Group) — all three already have accounts, no Guest Stub needed (FR-9).
4. She chooses **Split by People** on the split-method selector, skipping itemization entirely.
5. She tries the even-split mode first: one total field (₹640), amounts computed and shown per participant instantly as she types the total.
6. She switches to custom: she knows one roommate got dropped off first and owes less, so she enters that person's amount manually, then a second and a third person's; the last (fourth) participant's amount auto-computes as the remainder, so all four always sum exactly to ₹640 (FR-12).
7. She adds a one-line note to the shorter fare — "dropped off first" — visible to that person alongside their amount (FR-13).
8. She finishes logging.
9. **Climax:** All three roommates see their share the next time they open the app — no itemization to review, just a flat per-person amount and her note.
10. **Resolution:** She leaves the Event open; it's casual enough that she doesn't bother closing it out formally, and nothing forces her to.

Failure: if her custom amounts plus the auto-computed remainder would produce a negative or nonsensical last-person share (e.g. she over-enters the first three amounts past the total), the field blocks submission rather than showing a negative amount — same guardrail as the Split by Items remainder rule.
