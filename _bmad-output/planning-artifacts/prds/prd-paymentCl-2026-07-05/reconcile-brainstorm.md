# Reconciliation: Brainstorm → PRD (paymentCl, 2026-07-05)

Source: `brainstorm-output.md` (2026-06-23)
Checked against: `prd.md` + `addendum.md` (2026-07-05)

Purpose: surface anything from the brainstorm — mechanic, tone/voice, or positioning — that was silently dropped or contradicted without a decision trail. Intentional, explicitly-flagged supersessions (Groups→Groups+Events, OCR deferral, Social Acknowledgment Layer removal) are excluded per instructions; they are cleanly documented in PRD §5/§6.2.

---

## What transferred cleanly (for context, not gaps)

- Core problem framing / "broken handoff" positioning: preserved almost verbatim in PRD §1 Vision ("That handoff is where the friction lives, right at the moment people are most motivated to settle. This product closes that gap.") — a good paraphrase of the investor pitch "We fix the broken handoff between expense tracking and settlement."
- "Never a payment processor/wallet" anti-goal: preserved in PRD §5 Non-Goals, with the addendum's rejected-alternatives log adding rigor the brainstorm didn't have.
- "Not Splitwise feature parity / simplicity is the product": preserved verbatim as a Non-Goal.
- 5 JTBD statements: preserved essentially 1:1 (JTBD #2 reworded from "the tripper" to "any participant," consistent with the Groups+Events generalization — not a gap).
- One-line pitches: NOT in the PRD narrative itself, but explicitly carried into the addendum under "Carried forward from original brainstorm" — so this has a decision trail and isn't a silent loss. Flagged below only because the PRD's own voice never adopts this register (see Gap 5).
- UPI technical mechanics (deep link params, QR spec): preserved near-verbatim in addendum.

---

## Gaps found

### 1. Internal contradiction on the UPI webhook auto-confirm idea (concrete, not just qualitative)
- **Brainstorm** (Post-MVP Roadmap table): "Auto-confirm settlement via UPI webhook — Requires UPI API/banking partnership. Would auto-mark settled when payment is detected." Framed as *deferred*, revisitable later.
- **PRD addendum**, "Settlement verification — options considered and rejected," option 3 (payment aggregator webhook): "**Rejected, not just deferred**" — because routing money through a merchant account, even briefly, contradicts the never-a-processor stance.
- **Same addendum**, further down under "Carried forward from original brainstorm": lists "webhook-based auto-confirm settlement (pending a UPI API/banking partnership)" again as a *post-MVP roadmap idea not restructured this session* — i.e., still framed as merely deferred.
- These two passages in the same document disagree about whether this idea is dead or dormant. This isn't a brainstorm-vs-PRD gap so much as a PRD-vs-addendum inconsistency that traces back to an unresolved brainstorm idea — worth a single-line reconciliation (e.g., clarify that a *non-aggregator* webhook path, if one ever existed, is what's still "carried forward," while the aggregator-specific approach is rejected).

### 2. "Warm, not aggressive" as a general design principle — narrowed to a scope cut, not carried as a voice principle
- Brainstorm states this under the Social Acknowledgment Layer specifically, but frames it as a *design principle* (implicitly product-wide tone guidance: nudges are gentle, not alarms; celebrations are subtle, not showy).
- PRD §6.2 correctly notes the Social Acknowledgment Layer itself (reactions, celebration, nudge) is "removed from scope entirely, not deferred — a deliberate simplicity call." That's an intentional, well-documented supersession, not a gap.
- What's missing is any successor statement about *tone* elsewhere in the PRD — e.g., in FR-23 (manual settlement confirmation) or the FR-8 note about edits silently changing what someone "owes" after they've already marked it paid (a scenario with real potential for interpersonal awkwardness/friction between friends). The brainstorm's instinct that money-among-friends needs a deliberately non-aggressive, non-awkward voice doesn't reappear anywhere as guidance for the UX/copy of these harder edges. Not a contradiction, but a silently dropped qualitative thread worth a one-line acknowledgment (even if the answer is "punted to UX phase").

