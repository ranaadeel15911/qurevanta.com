---
title: Denial Code CO-27: Coverage Terminated and How to Recover the Claim
description: CO-27 means the payer shows coverage ended before the date of service. Learn how to confirm the end date, find the right payer and handle 2027 changes.
category: Denial management
date: 2026-12-10
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1796904212/qurevanta/blog/denial-code-co-27.jpg
services: pre-eligibility-verification, denial-management, ar-follow-up
---
Denial code **CO-27** means the payer's records show the patient's coverage had already ended on the date of service. The official description of claim adjustment reason code 27 is short: "Expenses incurred after coverage terminated." The fix is rarely an appeal first. Start by confirming the exact termination date, then find out whether the patient had other coverage on that day.

If the payer's date is right and another plan was active, bill that plan. If the payer's date is wrong, or coverage was later reinstated, send your proof and ask for reprocessing. If the patient had no coverage at all, check the group code on the remittance and your payer contract before anyone sends a statement.

## CO-27 vs PR-27: read the group code first

The reason code says what happened. The group code in front of it says who the payer thinks is responsible.

- **CO-27 (contractual obligation):** the payer is treating the amount as the provider's adjustment. Do not move it to the patient automatically.
- **PR-27 (patient responsibility):** the payer is assigning the balance to the patient. You still want to rule out other coverage before billing them.

Which group code you receive can differ between payers. If you get CO-27 on a visit where the patient clearly had no coverage, ask the payer whether your agreement permits patient billing and get the answer with a reference number. Our guide to [PR-1, PR-2 and PR-3](/resources/denial-codes-pr-1-pr-2-pr-3) covers how patient responsibility adjustments are posted.

## Codes that look like CO-27 but need different handling

Check that you are working the right problem. These reason codes sit close together and often get lumped into one "eligibility" bucket.

- **26:** "Expenses incurred prior to coverage." The service came before the plan started.
- **31:** "Patient cannot be identified as our insured." Usually a member ID, name or date of birth mismatch.
- **200:** "Expenses incurred during lapse in coverage." There is a gap, and coverage may exist on both sides of it.
- **238:** the claim spans eligible and ineligible periods, and this is the reduction for the ineligible part. It is used only with group code PR.
- **257:** the claim is undetermined during a premium payment grace period. It is used only with group code OA, and it is a hold more than a denial.
- **22:** another payer may be primary. See our [CO-22 guide](/resources/denial-code-co-22).
- **109:** this payer is not the one that covers the claim. See [CO-109](/resources/denial-code-co-109).

Remark codes add detail. For example, N619 reads "Coverage terminated for non-payment of premium," which points you toward a premium problem and away from a job change.

## What to do first: a 6-step recovery plan

1. **Compare dates.** Put the date of service next to the termination date. For multi-day or recurring services, check each line. A claim with some dates before termination and some after should be split according to the payer's instructions.
2. **Re-run eligibility for the date of service.** Use an electronic 270/271 inquiry or the payer portal, and ask about the service date, not today. Save the response with its timestamp.
3. **Pull what you checked originally.** If your front desk verified active coverage before the visit, that record is your starting evidence. It does not guarantee payment, but it shows what the payer reported at the time.
4. **Ask the patient one specific question.** "What insurance did you have on March 4?" works better than "Has your insurance changed?" Request a photo of both sides of any new card.
5. **Search for the other payer.** Think about a new employer plan, a spouse's plan, COBRA, a Marketplace plan, Medicare, a Medicare Advantage plan or Medicaid.
6. **Choose one path and set a follow-up date.** Rebill the correct payer, ask for reprocessing, hold for a pending reinstatement, or bill the patient where permitted.

Do not simply resubmit the same claim to the same payer. With nothing new on it, you are likely to get the same answer or a [duplicate denial](/resources/denial-code-co-18).

## Why did coverage end? A decision guide

The reason behind the termination changes what you should do next.

### The patient changed jobs or plans

This is the most straightforward case. Collect the new member ID, verify it for the date of service, confirm whether authorization or a referral was needed, and send a new claim to that payer. The new plan has its own filing deadline, so work these quickly and keep the first denial as proof of when you learned about the change. Our article on [timely filing limits](/resources/timely-filing-limits) explains what to save.

### The patient is in a COBRA election window

A termination notice from an employer plan may not be final. Federal COBRA rules give qualified beneficiaries at least 60 days to elect continuation coverage, and the plan cannot require the first premium payment any earlier than 45 days after the election. When coverage is elected and paid, it can reach back to the date it was lost.

Plans do not have to pay claims incurred during the election period before the election is made. The regulations also address provider calls: in indemnity or reimbursement arrangements, a plan contacted during the election period must give a complete answer about the person's COBRA rights, including that coverage may be restored retroactively. So ask directly: "Is this member inside a COBRA election or premium grace period?" If the answer is yes, set a follow-up instead of writing the claim off.

### The patient stopped paying a Marketplace premium

Patients who receive advance premium tax credits get a three-month grace period under 45 CFR 156.270. The insurer must pay appropriate claims for the first month. It may pend claims for the second and third months, and it must notify providers that those claims could be denied.

