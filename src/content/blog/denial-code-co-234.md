---
title: Denial Code CO-234: Procedure Not Paid Separately and What to Do
description: CO-234 means the payer will not pay the billed procedure on its own. Learn how to read the remark code, check NCCI and status indicators, and decide whether to appeal.
category: Denial management
date: 2026-12-28
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1798459390/qurevanta/blog/denial-code-co-234.jpg
services: denial-management, coding-audit, claims-submission
---
**CO-234** is the claim adjustment reason code (CARC) that says: *"This procedure is not paid separately."* The official wording adds that at least one remark code must accompany it. That second sentence is the part most billers skip, and it is the part that tells you what to do next.

The short answer: the payer has decided that the code you billed has no standalone payment, either because the payer treats it as part of something else or because it never carries its own fee. The "CO" group code means the write-off is contractual, so you cannot bill the patient for the balance. Before you accept it, find out which of two situations you are in: the code is *never* separately payable (nothing to fix), or it is payable only when billed correctly alongside another service (often fixable).

## What CO-234 means, in practice

CO-234 is a close cousin of CO-97, but they are not the same message. CO-97 says the benefit is included in the payment for *another service that has already been adjudicated*. CO-234 is broader and blunter. It says this procedure does not get its own payment, and then it relies on a remark code (RARC) to explain why. If you have already read our guide to [denial code CO-97](/resources/denial-code-co-97), keep the same bundling concepts in mind, but expect a different workflow here: the RARC does most of the diagnosing.

Because CO-234 is a contractual adjustment, the balance is practice liability in nearly every case. Posting it to patient responsibility without a specific contract or plan rule saying so invites a complaint and a refund.

## Step 1: Read the remark code before anything else

The remittance should show a RARC beside the CARC. These are the ones we see most often with CO-234, with the official X12 wording:

- **M15:** "Separately billed services/tests have been bundled as they are considered components of the same procedure. Separate payment is not allowed."
- **N19:** "Procedure code incidental to primary procedure."
- **N20:** "Service not payable with other service rendered on the same date."
- **M80:** "Not covered when performed during the same session/date as a previously processed service for the patient."

Each one points to a slightly different problem. M15 and N19 suggest the payer sees your code as a piece of a larger procedure. N20 and M80 suggest a same-day conflict with another line, which is where modifiers might matter. If the remark code is something else entirely, or missing, call the payer and ask for the specific edit or policy that fired.

## Step 2: Work out why the code is not payable

There are four usual reasons. Check them in this order, because the first two take a couple of minutes and the last two take longer.

### The code has a "bundled" status on the fee schedule

The Medicare Physician Fee Schedule assigns each code a status indicator. Two matter here:

- **Status B (bundled):** Under the CMS definition, the fee schedule "always bundles payment for covered services into payment for other services not specified." No payment amounts exist for these codes, and Medicare never makes separate payment.
- **Status T:** These codes have payment amounts, but Medicare pays them only if no other fee-schedule service is payable to the same provider on the same date.

If your code is status B, no modifier will rescue it. The denial is correct, and the fix is on the front end: stop billing it, or stop expecting payment. If it is status T and a payable service was billed the same day, the T code gets bundled by design.

Many commercial plans borrow Medicare's status indicators, and some add their own. Check the payer's policy rather than assuming.

### An NCCI procedure-to-procedure edit paired it with another line

Under the National Correct Coding Initiative, each procedure-to-procedure (PTP) edit has a Column One and a Column Two code. CMS describes the result plainly: if both codes are reported for the same beneficiary on the same date of service, the Column One code is eligible for payment, but the Column Two code is denied unless a clinically appropriate NCCI PTP-associated modifier is also reported.

Every edit carries a correct coding modifier indicator (CCMI), and the NCCI policy manual defines the values:

- **0:** NCCI PTP-associated modifiers cannot be used to bypass the edit.
- **1:** Those modifiers may be used to bypass the edit under appropriate circumstances.
- **9:** Not specified; used for code pairs whose deletion date equals the effective date.

The modifiers that can bypass an indicator-1 edit include 25, 57, 58, 59, 78, 79, 91, XE, XS, XP and XU, plus the anatomic modifiers such as RT, LT and the finger and toe modifiers. Modifiers 22, 76 and 77 do not bypass a PTP edit. For the details on the most-abused one, see our explainer on [modifier 59 and the X modifiers](/resources/modifier-59-explained), and for same-day E/M situations, [modifier 25](/resources/modifier-25-explained).

CMS posts changes to these edit files every quarter. The practitioner PTP update effective January 1, 2027 was posted on December 1, 2026, so a pair that paid in December can behave differently in January. Make sure your claim scrubber or edit tables are updated at the start of each quarter, not "when we get to it."

### A global surgical package or another payer policy absorbs it

Post-operative visits, routine wound checks and certain supplies are commonly bundled into a surgical global package. Our guide to [global period modifiers](/resources/global-period-modifiers-24-57-58-78-79) covers when a separate service is legitimately billable during a global period.

### The payer's own rules differ from Medicare's

