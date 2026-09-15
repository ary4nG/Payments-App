# PRD Quality Review — Social Finance / UPI Settlement App (prd-paymentCl-2026-07-05)

## Overall verdict
This is a solid hobby-stakes PRD: it has a real thesis (close the tracking→settlement handoff gap), honest non-goals, and named-protagonist journeys that visibly drive the feature set. The main weakness is done-ness clarity on the money-handling FRs — split validation, rounding, and the Net Settlement Engine's tie-breaking/precision behavior are underspecified, which is exactly the area a builder will hit ambiguity in first. Everything else (scope honesty, mechanics, glossary hygiene) is in good shape for the stakes.

## Decision-readiness — strong
Decisions are stated as decisions, not softened into "considerations." FR-23's manual-confirmation choice is backed by a named trade-off (`[NOTE FOR PM]`, §4.7, line 206: "confirmed as the only viable option given the web-only scope... and the explicit stance against becoming a payment processor/aggregator"), and the addendum documents two rejected alternatives with why (Android intent callback not available on web; payment-aggregator webhook rejected because it contradicts "never a processor"). §6.2's OCR line ("single most-requested 'nice to have' in discovery — revisit first if timeline permits a v1.1") is a real prioritization call, not a dodge. §8 Open Questions claims all prior questions were resolved into §4 — plausible given the FRs that visibly absorbed those decisions (FR-8 edit-after-settlement, FR-20 stub lifecycle), so this reads as genuine closure, not a rhetorical shortcut.

### Findings
None — this dimension needs no fixes.

## Substance over theater — strong
No persona theater: 5 JTBDs and 4 UJs, each with a named protagonist (Ary, Priya, guest, Rahul) that maps directly onto specific FRs via "Realizes UJ-X" tags — none are decorative. No NFR boilerplate ("must be scalable/secure") anywhere — the PRD simply omits an NFR section rather than padding one with adjectives, which is the right call at this scope. The Vision statement (§1) is specific to this product's failure mode (Splitwise tracks but doesn't settle) rather than a genre-generic pitch.

### Findings
None.

## Strategic coherence — strong
The thesis — the friction is in the handoff between calculation and payment, not in tracking — is stated once and then followed structurally: Net Settlement Engine, UPI deep links, and Guest Stub settlement all serve it directly, while Splitwise-parity features (social acknowledgment, OCR) are explicitly cut or deferred (§5, §6.2) rather than smuggled in as backlog items. SM-1 ("4 consecutive real shared expenses without reverting to plain UPI + WhatsApp") measures the thesis directly rather than proxy activity (no DAU/MAU), and SM-C1 is a genuine counter-metric, not a rubber-stamp caveat.

### Findings
None.

## Done-ness clarity — thin
This is the dimension most likely to slow down implementation. Only 4 of 25 FRs (FR-1, FR-7, FR-11, FR-20) carry an explicit "Consequences (testable)" block; the rest lean on the FR description alone being unambiguous, which works for most of them (FR-9's OTP-only signup, FR-24/25's transfer-minimization goal) but breaks down specifically where money arithmetic is involved:

### Findings
- **high** Split-amount validation unspecified (FR-12, FR-15, FR-16) — Custom per-person/per-item amounts are entered manually with "the running total updating live," but the PRD never states what happens if custom amounts don't sum to the total (block submission? auto-adjust last person? allow mismatch?). This is a first-class edge case for a splitting app and has no stated behavior. *Fix:* Add a consequence, e.g. "submission is blocked until per-person amounts sum exactly to the total; the UI highlights the delta."
- **high** Rounding/remainder handling absent (FR-12, FR-16, FR-24, FR-25) — Even splits (₹847 ÷ 3) and "Split by Contribution" proportional math will not divide evenly in paise. Neither the FR text nor the Glossary's Net Settlement Engine entry says who absorbs the remainder or to what precision amounts are computed/displayed. *Fix:* State a rounding rule (e.g. "remainder paise assigned to the payer" or "rounded to nearest ₹1, tracked in a running remainder").
- **medium** Net Settlement Engine has no behavioral bound (FR-24, FR-25) — "computes the minimum number of transfers needed" is a testable target in principle, but nothing states tie-breaking behavior when multiple minimal solutions exist, or whether the algorithm needs to be deterministic/reproducible run-to-run. Architecture will need to pick one; the PRD doesn't constrain the choice at all. *Fix:* Either explicitly leave this as an architecture decision (`[NOTE FOR PM]` or a one-line "any minimal-transfer solution is acceptable; determinism not required") so it's a deliberate omission rather than a silent gap.
- **low** FR-19 (Stub-to-account conversion) doesn't state the decline path — "the new User is prompted to merge the Stub's history" has no stated behavior if they decline. *Fix:* One sentence on the decline outcome (Stub persists unmerged? merge is mandatory?).

