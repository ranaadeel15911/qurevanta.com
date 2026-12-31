---
title: Denial Code CO-29: Time Limit for Filing Has Expired and What to Do
description: CO-29 means the payer received your claim after its filing deadline. Learn when a CO-29 can be recovered, what proof to gather, and how to stop late-filing write-offs.
category: Denial management
date: 2026-12-31
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1798718595/qurevanta/blog/denial-code-co-29.jpg
services: denial-management, claims-submission, ar-follow-up
---
Denial code **CO-29** means the payer received your claim after its filing deadline. The official X12 description of claim adjustment reason code 29 is "The time limit for filing has expired." The "CO" group code tells you the loss belongs to the practice under its contract, so the balance cannot be pushed to the patient.

Whether you can get paid anyway depends on one question: can you prove the claim reached the payer before the deadline, or does a recognized exception apply? If the answer to both is no, the claim is a write-off and your time is better spent finding out how it got that old. The rest of this article walks through that decision in order.

This article is about the denial itself. For a broader look at deadlines by payer type, see our guide to [timely filing limits](/resources/timely-filing-limits).

## What CO-29 actually tells you

The code says the payer's clock ran out. It does not say why you missed it, and that is the part that decides your next move. A CO-29 can show up for very different reasons:

- The claim was submitted for the first time after the limit.
- The claim was submitted on time but rejected, and the corrected version arrived late.
- The claim was paid, and a corrected or replacement claim arrived after the limit.
- A secondary claim was filed after the secondary payer's deadline, which is often counted from the primary payer's remittance date.
- The claim went to the wrong payer first, and the right payer received it too late.

Notice that in several of these the claim *was* sent on time. Those are the ones worth fighting for, and they are only winnable if you can show the earlier submission.

## What "CO" means for the patient

CO stands for contractual obligation. When a claim is denied for late filing under CO, the practice generally absorbs the loss and does not bill the patient. For Medicare, CMS states in its claims processing manual that when the provider is responsible for the late filing, the provider may not charge the beneficiary for the services, except for deductible and coinsurance amounts that would have applied if Medicare had paid.

Commercial and Medicare Advantage contracts usually contain similar language, but the exact wording varies. Read the hold-harmless clause in your own contract before you decide anything about patient billing. Never transfer a CO-29 balance to patient responsibility just because the statement would be easier to send.

## Medicare: the 12-month rule and why appeals work differently

Traditional Medicare fee-for-service claims must be filed within one calendar year of the date of service. That limit comes from 42 CFR 424.44 and was set by the Affordable Care Act, which shortened the older 15-to-27-month window. In its claims processing manual, CMS says a claim is untimely when the receipt date is more than 12 months after the date of service, using the "From" date for professional claims.

Here is the part many practices miss. CMS also states that a timely filing denial is not an "initial determination," so it is not subject to the normal appeal process. A provider who disagrees has no formal appeal channel, although the contractor may, at the provider's request, informally review its decision. In practice that means you do not file a redetermination for a Medicare CO-29. You either request an exception or ask for an informal review, and you attach evidence either way.

### Exceptions Medicare recognizes

The regulation allows the filing period to be extended in limited situations. Paraphrasing 42 CFR 424.44(b) and the CMS manual:

- **Administrative error or misrepresentation** by Medicare, a contractor, or an agent performing Medicare functions caused the delay. A request under this exception cannot be made more than four years after the date of service.
- **Retroactive Medicare entitlement.** The patient was not entitled to Medicare on the date of service but later received notice of entitlement effective retroactively to or before that date.
- **Retroactive entitlement combined with a Medicaid recoupment.** A state Medicaid agency recovered its payment from the provider six or more months after the service, and the provider could no longer file with Medicare.
- **Retroactive disenrollment from a Medicare Advantage plan or PACE organization,** where the plan recovered its payment six or more months after the service.

When an extension is granted, it generally runs through the last day of the sixth calendar month after the month in which the provider or beneficiary was notified. Note that these exceptions are narrow. "We were short-staffed," "the biller was out," and "the patient gave us the wrong card" are not on the list.

## Commercial, Medicare Advantage and Medicaid plans

Outside traditional Medicare, the rules live in your provider contract, the payer's manual and, for Medicaid, state policy. Typical points to check:

- The length of the original filing limit and whether it counts from the date of service or discharge date.
- A separate limit for corrected claims and secondary claims, and the date it starts counting from.
- Whether the payer accepts proof of timely filing and in what form.
- The appeal or reconsideration deadline, which is usually its own clock and often shorter than you expect.
- Any state prompt-pay or filing laws that apply to the plan, which can override a shorter contract limit for certain plan types.

Keep these on a one-page payer reference sheet that billers can see while they work. A deadline you have to hunt for is a deadline you will eventually miss.

## A step-by-step plan for a CO-29

Use this order every time. It takes a few minutes per claim and prevents wasted appeals.

