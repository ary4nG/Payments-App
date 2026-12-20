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

## Data model sketch

Updated from the original brainstorm to reflect the Group/Event/Stub distinctions surfaced in this PRD session:

- `User` — has UPI ID(s), phone number.
- `GuestStub` — phone number (optional), linked invite status, convertible to `User`.
- `Group` — persistent; has members (`User` | `GuestStub`); has many `Event`s; exposes aggregate net balance per member.
- `Event` — belongs to zero or one `Group`; has participants (`User` | `GuestStub`); has many `Expense`s; status: open | completed; creator reference (only creator can complete).
- `Expense` — belongs to an `Event`; amount, payer, split type (by-people | by-items), participants + per-participant amounts, optional per-participant note.
- `LineItem` — belongs to an `Expense` when split type is by-items; name, amount, assigned participants, split method.
- `Payment` — the only settlement record (PRD 2026-12-20 ledger revision). Fields: scope (the standalone `Event`, or the `Group` for Group-nested Events), from_participant, to_participant (`User` | `GuestStub`), amount, marked_by (participant), marked_at. Created by Mark as Paid. Never rewritten when expenses change.
- **Balance** (derived, not stored) — per participant per scope: paid for others − own shares + Payments made − Payments received.
- **Transfer** (derived, not stored) — Net Settlement Engine output, recalculated from Balances on every settle-up view with a deterministic tie-break. Replaces the earlier persisted `Settlement` entity. The `method` field was dropped because the app can't know which app or QR was actually used.

## Carried forward from original brainstorm (context, not re-litigated this session)

- One-line pitches: "Split bills and settle them in one app — no switching, no chasing, no awkwardness" (users) / "We fix the broken handoff between expense tracking and settlement" (investors) / "Minimal expense-sharing app with UPI deep-link settlement, net balance optimization, and a social acknowledgment layer" (developers).
- Post-MVP roadmap idea not restructured this session: opt-in on-device UPI/SMS auto-detection.