Commercial and Medicaid plans maintain their own bundling and "incidental" policies. A code that Medicare pays separately may be denied CO-234 by a commercial payer, and the reverse happens as well. Your contract and the payer's published reimbursement policy are the authority here, not the Medicare file.

## Step 3: Decide fix, appeal, or write-off

After you identify the reason, sort the claim into one of three outcomes.

1. **Correct and resubmit.** This applies when the edit allows a modifier (CCMI of 1) and the record shows the services were genuinely distinct: separate encounters, separate sites, or a separately identifiable E/M service. Add the right modifier, attach the supporting note if the payer's process requires it, and send a corrected claim within the filing window. Check your payer's [timely filing limit](/resources/timely-filing-limits) before you start.
2. **Appeal.** This applies when your coding is correct, the documentation supports a separate service, and the payer's edit is being applied wrongly or is stricter than its published policy. Include the policy citation, the operative or visit note, and a short statement of why the services were distinct.
3. **Write off.** This applies when the code is status B, the CCMI is 0, or the documentation does not show a distinct service. Post the contractual adjustment, then fix the source of the problem.

Do not add modifier 59 or an X modifier just because the denial appeared. CMS is explicit that these modifiers should not be used to bypass an edit unless the criteria are met and the medical record satisfies them. A modifier added after the fact with no support is a compliance problem, and it can turn a $40 denial into an audit finding.

## A worked example (illustrative)

Suppose a practice bills Code A (a procedure) and Code B (a smaller related service) on the same date. The remittance pays Code A and denies Code B with CO-234 and RARC N19. This is a hypothetical scenario, not a real code pair.

1. The biller reads N19: the payer considers Code B incidental to the primary procedure.
2. She checks the current-quarter NCCI file. Code A is Column One, Code B is Column Two, and the CCMI is 1.
3. She opens the procedure note. It shows Code B was performed on a different lesion at a different site, documented separately.
4. That supports an anatomic or X modifier on Code B. She submits a corrected claim with the modifier and keeps the note ready.

If the CCMI had been 0, the same facts would not have changed the outcome. The edit would simply not allow a bypass, and the right move would be to write the line off and review how the encounter was coded.

## Prevent CO-234 before it happens

- **Scrub against the current quarter's edits.** Load each new PTP file when CMS posts it, and confirm your clearinghouse edits match.
- **Flag status B and status T codes in your charge master.** A charge-entry alert saves staff from billing lines that will never pay.
- **Track CO-234 by RARC, CPT and payer.** A single code pair or a single provider usually explains most of the volume.
- **Train providers on documenting distinct services.** Site, laterality, lesion number and separate session times are what an appeal needs later.
- **Audit modifier usage twice a year.** A [coding audit](/services/coding-audit) finds both missed modifiers (lost revenue) and unsupported ones (risk). Our [medical coding audit guide](/resources/medical-coding-audit-guide) shows how to structure one.

## Frequently asked questions

### What is the difference between CO-234 and CO-97?

CO-97 says the service is included in the payment for another service that has already been adjudicated. CO-234 says the procedure is not paid separately and relies on a remark code to explain why. Both are bundling-related, and the same NCCI and modifier checks apply, but the RARC is the guide with CO-234.

### Can I bill the patient for a CO-234 denial?

Generally no. CO is the contractual obligation group code, which means the amount is the provider's liability under the payer agreement. Look at your contract and the payer's policy before moving any balance to the patient.

### Will modifier 59 fix a CO-234 denial?

Only if the edit allows a modifier, the modifier truly fits the circumstances, and the documentation supports it. If the CCMI is 0 or the code has a bundled fee schedule status, no modifier will change the outcome. Modifier 59 should be used only when no more specific modifier describes the situation.

### Is CO-234 a Medicare-only code?

No. It is a standard X12 claim adjustment reason code, and commercial plans and Medicaid programs send it too. The reasons behind it may follow Medicare policy or the payer's own bundling rules.

## How we help

Repeated CO-234 and CO-97 denials usually mean the edits are not being checked before claims go out. Our [denial management](/services/denial-management) team works the backlog and sorts what is appealable from what is not, and our [claims submission](/services/claims-submission) specialists scrub each claim against current edits before it reaches the payer.

## Sources

- [X12 Claim Adjustment Reason Codes (CARC)](https://x12.org/codes/claim-adjustment-reason-codes)
- [X12 Remittance Advice Remark Codes (RARC)](https://x12.org/codes/remittance-advice-remark-codes)
- [CMS: Medicare NCCI Procedure to Procedure (PTP) Edits](https://www.cms.gov/medicare/coding-billing/national-correct-coding-initiative-ncci-edits/medicare-ncci-procedure-procedure-ptp-edits)
- [CMS: Medicare NCCI Policy Manual, Chapter I (2026)](https://www.cms.gov/files/document/01-chapter1-ncci-medicare-policy-manual-2026-final.pdf)
- [CMS: Physician Fee Schedule Status Indicators](https://www.cms.gov/status-indicators)

> This article is general educational information, not legal or coding advice. Rules, edits and payer policies change often, so verify current requirements with CMS and each payer before correcting or appealing a claim.
