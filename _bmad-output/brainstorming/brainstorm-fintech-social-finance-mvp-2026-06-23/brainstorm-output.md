# Brainstorm Output — Social Finance MVP
**Date:** 2026-06-23 | **Mode:** Creative Partner | **Techniques:** JTBD → SCAMPER → Convergence

---

## Product Vision

> *"A social expense app where splitting bills and settling them is one seamless experience — no app-switching, no manual entry, no awkwardness."*

### The Core Problem
Expense-sharing apps like Splitwise are excellent at **tracking** shared expenses, but settlement happens *outside* the app — in a separate payment app, with a manually typed amount, to a manually found UPI ID. This creates friction at the exact moment the user is most motivated to settle: right after a trip ends or a bill is paid.

**The insight:** The problem isn't expense tracking. The problem is that tracking and settling are two disconnected workflows. This product makes them one.

### What We Are (and Are Not)
- ✅ A shared expense tracker with a clean, minimal UX
- ✅ A UPI-assisted settlement orchestrator (deep links to GPay/Paytm/PhonePe)
- ✅ A lightweight social layer that makes financial interactions feel human
- ❌ Not a payment processor or wallet — we never touch money
- ❌ Not a feature-heavy enterprise tool — simplicity is the product

---

## Jobs To Be Done — The 5 Core Jobs

| # | Job Statement | Who |
|---|---|---|
| **1** | *"When I've just paid a big shared bill, I want to collect my share without chasing anyone, so I can stop mentally carrying the burden of being the person who paid."* | The payer |
| **2** | *"When I'm splitting bills on a trip, I want to track AND pay in one place without app-switching or clunky UX, so I can settle everything without friction."* | The tripper |
| **3** | *"When a group expense is done, I want the minimum number of transfers needed to settle everyone — not 6 separate payments — so the whole thing closes cleanly."* | Everyone |
| **4** | *"When I owe someone money, I want to pay the exact pre-calculated amount instantly with no manual entry, so settling feels like one tap."* | The debtor |
| **5** | *"When I don't have the app, I still want to be able to pay my share via a QR code or link, so I don't need to install anything just to settle a ₹300 bill."* | The guest |

---

## MVP Feature Set

### 1. Group Expense Tracking (Core)
- Create groups (trip, household, event, etc.)
- Log expenses: amount, description, payer, participants
- Split types: equal, custom amounts, percentage
- Running balance — who owes whom, at a glance
- **UX principle:** No feature overload. Every screen has one job.

---

### 2. UPI-Assisted Settlement
The killer differentiator. We don't process payments — we orchestrate them.

**Flow:**
```
App shows: "You owe Rahul ₹847 for Goa Hotel"
         ↓
   [ Pay via UPI ] — one tap
         ↓
  Opens GPay / PhonePe / Paytm with:
    • Payee UPI ID: pre-filled (rahul@okicici)
    • Amount: pre-filled (₹847)
    • Note: pre-filled ("Goa Trip - Hotel")
         ↓
  User authenticates in UPI app
         ↓
  Returns to app → marks expense as settled
```

**Why this works:**
- Zero payment license or compliance overhead — we never hold money
- Pre-filled amount + payee eliminates the #1 friction point
- Works with every UPI app the user already has

---

### 3. Guest Settlement via UPI QR Code
Settle without installing the app.

- Payer generates a **UPI QR code** for any outstanding balance
- QR encodes: payee UPI ID + exact amount + description
- Any UPI app can scan and pay it
- Payer manually confirms settlement in-app (auto-confirm via webhook is post-MVP)
- Every QR shared is also a product discovery moment

---

### 4. Net Settlement Engine
Minimum transfers to close a group.

- Calculates the **fewest transfers** needed to settle all balances
- Example: A→B, B→C, C→A (3 transfers) becomes A→C (1 transfer)
- Presented as a clean "Settle Up" flow — who pays whom and how much

---

### 5. Social Acknowledgment Layer
Makes financial interactions feel human, not clinical.

- **Expense reactions:** Members react (👍) to acknowledge they've seen and accepted a logged expense
- **Settlement celebration:** Subtle "✅ Raj settled up" moment visible to the group
- **Soft nudge button:** One gentle in-app reminder — not a repeated alarm, not an awkward text
- **Design principle:** Warm, not aggressive.

---

### 6. Flexible Expense Logging
No strict flow — log before or after payment.

- Log an expense before paying ("I'm about to pay the hotel — splitting with group")
- Or log after ("I just paid for dinner")
- Supports forward and retrospective entry

---

## Post-MVP Roadmap

| Feature | Why Deferred | Notes |
|---|---|---|
| **Trip / Event Wallet** | Needs the base ledger first | A closed "event" that auto-settles when marked complete |
| **UPI/SMS Auto-Detection** | Privacy concerns | Revisit with fully opt-in, on-device-only model |
| **Auto-confirm settlement via UPI webhook** | Requires UPI API/banking partnership | Would auto-mark settled when payment is detected |

---

## Out of Scope (with Reasoning)

| Feature | Decision | Reasoning |
|---|---|---|
| **Pre-split mode** | ❌ Not in scope | Redundant with flexible logging; tips/taxes make amounts unpredictable |
| **Auto-import from UPI/SMS** | ❌ Not in MVP | Requires monitoring personal financial data — privacy concern |
| **In-house payment processing** | ❌ Never in scope | Regulatory overhead (RBI PA license), liability. UPI deep-link achieves the same UX outcome |
| **Splitwise feature parity** | ❌ Anti-goal | Simplicity IS the product |

---

## Technical Architecture Notes

### Payment Model
- **UPI Intent / Deep Link** — `upi://` scheme on Android, equivalent on iOS
- Pre-populate: `pa` (payee UPI ID), `am` (amount), `tn` (note), `cu` (INR)
- **No payment gateway needed** for MVP
- **Settlement confirmation:** Manual for MVP (user taps "Mark as Paid" after UPI)

### QR Code
- Standard UPI QR (BharatQR / NPCI spec) — interoperable with all UPI apps
- Generated client-side for MVP

### Data Model (High-Level)
- `User` → has UPI ID(s)
- `Group` → has members, expenses, net balances
- `Expense` → amount, payer, participants, split amounts, status
- `Settlement` → from_user, to_user, amount, method (UPI/QR), confirmed

---

## One-Line Pitches

| Audience | Pitch |
|---|---|
| **Users** | "Split bills and settle them in one app — no switching, no chasing, no awkwardness." |
| **Investors** | "We fix the broken handoff between expense tracking and settlement — a gap 100M+ UPI users in India face daily." |
| **Developers** | "Minimal expense-sharing app with UPI deep-link settlement, net balance optimization, and a social acknowledgment layer." |

---

*Next step: Create PRD → Architecture → Sprint Planning*