1. **Read the full remittance line.** Note the group code, any remark codes, and the date of service. A remark code attached to the denial can tell you whether the payer allows an appeal at all.
2. **Find the first submission date.** Pull the claim history in your practice management system, not just the latest version. Look for the original claim, every resubmission and every rejection.
3. **Check the clearinghouse.** Look for acceptance reports, payer acknowledgment (often a 277CA) and any rejection that explains a gap. Proof that the payer accepted the claim before the deadline is the strongest evidence you can have.
4. **Match the dates to the limit.** Count from the correct start date under the correct payer's rule. People regularly miscount by using the wrong start date or applying a commercial limit to a Medicare Advantage plan, or the reverse.
5. **Decide which bucket the claim falls into.** Either you have proof of timely submission, you have a recognized exception, or you have neither.
6. **Act on the bucket.** With proof, file the appeal or reconsideration within the payer's window and attach it. With an exception, request it in writing with supporting documents. With neither, adjust the balance off using your contractual write-off code and log the root cause.
7. **Record why it happened.** Every CO-29 should end with a root-cause tag, such as late charge entry, unworked rejection, wrong payer, secondary missed or credentialing delay.

### What counts as proof

Strong evidence is usually something generated by a third party's system. Examples include:

- A clearinghouse acceptance or payer acknowledgment report showing the date the payer received the claim
- A payer portal claim status showing a received date inside the limit
- Earlier remittance advice or correspondence referencing the same claim
- Certified mail receipts, if you billed on paper

Weaker evidence includes a screenshot of your own system or a claim batch report that only shows you created the claim. Payers generally want to see that *they* received it, and a claim that was rejected at the front end never entered their system, so a rejection report does not prove timely filing.

## An illustrative example

This is a hypothetical scenario, not a real case. A practice bills a primary payer for a service on March 3. The claim is rejected by the clearinghouse the next day because of a missing subscriber ID, and the rejection sits unread in a queue. The biller finds it in August, corrects it and resubmits. The payer's limit is 180 days, so the corrected claim is denied CO-29.

Can it be recovered? Probably not. The first submission never entered the payer's system, so there is no proof of timely receipt, and the cause was an internal process gap rather than payer error. The right response is a write-off plus a fix to the rejection queue.

Now change one fact: the first claim was accepted by the payer, then denied for a coding edit, and the corrected claim went out inside the corrected-claim window the contract allows. If the payer applied the original limit anyway, the practice has a documented argument and should appeal with the acceptance report and the contract language.

## Preventing the next CO-29

Almost every late-filing denial traces back to one of a few process failures. The fixes are routine.

- **Track charge lag.** Measure days from date of service to claim submission by provider and location, and look at the oldest unbilled encounters weekly.
- **Work rejection reports every business day.** A rejection is not a denial. The payer has no record of that claim until it is corrected and resubmitted.
- **Flag claims with no payer response.** Run a report at 30 days for claims with no acknowledgment and check status. Our article on [A/R follow-up best practices](/resources/ar-follow-up-best-practices) covers how to build that queue.
- **Set secondary-claim triggers.** When primary payment posts, the secondary claim should be created automatically or placed in a work queue with a due date.
- **Check eligibility first.** A wrong payer on file is a common reason the right payer sees the claim late. See [insurance eligibility verification](/resources/insurance-eligibility-verification).
- **Plan around credentialing.** Do not sit on claims while enrollment is pending without knowing how far back the payer allows retroactive billing. The [Medicare credentialing guide for Florida](/resources/medicare-credentialing-florida) explains effective dates.
- **Keep a deadline-based worklist.** Sort the open A/R by days remaining before the filing or appeal deadline, not just by age.

## Frequently asked questions

### Can I bill the patient for a CO-29 denial?

Generally no. CO means the adjustment is a contractual obligation of the provider. For Medicare, CMS says a provider responsible for late filing cannot charge the beneficiary except for the deductible and coinsurance that would have applied. Check your commercial contract for its own wording.

### Can a CO-29 denial be appealed?

It depends on the payer. Commercial plans usually allow a reconsideration or appeal with proof of timely filing. For traditional Medicare, a timely filing denial is not an initial determination and has no formal appeal, though the contractor may informally review it on request or grant an exception if one applies.

### What is the difference between CO-29 and CO-18?

CO-29 means the claim arrived after the filing deadline. CO-18 means the payer considers the claim or service a duplicate. A resubmitted claim can trigger either one, so check the first submission date before responding. See our article on [denial code CO-18](/resources/denial-code-co-18).

### What is the filing limit for Medicare?

Medicare fee-for-service claims must be filed within 12 months, or one calendar year, from the date of service, with narrow exceptions under 42 CFR 424.44. Other payers set their own limits by contract.

### Does a corrected claim restart the filing clock?

Not necessarily. Many payers have a separate corrected-claim window and some measure it from the original remittance date, while others apply the original filing limit. Confirm the rule in your contract or payer manual before relying on a restart.

## How we help

Our [denial management](/services/denial-management) team sorts CO-29 denials by cause, builds the proof packet when a recovery is possible and fixes the front-end gaps that let claims age out. Our [claims submission](/services/claims-submission) team works rejection reports daily so claims reach the payer in time.

## Sources

- [X12 Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [42 CFR 424.44: Time limits for filing claims (eCFR)](https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-B/part-424/subpart-C/section-424.44)
- [CMS Medicare Claims Processing Manual, Chapter 1, Transmittal 12909](https://www.cms.gov/files/document/r12909cp.pdf)

> This article is general educational information, not legal or compliance advice. Filing deadlines and appeal rights vary by payer and contract, so verify current rules and policies with each payer.
