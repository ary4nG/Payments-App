# Re-validation Report (2026-12-20) — Social Finance / UPI Settlement App PRD

- **PRD:** `_bmad-output/planning-artifacts/prds/prd-paymentCl-2026-07-05/prd.md`
- **Rubric:** `.claude/skills/bmad-prd/assets/prd-validation-checklist.md`
- **Run at:** 2026-12-20T18:04:55+05:30
- **Grade:** Poor

## Overall verdict

Re-validation after the 2026-12-20 revisions. The quality rubric alone now grades the PRD Good: zero critical or high findings, five dimensions strong or adequate, and Done-ness clarity up from thin to adequate. The ledger that sank the first review is decided and stated once: Payments are the only settlement record, Balances are derived, Transfers are recalculated live, and Group Events settle only through the Group. The "one tap" bet is tagged as an assumption with a spike and fallbacks. The remaining rubric risk sits in the seams the revision opened: guest claims, a Stub's UPI ID, the creator fallback, and UJ-1 vs FR-9.

The formal grade stays Poor only because the adversarial reviewer raised two critical findings, and they are about how a payment gets recorded, not the ledger model. C1: a Payment can only be recorded against a live, unsaved Transfer, so if the list changes while the debtor is in their UPI app, what they paid can't be recorded. C2: both sides marking the same Transfer (the default in the in-person Generate QR flow) records two Payments. Both are fixed with a few rules (record what the user saw, plus a free-form Record a payment; detect a matching recent Payment). The adversarial and cross-doc reviewers agree on a short list of high findings: the Balance formula's wording, ₹0 exit gates that can be bypassed later, claim-code exposure and claim undo, the 'Start a separate Event' option, buttons with nowhere to live for the creator fallback and for no-UPI creditors, stale UJ-1 text in EXPERIENCE.md, and MVP scope roughly doubling with no build order. None needs a redesign; these are PRD and EXPERIENCE.md edits.

## Dimension verdicts

- Decision-readiness — strong
- Substance over theater — strong
- Strategic coherence — strong
- Done-ness clarity — adequate
- Scope honesty — strong
- Downstream usability — adequate
- Shape fit — adequate

## Findings by severity

### Critical (2)

**[Adversarial review]** — C1. A Payment can only be recorded against a live, unsaved Transfer (§ FR-23, FR-24/25)  
The debtor pays ₹847 in GPay; meanwhile an Expense is edited, the list changes, and their row is gone.  
Fix: Record the (from, to, amount) the user saw and paid, and add a free-form 'Record a payment'.

**[Adversarial review]** — C2. Both sides marking the same Transfer records two Payments (§ FR-23, FR-26)  
Priya taps Mark as Paid and Ary taps Mark as received on his older screen, so the app then tells Ary to pay Priya ₹847.  
Fix: Check for a matching recent Payment and ask 'Same payment?'.

### High (8)

**[Adversarial review]** — H1. Balance formula subtracts own share twice (§ Glossary, addendum)  
Fix: Use 'total paid on Expenses' and a sum-to-zero check.

**[Adversarial review]** — H2. ₹0 exit gates checked only once (§ FR-4, FR-7, FR-20)  
Reopen, edits and undo can move Balances after someone has left or been deleted.  
Fix: Keep people who left as 'left' members, visible while their Balance is non-zero.

**[Adversarial review]** — H3. Anyone with the claim code can claim a Stub (§ FR-18, FR-19)  
Money owed to the Stub is redirected to the claimant's UPI ID.  
Fix: Show the code only to the Stub's creator, and require the creator to approve claims.

**[Adversarial review]** — H4. Claim undo can't work once shares are combined (§ FR-19)  
Fix: Store the claim as a Stub→account link, and limit who can undo it.

**[Adversarial review]** — H5. 'Start a separate Event' can't split one shared bill (§ FR-9, UJ-1)  
Fix: Drop it from MVP and keep 'Add them to the Group too'.

**[Adversarial review]** — H6. MVP roughly doubled with no build order (§ §6.1)  
Fix: Add three build slices; claim, deletion and reopen history come last.

**[Cross-document consistency]** — H1. EXP UJ-1 still creates the guest by typing a phone number (§ EXP UJ-1; PRD FR-9, FR-17)  
Fix: Add a direct name-only 'Add as guest', and fix UJ-1.

**[Cross-document consistency]** — H2. Mark as received has no reachable control in two required cases (§ PRD FR-23, FR-26, FR-28)  
A creditor with no UPI ID loses the Generate QR view; the creator fallback collides with 'no action for non-parties'.  
Fix: Put Mark as received on the Transfer row itself, and give the creator fallback a control.

### Medium (18)

**[Done-ness clarity]** — Balance formula reads two ways (§ Glossary Balance; addendum)  
'Paid for others − own shares' takes the payer's own share off twice if read literally.  
Fix: Write 'total paid as Paid by − all own shares + Payments made − Payments received', add 'Balances in a scope sum to ₹0', and give a worked example.

**[Done-ness clarity]** — Creator fallback has no button (§ FR-23, FR-28 vs FR-24/25)  
Stub-to-Stub and former-member Transfers can only be marked by the creator, but non-parties see no action.  
Fix: Give the scope creator a mark/undo control on rows with no registered party, and state that whoever can mark can undo.

**[Done-ness clarity]** — Duplicate or stale marks unhandled (§ FR-23)  
Both sides can mark from screens that were already open, which double-records a Payment.  
Fix: Record the amount shown on screen, and reject or confirm a duplicate.

