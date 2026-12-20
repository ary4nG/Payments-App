# Addendum — Social Finance / UPI Settlement App

Depth that belongs to downstream architecture/UX work, not the PRD narrative itself.

## Settlement verification — options considered and rejected

Explored during PRD discovery, relevant to architecture when this comes up again (e.g. if native apps get built):

1. **Manual "mark as paid" (chosen for MVP).** Zero compliance overhead, consistent with "never touch money." Relies on honesty — acceptable for a social-trust context (friends splitting bills).
2. **Android intent callback.** On a *native* Android app, launching a `upi://pay` intent via `startActivityForResult` can return a response (status/txnId) from the UPI app. Some Indian apps use this. Not available from a web app (browsers can't reliably capture that callback), and not available on iOS at all. Revisit only once a native Android app exists.
3. **Payment aggregator webhook** (Razorpay/Cashfree Payment Links, etc.). Would give real confirmation, but money would flow through a merchant account the app controls, even briefly — contradicts the explicit "never a payment processor" positioning. Rejected, not just deferred. The original brainstorm's "webhook-based auto-confirm" idea only covers this aggregator path; a hypothetical direct UPI-API/banking-partnership version was never separately evaluated and remains a distant, unlikely idea, not an active roadmap item — see `/PostMvp/post-mvp-features.md` item 8.

## UPI technical mechanics (from original brainstorm, still valid)

- **UPI Intent / Deep Link** — `upi://` scheme on Android, equivalent handling on iOS via universal links / app-specific schemes.
- Pre-populated params: `pa` (payee UPI ID), `am` (amount), `tn` (note), `cu` (currency, INR).
- Per-app deep link icons (GPay/PhonePe/Paytm) mean resolving each app's specific URI scheme rather than relying solely on the generic `upi://` intent chooser — needed since the product shows individual app icons, not just one generic "Pay via UPI" button.
- **QR code**: standard UPI QR (BharatQR / NPCI spec), interoperable with all UPI apps, generated client-side.
- **Paying to a phone number (researched 2026-12-20).** NPCI's *UPI Number* lets a person receive money at their mobile number through the central NPCI mapper, from any UPI app's "pay to phone number" screen. It only works if the receiver has linked their number. The `upi://pay` link's `pa` field is defined as a UPI ID (VPA). No documented, reliable format puts a bare phone number there, and guessing `number@suffix` fails because the suffix depends on the person's bank or app. NPCI's 2026 direction is to mask phone numbers and default new users to username-style UPI IDs. Decision: the UPI ID stays the primary payment address; phone number is an opt-in, manual fallback (PRD FR-3, FR-21). Re-test during the deep-link spike. Sources: npci.org.in/what-we-do/upi-number; support.google.com/pay/india/answer/11428814.

## Pre-build deep-link test (PRD FR-21 assumption)

One day, first implementation task, before the settlement screen is built:
- **Devices:** Android phone (Chrome) and iPhone (Safari).
- **Apps:** GPay, PhonePe, Paytm, BHIM.
- **Link formats:** generic `upi://pay`; app-specific schemes (`tez://upi/pay`, `phonepe://pay`, `paytmmp://`); Android `intent://pay?...#Intent;package=...;end`.
- **Cases:** a real personal UPI ID as payee (not a merchant); amounts below and above ₹2,000; note field pre-filled; QR scanned from a second phone; "scan from gallery" with a saved QR image; a phone number in place of the UPI ID (phone-number payee re-check, PRD FR-3).
- **Output:** a per-app/per-platform pass or fail table. Apps that fail get no icon. A broad failure triggers the native-Android decision.

Context: almost all public integration docs cover merchant payments via gateways (Razorpay, PayU, Cashfree). NPCI's 2026 changes phase out manual-VPA Collect on mobile in favour of intent links, so app behaviour for P2P links from the web may differ.

## OTP delivery (PRD FR-1 assumption)

TRAI rules require every A2P SMS to Indian numbers, including OTPs, to use a DLT-registered sender ID and approved templates; self-registration normally needs a registered business entity. Options for architecture: a managed OTP provider that sends through its own DLT registration (some Indian vendors advertise this; verify), or Firebase phone sign-in (India DLT handling not confirmed in official docs found 2026-12-20). WhatsApp OTP needs Meta business verification, so it isn't simpler. SMS invites were removed from scope (guest claim via link or code), so OTP is the only SMS the app sends.

## Data model sketch

Updated from the original brainstorm to reflect the Group/Event/Stub distinctions surfaced in this PRD session:

- `User` — phone number (verified), upi_id (optional, at most one), pay_by_phone_opt_in (bool, default false), deleted_at. On deletion: phone, UPI ID, login and settings are erased; only first name is kept, displayed as "{first name} (left)" (PRD FR-7).
- `GuestStub` — name, upi_id (optional), claim_code (8-char random, visible only to the Stub's creator; replaceable), upi_id_set_by, upi_id_set_at, hidden_at (soft delete); no phone number. A claim is a separate `StubClaim` link (stub, user, status: pending | approved | rejected | undone, approved_by), resolved when Balances are computed; no records are rewritten. Can be an Expense payer. Claimed into a `User` via guest link or claim code (PRD FR-19); a claim is reversible by the Stub's creator.
- `GuestLink` — stub, scope (standalone `Event` or `Group`), token (long random), created_at, revoked_at. One active link per stub per scope.
- `Group` — persistent; creator reference (passes on like Event's); has members (`User` | `GuestStub`); has many `Event`s; exposes aggregate net balance per member.
- `Event` — belongs to zero or one `Group`; has participants (`User` | `GuestStub`); has many `Expense`s; status: open | completed; creator reference (only the creator can complete or reopen; the role passes on when the creator deletes their account, per PRD FR-7); status_history (closed/reopened by, at).
- `Expense` — belongs to an `Event`; amount, payer (Paid by), logged_by, last_edited_by, last_edited_at, deleted_by, deleted_at (soft delete, shown as a one-line record), split type (by-people | by-items), participants + per-participant amounts, optional per-participant note.
- `Charges` — per by-items Expense: tax/charges amount, optional discount (negative), optional bill_total, unaccounted amount, and a split method for each.
- `Membership` — participant in a Group or Event: added_at, left_at (Group left members keep visibility of their own Balance while non-zero).
- `LineItem` — belongs to an `Expense` when split type is by-items; name, amount, assigned participants, split method.
- `Payment` — the only settlement record (PRD 2026-12-20 ledger revision). Fields: scope (the standalone `Event`, or the `Group` for Group-nested Events), from_participant, to_participant (`User` | `GuestStub`), amount, kind (payment | write_off), recorded_by (participant), recorded_at, source (mark_paid | mark_received | record_payment | write_off), undone_by, undone_at. Created by Mark as Paid (editable amount), Mark as received, Record a payment, or Write off. A duplicate check (same pair, same amount, not undone, within 24h) asks before creating a second one. Never rewritten when expenses change. An undone Payment stops counting but stays in the payment history.
- **Balance** (derived, not stored) — per participant per scope: paid for others − own shares + Payments made − Payments received.
- **Transfer** (derived, not stored) — Net Settlement Engine output, recalculated from Balances on every settle-up view with a deterministic tie-break. Replaces the earlier persisted `Settlement` entity. The `method` field was dropped because the app can't know which app or QR was actually used.

## Carried forward from original brainstorm (context, not re-litigated this session)

- One-line pitches: "Split bills and settle them in one app — no switching, no chasing, no awkwardness" (users) / "We fix the broken handoff between expense tracking and settlement" (investors) / "Minimal expense-sharing app with UPI deep-link settlement, net balance optimization, and a social acknowledgment layer" (developers).
- Post-MVP roadmap idea not restructured this session: opt-in on-device UPI/SMS auto-detection.
