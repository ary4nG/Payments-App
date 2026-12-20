---
title: Post-MVP Feature Backlog
source: Consolidated from PRD (prd-paymentCl-2026-07-05), original brainstorm-output.md, and addendum.md
created: 2026-07-05
updated: 2026-12-20
---

# Post-MVP Feature Backlog

Features and fixes deliberately deferred past the MVP, kept here so they aren't lost. Not prioritized/ordered beyond the top item, which was raised as an immediate known gap during PRD discovery.

## 1. Edit warning and history after settlement

**Mostly resolved in MVP (PRD ledger revision, 2026-12-20).** Payments are now fixed-amount records, so editing an Expense after someone has paid no longer corrupts anything. The difference shows up automatically in Balances (e.g. "Priya paid ₹500; the bill was corrected to ₹600, so she owes ₹100 more").

**Also in MVP (permissions revision, 2026-12-20):** each Expense shows who last edited it and when.

**What's still deferred:** a warning at edit time when an affected participant has already paid, and a full edit history (every change, not just the last one).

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

## 9. Netting across standalone Events with the same person

**Gap:** In MVP, balances cancel out only inside a Group. If A owes B ₹300 from one standalone Event and B owes A ₹300 from another, the app asks each to pay the other. The workaround is to put repeat splits in a Group, even a two-person one.

**Proposed direction:** A per-person view that combines balances from every shared standalone Event and Group and suggests one net payment, similar to Splitwise's per-friend balance. It needs a rule for which scopes a cross-scope Payment counts against.

## 10. Contact access (picker and sync)

**Deferred from MVP (2026-12-20).** Two levels were considered. (a) A one-at-a-time "Pick from contacts" button using the browser's Contact Picker API. It is available only in Chrome on Android and Samsung Internet, not Safari/iOS, desktop or Firefox, and fills just the chosen number. (b) Full address-book sync to find which contacts are on the app. Browsers can't do this, so it needs a native app, and it means storing non-users' phone numbers, which is a consent problem under India's DPDP Act 2023. Revisit (a) any time as a small convenience, and (b) only with a native app and an explicit opt-in.

## 11. Smaller deferrals from the PRD revisions (2026-12-20)

- **Multiple payers for one Expense:** the workaround is two Expenses.
- **Two-step payment confirmation:** both sides confirming before a Payment counts. MVP uses one side's mark plus undo.

## 12. "My pay QR"

One QR per person that shows each scanner their own amount. A standard UPI QR can't do this: it is fixed text read by the payer's UPI app, so it can't know who is scanning. It works only as a link into the app (`app/pay/ary`), scanned with the phone camera. A logged-in scanner then sees what they owe that person, with a pre-filled Pay via UPI button. Trade-offs: an extra step, the scanner must be logged in, and it must be scanned with the camera, not a UPI app's scanner. Deferred 2026-12-20; the per-row Generate QR covers in-person payments in MVP.
