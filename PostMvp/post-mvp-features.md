---
title: Post-MVP Feature Backlog
source: Consolidated from PRD (prd-paymentCl-2026-07-05), original brainstorm-output.md, and addendum.md
created: 2026-07-05
updated: 2026-07-05
---

# Post-MVP Feature Backlog

Features and fixes deliberately deferred past the MVP, kept here so they aren't lost. Not prioritized/ordered beyond the top item, which was raised as an immediate known gap during PRD discovery.

## 1. Expense-edit reconciliation after settlement

**Gap:** MVP's FR-8 allows editing a logged Expense at any time before its Event is closed, with no restriction. Since settlement is manual (no payment verification — see PRD §4.7 Notes), there's a real inconsistency risk: a participant marks their share paid, then the payer edits the expense and changes that participant's amount. The paid amount and the new "owed" amount silently diverge with no record of what happened.

**Proposed direction (discussed, not built into MVP):** Don't silently overwrite an amount once someone has marked it paid. Instead, edits to an already-settled participant's share should surface as a visible delta/adjustment (e.g. "Priya paid ₹500 for her original share; the bill was corrected to ₹600, so ₹100 more is now owed") rather than mutating the number underneath a completed payment. Pair with a warning at edit time when the participant being edited has already marked paid.

**Why deferred:** Requires an adjustment/delta data model rather than a simple mutable amount field — meaningfully more complex than the rest of MVP's editing behavior. MVP ships with the simpler (riskier) always-editable behavior and this gap accepted as a known limitation for v1.

## 2. OCR itemized bill scanning

Automatic line-item extraction from a photographed bill, feeding directly into Split by Items instead of manual entry. Flagged during PRD discovery as the single most-requested "nice to have." Revisit first among the deferred items if timeline permits a v1.1.

## 3. Native mobile apps (Android / iOS)

MVP is web-only. Native apps unlock two things that are currently blocked: push notifications, and (on Android) UPI intent callback-based automatic settlement verification (see item 5).

## 4. Push notifications

Depends on native apps (item 3) — not achievable from a pure web app. Would close the current gap where debtors have to manually open the app to discover they owe something.

## 5. Automatic settlement verification

Two paths considered and both rejected for MVP:
- **Native-app UPI intent callback** — viable only once a native Android app exists (item 3); not available on iOS or from a web app.
- **Payment aggregator webhook** (e.g. Razorpay/Cashfree Payment Links) — rejected outright, not just deferred, since money would flow through a merchant account the app controls, contradicting the "never a payment processor" positioning. Would need to be revisited as a conscious reversal of that stance, not a default next step.

## 6. UPI / SMS auto-import (opt-in only)

Auto-detecting expenses from UPI or SMS payment notifications, with a one-tap "add to group" action — eliminates manual entry entirely. Ruled out of MVP for privacy reasons (monitoring personal financial data). Only revisit under a fully opt-in, on-device-only model that never transmits raw SMS/notification content off-device.

## 7. Social acknowledgment layer

Present in the original brainstorm, cut from this PRD's scope entirely (not just deferred) as a simplicity call:
- Expense reactions (acknowledge you've seen a logged expense)
- "Settled up" celebration moment visible to the group
- Soft, non-repeating nudge reminder button

## 8. Webhook-based auto-confirm settlement via banking partnership

From the original brainstorm: would auto-mark a debt settled the moment payment is detected, via a formal UPI API / banking partnership. Distinct from item 5's aggregator-webhook path in that it implies a direct regulated integration rather than a third-party payment aggregator — still requires becoming party to a licensed payment relationship, so carries the same tension with the "never a processor" stance and needs deliberate reconsideration, not a default roadmap item.
