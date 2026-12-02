---
title: Denial Code CO-167: Diagnosis Not Covered and How to Fix It
description: CO-167 means the payer does not cover the diagnosis on the claim. Tell a coding error from a true exclusion and decide to correct, appeal or write off.
category: Denial management
date: 2026-12-02
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1796212903/qurevanta/blog/denial-code-co-167.jpg
services: denial-management, coding-audit, charge-entry
---
Denial code **CO-167** means the payer decided that the diagnosis on the claim is not one it covers for the service you billed. The official claim adjustment reason code (CARC) wording from X12 is short: *"This (these) diagnosis(es) is (are) not covered."* The code's usage note tells you to refer to the 835 Healthcare Policy Identification segment, if the payer sent one.

Do not start with an appeal. A CO-167 usually comes from one of three things: the wrong diagnosis was reported or linked to the line, the diagnosis was right but the payer's policy does not list it for that procedure, or the patient's plan genuinely excludes the condition. Only the last two can end in an appeal, and only one of them is likely to succeed. The rest of this guide is a way to sort the denial in about ten minutes and decide what to do with it.

## What CO-167 actually tells you

The remittance line carries a group code, a reason code and usually a remark code. Each part says something different.

- **CO** is the contractual obligation group code. The provider carries the financial responsibility under the payer agreement, so the balance generally does not move to the patient. Check your contract and the plan's rules before creating a patient statement from any CO adjustment.
- **167** is the reason: the diagnosis is not covered.
- **The remark code (RARC) and any policy reference** are where the real answer often sits. They can point to the specific coverage rule the claim failed.

It helps to be clear about what CO-167 is not. It is not a statement that the visit was unnecessary as a whole. That is the territory of [CO-50 (not medically necessary)](/resources/denial-code-co-50). It is also not a missing-data rejection, which belongs with [CO-16](/resources/denial-code-co-16). CO-167 is narrower: the payer looked at the diagnosis code and decided it does not support payment.

## Why the diagnosis gets rejected

### The diagnosis was not linked to the service

Each service line points to one or more diagnoses from the claim. On the CMS-1500 (02/12 version) the claim can carry up to 12 diagnoses, lettered A through L, and each line references them in item 24E. The Medicare Claims Processing Manual, Chapter 26, tells Medicare billers to enter the diagnosis codes to the highest level of specificity, in priority order, and to reference the diagnosis that relates to each service on its line.

The common failure is a claim with a good supporting diagnosis in position C and a line that points only to A, a general or routine code. The payer's edit sees A, finds no match for the procedure, and returns CO-167. The chart was fine. The claim was not.

### The code is too vague or the wrong one

A policy that covers a service for a specific condition will not accept an unspecified or symptom code that merely sits near that condition. Specificity errors, laterality errors and "unspecified" codes picked out of habit all trigger this denial.

### The policy simply does not list that diagnosis

Medicare calls these written rules coverage determinations. CMS defines a local coverage determination (LCD) as a determination by a Medicare contractor on whether a service is covered on a contractor-wide basis. National Coverage Determinations (NCDs) do the same at the national level. Many of them name the diagnoses that support the service, and commercial payers publish similar medical policies. If the diagnosis is not on the list, the claim is denied even when the clinician's judgment was sound.

### The plan excludes the condition

Occasionally the plan itself does not cover treatment of that condition. That is a benefit problem, not a coding problem, and no corrected claim will change it. It can often be spotted at the eligibility stage, which is why [insurance eligibility verification](/resources/insurance-eligibility-verification) matters for the services that plans tend to restrict.

## Step-by-step: sort the denial in ten minutes

Work through these in order. Stop as soon as you find the cause.

1. **Read the full remittance line.** Note the CARC, any RARC, the policy reference and the exact procedure code that was denied.
2. **Open the claim as submitted.** Which diagnoses were on it, in what order, and which letters or numbers did the denied line point to?
3. **Open the encounter note.** Does the provider's assessment support a more specific or different diagnosis than the one billed? Compare what was documented with what was coded. Code only what the record supports.
4. **Find the written policy.** Search the payer portal for the medical policy tied to the procedure. For Original Medicare, look for the relevant LCD or NCD in the Medicare Coverage Database. In Florida the contractor is First Coast Service Options.
5. **Compare the diagnosis list to the policy.** Is the documented diagnosis on the covered list? Is it listed in a section that requires another condition or a prior treatment?
6. **Check the plan and date of service.** Confirm the patient's coverage was active and the plan type is what you thought it was.
7. **Choose the action** using the guide below.

### An illustrative example

*This example is hypothetical and does not describe a real payer policy.* A practice bills an injection procedure and links it to diagnosis A, a general pain code that the provider listed first. The remittance shows CO-167. The biller opens the note and finds the provider documented a specific, more precise condition as the reason for the injection, which was entered on the claim as diagnosis D but never pointed to by the line. The payer's policy lists the specific condition as covered and the general pain code as not covered.