If the patient never catches up, coverage through the Exchange ends on the last day of the first month of the grace period. That is why a service you thought was covered in month two or three can come back as a termination denial. Patients without advance tax credits follow different grace rules, often set by state law, so confirm which kind of enrollee you have.

When you see reason code 257, tell the patient early that the claim is on hold and why. A premium paid before the grace period runs out can change the outcome.

### The patient lost Medicaid

First check whether the patient moved to a different Medicaid managed care plan. In that case the person is still covered and you billed the wrong plan. Next, verify eligibility for the date of service again in a few weeks if a renewal or new application is pending. Follow your state program's rules before billing any Medicaid applicant or member.

### The payer's record is simply wrong

Employers sometimes report terminations late or by mistake, and enrollment files can lag. Ask the patient to contact the employer's benefits team or the plan, and ask them for written confirmation of the coverage dates. Once the record is corrected, request reprocessing and follow up until the claim adjudicates.

## What changes in January 2027

Two Medicaid changes under Public Law 119-21 deserve a place on your front-desk checklist.

- **Six-month renewals.** For most adults in the Medicaid expansion group, states must renew eligibility every six months instead of every twelve, beginning with renewals scheduled on or after January 1, 2027. More renewals mean more chances for coverage to lapse between visits.
- **Shorter retroactive coverage.** For applications made on or after January 1, 2027, retroactive Medicaid eligibility is limited to one month before the application month for the expansion adult group and two months for other Medicaid applicants. Previously it could reach back up to three months.

The second change affects how long you can afford to wait. If an uninsured or terminated patient may qualify for Medicaid, raise it at the visit or immediately after the denial. An application filed months later may no longer cover the date of service.

January also brings new plan years, employer carrier switches and new member IDs. Verify every returning patient, even the ones you saw in December. Our [2027 Medicare deductible reset guide](/resources/medicare-part-b-deductible-2027) covers the Medicare side of the same front-desk rush.

## A worked example (illustrative)

A patient has an office visit and lab work on March 4. Eligibility showed active coverage when the appointment was booked in February. In April the remittance returns CO-27 with a termination date of February 28.

1. The biller re-runs eligibility for March 4. The plan now shows coverage ended February 28.
2. The saved February response confirms that the check happened before the termination date, not on the date of service.
3. The patient says they started a new job and received a card in mid-March with a March 1 effective date.
4. The biller verifies the new plan for March 4, finds it active, and confirms that no authorization was required for these services.
5. A new claim goes to the new payer. The old balance is closed against the first plan with a note linking the two claims.
6. A follow-up date is set two to three weeks out to confirm the new payer accepted the claim.

The process fix matters as much as the recovery: the February check was accurate when it was run, but nobody repeated it close to the visit.

## How to prevent CO-27 denials

- Verify eligibility a few days before the visit and again on the day of service for high-cost procedures and recurring therapy.
- Check each new calendar month for patients with ongoing treatment, since many terminations fall at a month end.
- Read the whole 271 response, including the plan end date and any grace period or pending status.
- Scan new cards at every visit and ask about job, household and plan changes.
- Give patients a written financial policy that explains what happens if coverage has ended.
- Track CO-27 by payer, location and scheduler so you can see where verification is being skipped.

For a fuller front-end routine, read [insurance eligibility verification](/resources/insurance-eligibility-verification).

## Frequently asked questions

### Can I bill the patient for a CO-27 denial?

Not automatically. A CO group code assigns the adjustment to the provider. Confirm that no other coverage applies, then check the payer's remittance guidance and your contract. If the payer agrees the patient is responsible, document that before sending a statement. Medicaid patients are subject to state-specific billing protections.

### Can a CO-27 denial be appealed?

Yes, when you have evidence that coverage was active on the date of service, such as an eligibility response, a reinstatement notice or written confirmation from the employer. Many payers will reprocess a corrected enrollment record without a formal appeal, so ask which route applies and note the deadline.

### Why did the payer deny CO-27 when eligibility showed active?

Terminations are often reported to the plan after the effective end date. An eligibility response reflects what the payer had on file that day, which is why a retroactive termination can overturn it.

### What is the difference between CO-27 and CO-26?

Code 27 means the service happened after coverage ended. Code 26 means it happened before coverage began. With code 26, look for the plan that was active before the new one started.

## How we help

QureVanta's [pre-eligibility verification](/services/pre-eligibility-verification) service checks coverage before patients are seen, and our [denial management](/services/denial-management) team works terminated-coverage denials through to a rebill, a reprocessing request or a documented patient balance.

## Sources

- [X12: Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [45 CFR 156.270, termination of coverage and grace periods (Cornell LII)](https://www.law.cornell.edu/cfr/text/45/156.270)
- [26 CFR 54.4980B-8, paying for COBRA continuation coverage (Cornell LII)](https://www.law.cornell.edu/cfr/text/26/54.4980B-8)
- [CMS: Informational Bulletin on Public Law 119-21 Medicaid provisions](https://www.medicaid.gov/federal-policy-guidance/downloads/cib11182025.pdf)
- [26 CFR 54.4980B-6, electing COBRA continuation coverage (Cornell LII)](https://www.law.cornell.edu/cfr/text/26/54.4980B-6)

> This article is general educational information, not legal or billing advice. Coverage, grace period and patient billing rules vary by payer, plan and state, so verify current requirements before acting on a claim.