### 3. "Every screen has one job" / "no feature overload" — UX principle dropped without replacement
- Brainstorm §1 (Group Expense Tracking) states this as an explicit UX principle governing the whole product, not just one feature.
- The PRD's FR-heavy structure (25 FRs across 8 feature areas, several multi-branch split methods: by-people, by-items, by-contribution, custom) is arguably *more* feature-dense than the brainstorm's MVP sketch, which makes the absence of any restated simplicity/one-job-per-screen constraint more noticeable — nothing in PRD §5/§6 pins this down as a guardrail for the (now larger) FR set. Recommend either restating it explicitly or confirming it's intentionally left to the UX phase.

### 4. "Every QR shared is also a product discovery moment" — growth/positioning framing lost
- Brainstorm calls this out explicitly under Guest Settlement via QR Code — QR/link sharing isn't just a settlement mechanic, it's framed as an organic acquisition loop (recipients who don't have the app see it).
- PRD FR-22 (guest settlement via shareable link) describes the same mechanic purely functionally — no mention of it as a discovery/growth surface. Nothing in Non-Goals contradicts it, but the positioning angle (this feature does double duty as growth) has no home in the PRD at all — not in Vision, not in Success Metrics. Given SM-2 already targets Guest Stub settlement completion, this would have been a natural place to note the secondary growth value, and its absence looks like a silent drop rather than a decision.

### 5. Narrative voice shift — pitch register never resurfaces in the PRD body
- The brainstorm repeatedly uses confident, punchy positioning language ("The killer differentiator," "Zero feature overload," the three one-line pitches). The PRD (correctly, for its stated purpose as an FR spec for the builder) adopts a neutral, testable-requirements register throughout.
- This is a defensible, probably intentional register change given the PRD's stated audience (builder + next-phase UX/architecture owner) — not flagged as a defect. But per the task's ask: no version of the "warm not aggressive," "killer differentiator," or one-line-pitch voice survives into the PRD's own prose (only the addendum, as an appendix, quotes the pitches verbatim without commentary). If this PRD is ever handed to someone outside this thread (e.g., a new teammate, investor-facing summary), the product's original tone/positioning intent is not retrievable from the PRD itself — only from the addendum's "carried forward, not re-litigated" footnote. Worth a one-line Vision-section callback if positioning voice matters going forward.

### 6. "Flexible expense logging" (forward vs. retrospective entry) — not restated as an explicit capability
- Brainstorm §6 names this as a distinct MVP feature: logging can happen before or after payment occurs, explicitly supporting both forward and retrospective entry.
- Nothing in the PRD's FR set (FR-12 through FR-16) restricts this — it's implicitly still possible — but it's also never named as a guaranteed capability anywhere (FR or Non-Goal). Low-severity: behaviorally likely intact, but silently absorbed into "the payer logs an expense" language rather than confirmed as a requirement. Worth a one-line FR or note if forward-logging (before payment happens) needs to be guaranteed rather than incidental.

---

## Not flagged (explicitly resolved, included for completeness)

- Groups model (flat → Groups+Events): explicit supersession, documented in PRD §0 and throughout.
- OCR: explicitly deferred with a PM note in PRD §6.2, more detailed than the brainstorm ever was.
- Social Acknowledgment Layer (reactions/celebration/nudge mechanics themselves): explicitly cut, documented in PRD §5 and §6.2.
- Pre-split mode: rejected in both documents, consistent reasoning carried forward.
- Trip/Event Wallet (post-MVP idea, "closed event that auto-settles when marked complete"): substantially subsumed into the PRD's Event open→completed lifecycle (FR-7) rather than a separate feature — a reasonable evolution, not a gap, though the PRD doesn't explicitly note this lineage.