The biller does not appeal. They correct the line so it points to the supported diagnosis, resubmit as a corrected claim, and note the payer and procedure in a tracker so charge entry catches it next time. The root cause was a pointer, not a coverage dispute.

## Which action to take

- **Wrong or missing pointer, chart supports a covered diagnosis:** submit a corrected claim (or a replacement claim, depending on the payer's process).
- **Wrong code entered, chart supports a different diagnosis:** correct the code through your normal coding review, then resubmit. Never change a diagnosis to one the chart does not support just because it is on the covered list. That is a compliance problem, not a fix.
- **Right code, payer policy appears to be misapplied:** appeal with the record and the exact policy language.
- **Right code, policy does not cover it:** the denial is probably valid. Write it off per contract, unless the payer's rules and a valid notice allow patient responsibility.
- **Plan excludes the condition:** confirm with the payer, then handle per the contract and any notice the patient signed.

If you are not sure whether an addendum or code change is appropriate on a closed encounter, ask your compliance lead first. Our guide to [HIPAA and compliance in medical billing](/resources/hipaa-compliance-medical-billing) covers the wider record-handling picture.

## Appealing a CO-167 denial

Appeal only when the record and the written policy support payment. Build the packet so a reviewer who has never seen the patient can follow it quickly:

1. A short cover letter naming the claim, the denied line and the policy section cited.
2. The visit note, orders and test results that show the diagnosis and why the service followed from it.
3. The policy language, with a one-line explanation of how the case meets it.
4. A copy of the denial and remittance.

### Medicare deadlines

For Original Medicare Part A and B, CMS's appeals booklet (MLN006562) says to file a redetermination request within **120 days** of the date you get the electronic remittance advice or paper remittance with the initial determination. MACs generally decide within 60 days of receiving the request. The next level, a Qualified Independent Contractor reconsideration, is requested within 180 days of getting the redetermination notice.

Commercial plans and Medicare Advantage plans set their own windows, and they are often shorter. Take the deadline from the denial letter and put it on the worklist the day the remittance is posted. A missed appeal window and a missed [timely filing limit](/resources/timely-filing-limits) cost the same money.

## Preventing CO-167 before submission

Most of these denials are visible before the claim leaves the building if someone is checking for them.

- **Link diagnoses on purpose.** Train charge entry to point each line at the diagnosis that actually justifies it, not the first one on the list.
- **Keep a short policy sheet for high-volume procedures.** For injections, imaging, therapy, labs and similar services, store the covered diagnoses next to the code.
- **Use claim scrubber edits.** A scrubber rule that flags a procedure paired with a diagnosis your payer is known to reject will catch many of these.
- **Ask providers for specificity.** Vague assessments lead to vague codes. Short feedback from the coder to the provider fixes more denials than any appeal.
- **Track by payer, procedure and diagnosis.** Three CO-167 denials on the same combination is a pattern worth fixing at the source.
- **Audit samples regularly.** A periodic [coding audit](/services/coding-audit) finds linkage and specificity problems before payers do.

## Frequently asked questions

### What does denial code CO-167 mean?

It means the payer considers the diagnosis (or diagnoses) on the claim not covered for the service billed. The CO group code puts the financial responsibility on the provider under the payer agreement, unless the payer's rules allow otherwise.

### Can I bill the patient for a CO-167 denial?

Generally no. CO adjustments are typically written off. Patient billing is only appropriate where the payer's rules and your contract allow it, for example with a valid advance notice. Check both before sending a statement.

### Is CO-167 the same as CO-50?

No. CARC 50 says the service was not deemed medically necessary. CARC 167 says the diagnosis is not covered. They can appear together, and the fix is sometimes the same: check the diagnosis linkage and the written policy.

### How do I fix a CO-167 denial?

Find out why the diagnosis failed. If the line pointed to the wrong diagnosis or the code was not specific enough, correct the claim and resubmit. If the claim was right and the policy was misapplied, appeal with the record. If the diagnosis truly is not covered, the denial is usually valid.

### How long do I have to appeal?

For Original Medicare, 120 days from receipt of the remittance for a redetermination, per CMS. Other payers set their own deadlines, so read the denial notice.

## How we help

CO-167 denials are almost always a process problem, and the process can be fixed. Our [denial management](/services/denial-management) team sorts each denial by cause, prepares appeals where the record supports them, and reports recurring patterns back to your coders and front desk. To catch diagnosis and linkage errors earlier, our [coding audit](/services/coding-audit) service reviews a sample of your claims against payer policy.

## Sources

- [X12 Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [CMS: Local Coverage Determinations](https://www.cms.gov/medicare/coverage/determinationprocess/lcds)
- [CMS Medicare Claims Processing Manual, Chapter 26: Completing and Processing Form CMS-1500 Data Set](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c26.pdf)
- [CMS MLN: Medicare Parts A and B Appeals Process (MLN006562)](https://www.cms.gov/files/document/mln006562-medicare-parts-b-appeals-process.pdf)

> This article is general educational information, not legal or coverage advice. Payer rules, policies and deadlines change, so verify current requirements with the payer or Medicare contractor before acting on any claim.