## Scope honesty — strong
§5 Non-Goals is doing real work, not template filler — it distinguishes "rejected outright" (pre-split mode, in-house processing) from "deferred" (OCR, native apps, push notifications) rather than flattening everything into one bucket. The one `[NON-GOAL for MVP]` inline callout (§4.5, line 154, OCR) is placed exactly where a reader could otherwise assume automatic extraction was in scope. Three `[NOTE FOR PM]` callouts (FR-8 edit-after-settlement mismatch, FR-23 no verification, OCR deferral rationale) sit at genuine unresolved tensions, not safe checkpoints. Open-items density (0 open questions, 0 unresolved assumptions, 3 notes) is appropriately light for hobby/exploration stakes and the PRD says so explicitly in §8 rather than leaving the reader to infer closure.

### Findings
None.

## Downstream usability — adequate
Glossary terms (Group, Event, Guest Stub, Settlement, Net Settlement Engine, Split by Contribution) are used consistently in identical form across FRs and UJs — no drift observed. FR IDs run 1–25 with no gaps or duplicates; UJ IDs run 1–4, all with named protagonists, no floating UJs. "Realizes UJ-X" cross-references resolve correctly in every case checked. The one gap: several FRs (e.g. FR-2, FR-3, FR-24, FR-25) reference concepts ("aggregate running net balance," "minimum number of transfers") that are defined precisely enough for a human but not enough for architecture to derive a data model or algorithm choice without the addendum — which the PRD does correctly delegate to (`Data model sketch` in addendum.md covers `Group`, `Event`, `Settlement` shapes). Since this PRD explicitly feeds UX/architecture next (§0: "written for... whoever picks up UX/architecture next"), this dimension carries real weight, and the addendum's data-model sketch does most of the heavy lifting the PRD body doesn't.

### Findings
- **low** Settlement Glossary entry vs. addendum data model slight mismatch — the Glossary (line 67) defines Settlement as "the act of a participant paying," while the addendum's data model (line 30) defines `Settlement` as a record with `from_user, to_user, amount, method, confirmed`. Not a contradiction, but the PRD body never names it as an entity/record the way the addendum does. *Fix:* No action needed for MVP purposes — addendum already carries the record shape; flagging only so architecture doesn't need to reconcile a phrasing gap.

## Shape fit — strong
Correctly shaped as a consumer-product PRD for a solo hobby build: UJs with named protagonists are load-bearing and present (not overhead), rigor is appropriately light (no B2B stakeholder matrices, no compliance-traceability apparatus), and the substance bar still holds — FRs are specific and mechanics-level, not hand-waved. No sign of over-formalization (no persona proliferation, no NFR theater) or under-formalization (a consumer product with real UX stakes would be a problem without UJs, and this one has four solid ones).

### Findings
None.

## Mechanical notes
- Glossary drift: none found. Terms (Group, Event, Guest Stub, Split by People/Items/Contribution, Net Settlement Engine, UPI Deep Link) are capitalized and used identically everywhere checked.
- ID continuity: FR-1 through FR-25 contiguous, no gaps or duplicates. UJ-1 through UJ-4 contiguous. SM-1/SM-2/SM-C1 IDs consistent and cross-referenced correctly to FR numbers.
- Assumptions Index roundtrip: clean — the only two `[ASSUMPTION]` string matches in the file (line 13, line 269) are both meta-references describing the tagging convention itself, not live inline tags; §9 correctly states none remain.
- UJ protagonist naming: all four UJs carry a named protagonist inline (Ary, Priya, the guest, Rahul) with context, per rubric expectation.
- Required sections present for stakes: Vision, Target User (JTBD + UJs), Glossary, Features/FRs, Non-Goals, MVP Scope, Success Metrics, Open Questions, Assumptions Index — all present. No NFR/Security section exists, which is appropriate at this scale rather than a gap (the app never touches money server-side; UPI mechanics live in the addendum instead).