**[Done-ness clarity]** — Claim merge and undo underspecified (§ FR-19)  
Payments between the Stub and the person claiming it become self-payments; splitting shares back apart on undo has no rule.  
Fix: Specify the merge rules, or model the claim as a link that undo removes.

**[Done-ness clarity]** — Forwarded guest link or visible claim code gives full Group access (§ FR-18, FR-19, FR-28)  
Claims are self-confirmed.  
Fix: State it as a deliberate trade-off, or require approval.

**[Done-ness clarity]** — Stub UPI ID editable by anyone with no trail (§ FR-17)  
That one field decides where money goes.  
Fix: Record who set or changed it and show it, or restrict who can edit it.

**[Done-ness clarity]** — Expense deletion leaves no trace (§ FR-29)  
This contradicts FR-28's 'every change is visible'.  
Fix: Leave a visible 'deleted by' line.

**[Done-ness clarity]** — Guest page vs phone or no-UPI payee conflicts (§ FR-22, FR-3, §6.3)  
FR-22 inherits FR-21's phone fallback, which FR-3 forbids on that page.  
Fix: Never show the phone fallback on the guest page; say 'Ask {name} how to pay'.

**[Downstream usability]** — UJ-1 skips the choice FR-9 now forces (§ UJ-1, FR-9)  
Fix: Show the choice, or drop 'Start a separate Event'.

**[Adversarial review]** — M1. Debts of former members and Stubs can never be settled; no write-off (§ FR-7, FR-20)  
Fix: Add 'Forgive / write off' as a kind of Payment.

**[Adversarial review]** — M2. The engine routes to payees the debtor can't pay (§ FR-25)  
Fix: Tie-break order: avoid Stub/former-member pairs, prefer payees with a UPI ID.

**[Adversarial review]** — M3. Expense deletion leaves no trace (§ FR-29)  
Fix: A tombstone line, plus restore.

**[Adversarial review]** — M4. 'Add them to the Group too' exposes the full history (§ FR-9)  
Fix: Show what joining exposes.

**[Adversarial review]** — M5. Participant removal can remove the payer (§ FR-9)  
Fix: Allow removal only if absent from every record.

**[Adversarial review]** — M6. The ₹0 floor on discounts breaks the exact-sum rule (§ FR-16)  
Fix: Block the save and suggest By Contribution.

**[Adversarial review]** — M7. The phone opt-in can be extracted, and leaks through the guest page (§ FR-3, FR-22)  
Fix: Never show it on the guest page.

**[Adversarial review]** — M8. Mark and undo authority undefined when no registered party (§ FR-28)  
Fix: Whoever can mark can undo; the scope creator is the fallback.

**[Cross-document consistency]** — M1–M10. Old search wording; missing D1 choice in UJ-1; no Paid by selector, Stub UPI ID field, removal/leave controls, or OTP-limit states in EXP; guest-page no-UPI behaviour; missing link/code surfaces; DPDP note only in memlog; addendum and architecture memlog lag (§ EXP, addendum, arch memlog)  
Fix: See the review file.

### Low (9)

**[Decision-readiness]** — §8 Open line is stale (§ §8)  
It says the medium and low findings are still to be worked through; commit 0619c3d resolved them.  
Fix: Update the Open line to say that the 2026-12-20 re-validation findings are what's open.

**[Strategic coherence]** — SM-C1 still treats closing as the good end state (§ §7 SM-C1)  
'Fewer, fully-closed ones', yet closing no longer settles anything.  
Fix: Say 'fully settled (every Balance ₹0)'.

**[Done-ness clarity]** — A discount can push a share below ₹0 (§ FR-16)  
Fix: Choose a rule: block the save, or redistribute.

**[Done-ness clarity]** — Leaving a Group doesn't cover later Balance changes (§ FR-4)  
Fix: Keep people who left as visible 'left' members while their Balance is non-zero.

**[Scope honesty]** — Former-member retention has no DPDP assumption tag (§ FR-7)  
Fix: Tag it and index it.

**[Downstream usability]** — Guest link per Stub vs per scope (§ Glossary, FR-18, FR-22)  
Fix: Use one rule consistently.

**[Shape fit]** — Exact UI copy spread through the FRs (§ FR-1, FR-10, FR-18, FR-21, FR-22, FR-27)  
Fix: Defer the copy to EXPERIENCE.md, as FR-7 already does.

**[Adversarial review]** — L1–L7. Frontmatter status, addendum lag, first-name collisions, creator succession, guest page wording, code vs link scope, 'final' label (§ various)  
Fix: See the review file.

**[Cross-document consistency]** — L1–L13. Split rules, smaller states, claim details, Stub cleanup, former-member edge cases, citation gaps, terminology, backlog, housekeeping (§ various)  
Fix: See the review file. All four mockups predate the 2026-12-20 revisions.

## Mechanical notes

- FR-27 has two 'Consequences (testable)' headings; merge them.
- FR-26 to FR-29 sit out of section order on purpose, but the PRD no longer explains why. Add one line to §0.
- The §8 assumption for FR-23 (honesty) has no inline tag in FR-23.
- The guest link is called 'private' in some places and 'public' in others; pick one wording.
- The 'Settlement' glossary entry no longer covers Mark as received; redefine it or drop it.
- FR-7 keeps the 'first name', but FR-2 collects only a display name. Define first name, and how two 'Priya (left)' entries are told apart.
- Addendum: Event lacks status history, Expense lacks a deletion record, and 'group 2 re-check' is an internal label.

## Reviewer files

- `review-rubric.md`
- `review-adversarial-general.md`
- `review-cross-doc-consistency.md`
