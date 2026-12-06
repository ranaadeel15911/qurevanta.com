---
title: Denial Code CO-252: Attachment or Documentation Required
description: CO-252 means the payer needs an attachment or record to finish adjudicating a claim. Learn how to read the remark code, send the right documents and avoid repeats.
category: Denial management
date: 2026-12-06
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1796558604/qurevanta/blog/denial-code-co-252.jpg
services: denial-management, claims-submission, ar-follow-up
---
Denial code **CO-252** means the payer could not finish processing the claim because it needs a document it does not have. The official claim adjustment reason code (CARC) description, maintained by X12, reads: *"An attachment/other documentation is required to adjudicate this claim/service."* The description also says at least one remark code must accompany it.

That last part is the key to fixing it. CARC 252 tells you *that* something is missing. The **remittance advice remark code (RARC)** printed next to it tells you *what*. Read the RARC first, send exactly what it asks for, and do not simply resubmit the same claim.

## What the "CO" and the "252" mean

Each adjustment on an ERA has a group code and a reason code.

- **CO** (Contractual Obligation) means the amount is the provider's responsibility under the contract or billing rules. You generally cannot bill the patient for it.
- **252** is the reason: documentation is needed to adjudicate.

You may also see the same reason under other group codes, such as PR or OA. If PR-252 appears, check your payer contract and state rules before moving any balance to the patient, because the documentation gap is usually a provider-side task.

## CO-252 is not the same as CO-16, 250 or 251

Several CARCs sit close together, and mixing them up sends staff down the wrong path.

- **CARC 16** says the claim lacks information or has a submission or billing error. The problem is data on the claim itself. See our guide to [denial code CO-16](/resources/denial-code-co-16).
- **CARC 252** says the claim may be fine, but a separate attachment or record is required.
- **CARC 250** says the attachment received was the *wrong* document and the expected one is still missing.
- **CARC 251** says the attachment received was *incomplete or deficient* and the needed information is still missing.
- **CARC 226** says information requested from the billing or rendering provider was not provided, was late, or was insufficient.

If you already sent something and now see 250 or 251, the payer did receive a document. The task is to figure out how it fell short, not to send it again unchanged.

## Decode the remark code before you do anything

The RARC is where the practical instruction lives. A few examples from the X12 remark code list:

- **M127:** missing patient medical record for this service.
- **N225:** incomplete or invalid documentation, orders, notes, summary, report or chart.
- **N237:** incomplete or invalid patient medical record for this service.
- **N232:** incomplete or invalid itemized bill or statement.
- **N233:** incomplete or invalid operative note or report.
- **N228:** incomplete or invalid consent form.
- **N4:** missing, incomplete or invalid prior insurance carrier EOB. This is the one you see on secondary claims.

Remark codes are updated several times a year, so confirm any unfamiliar code in the current X12 list and in your payer's own provider manual. Payers can also attach their own plain-language message to the remittance, and that message often names the exact form or record.

## Where CO-252 usually comes from

In day-to-day billing, the same handful of situations produce most of these denials.

### The claim type always needs support

Some services require supporting paperwork every time: operative reports for certain surgical claims, itemized invoices for supplies or implants, a certificate or order for certain items, or an unlisted procedure code where the payer wants a description. If the payer's policy says "submit with documentation" and the claim went out bare, expect CO-252.

### Secondary claims without the primary EOB

When the secondary payer cannot see what the primary paid, it may ask for the primary's explanation of benefits, as N4 describes. Practices that rely on automatic crossover and skip the manual check get caught when crossover fails.

### A documentation request went unanswered

A payer or its contractor sent a request for records and the response never arrived, arrived late, or went to the wrong place. This is where the denial can become costly, because deadlines are firm. More on that below.

### An attachment was sent but never matched

The records were faxed, uploaded or mailed, but nothing tied them to the claim. No patient identifier, no claim number, no request letter on top. The payer's system shows nothing received.

### The documentation was there but did not support the claim

A note without a signature, a missing date of service, or a chart that does not show the service billed. Here the denial is really a documentation quality problem, and it overlaps with what a [medical coding audit](/resources/medical-coding-audit-guide) would find.

## Step-by-step: how to work a CO-252 denial

1. **Pull the ERA and record the CARC, RARC and any payer message.** Note the group code too.
2. **Identify exactly what is being asked for.** Translate the RARC into a specific document: operative report, progress note for the date of service, itemized bill, primary EOB, consent form.
3. **Check whether a request was ever sent.** Look in the payer portal, your mail log and your clearinghouse for a documentation request. Find the due date.
4. **Gather the record and review it before sending.** Confirm it is the right patient, the right date of service, signed and dated, and that it actually supports the codes billed. Send only what was asked for, which keeps protected health information to the minimum needed.
5. **Submit through the payer's required channel.** Some want a portal upload, some an electronic attachment, some a corrected or resubmitted claim, some a mailed packet. Do not guess. Check the payer's current instructions.
6. **Label everything.** Put the request letter or a cover sheet on top, and include patient name, member ID, claim number, date of service and billed amount.
7. **Keep proof.** Save the upload confirmation, fax receipt or tracking number.
8. **Follow up on a set date.** Diary the claim for a status check rather than waiting for the next ERA.
9. **Log the root cause** so the front end can stop the problem upstream.

## Illustrative example

*The following is a hypothetical example for illustration only.*

A surgical practice bills a procedure with a supply item and receives a denial with CARC 252 and a remark code pointing to an itemized bill. Billing opens the payer's claim detail, sees the payer wanted the vendor invoice, and finds that nobody attached it. The biller pulls the invoice from purchasing, puts a cover sheet on top with the claim number and date of service, submits it through the payer's attachment channel, saves the confirmation, and diaries a follow-up call.

The fix took one afternoon. The lasting change was a rule in the charge entry checklist: any claim with that supply item gets the invoice attached before it leaves the building.

## Medicare: what to know about documentation requests

If the payer is a Medicare Administrative Contractor (MAC), the document request you are chasing may be an **additional documentation request (ADR)**. CMS describes an ADR as a request for medical record documentation to support payment of the items or services on a claim, so the contractor can check coverage, coding, payment and billing policies. A few points from CMS's own ADR page:

- The ADR goes to the practice address on file with Medicare. CMS tells providers to keep their **Medical Review Correspondence Address** current in PECOS so requests actually reach you.
- For prepayment and postpayment review by MACs, CMS states providers get **45 calendar days** to submit the documentation, citing 42 CFR 405.903 and 405.929. For UPIC requests, the stated period is **30 calendar days**.
- CMS recommends putting a copy of the ADR letter on top of the documentation so it can be matched to the right patient and claim.
- The contractor may accept late documentation for good cause, such as a natural disaster or an interruption in business. CMS encourages working with your MAC if you need more time.
- If you do not respond in time, 42 CFR 405.930 gives the contractor authority to deny the claim.

The practical lesson: an unanswered ADR is a denial you chose by not acting, and an incorrect correspondence address is how most practices end up there. Check it today.

Other payers set their own deadlines and channels, and commercial plans vary widely, so read the request letter and the provider manual instead of assuming a Medicare timeline applies.

## Corrected claim, appeal or documentation submission?

This is the question that causes the most wasted time. There is no single answer, because it depends on the payer and the remark code.

- If the documentation was **never requested and never sent**, the payer may want a corrected claim, a resubmission with the attachment, or a documentation upload against the existing claim.
- If the payer **requested records and you responded on time**, but it still denied, a reconsideration or appeal may be the right track.
- If the claim was **returned as unprocessable**, appeal rights may not apply and a new claim may be required. The Medicare remark code MA130 describes this situation.

When in doubt, call the payer, ask which of the three applies, and write down the reference number. Then protect the clock. Resubmission and appeals still have to fall inside the payer's window. See our overview of [timely filing limits](/resources/timely-filing-limits).

## How to prevent CO-252 denials

- **Build a payer attachment matrix.** For your top ten payers, list which services always need documentation and how each payer wants it submitted.
- **Use claim scrubber rules** that flag procedure codes or supply items known to require attachments.
- **Attach at the time of billing**, not after the denial, whenever the payer's policy says so.
- **Verify and update mailing and fax addresses** for medical review correspondence at every payer, not just Medicare.
- **Assign one owner** to documentation requests, with a shared inbox or tracker and due dates visible to the whole team.
- **Check the primary EOB** before releasing any secondary claim where crossover is unreliable.
- **Work the denial queue weekly** so a 45-day clock is not consumed before anyone looks at it. Our guide to [common claim denial reasons](/resources/common-claim-denial-reasons) can help you categorize what you see.

## Frequently asked questions

### What does CO-252 mean on an EOB or ERA?

It means the payer needs an attachment or other documentation before it can adjudicate the claim or service. The remark code printed alongside it identifies the specific item needed.

### Is CO-252 a final denial?

Not necessarily. It often can be resolved by supplying the right documentation through the payer's required channel, but only inside the payer's deadlines. Missed documentation deadlines can turn it into a permanent loss, so check the dates first.

### Can I bill the patient for CO-252?

CO is a contractual obligation group code, so the balance generally cannot be shifted to the patient. Review your payer contract and state requirements before creating any patient balance.

### What is the difference between CO-252 and CO-16?

CO-16 points to missing or incorrect information on the claim itself. CO-252 points to a separate attachment or record the payer requires. The fix for CO-16 is usually a corrected claim, while the fix for CO-252 is usually the right document sent the right way.

### How long do I have to respond to a Medicare documentation request?

CMS states 45 calendar days for MAC prepayment and postpayment reviews and 30 calendar days for UPIC requests, with limited good-cause exceptions. Always follow the date written on the letter you received.

## How we help

QureVanta's billing team reads every ERA at the CARC and RARC level, assembles and submits the right documentation, and tracks each request against its deadline. Our [denial management](/services/denial-management) service works backlogged CO-252 and related denials, our [claims submission](/services/claims-submission) team builds attachment rules into the front end, and our [A/R follow-up](/services/ar-follow-up) specialists keep pending claims from going quiet.

## Sources

- [X12 Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [X12 Remittance Advice Remark Codes](https://x12.org/codes/remittance-advice-remark-codes)
- [CMS: Additional Documentation Request](https://www.cms.gov/data-research/monitoring-programs/medicare-fee-service-compliance-programs/medical-review-education/additional-documentation-request)

> This article provides general educational information, not legal or payer-specific advice. Code definitions, payer rules and deadlines change, so verify current requirements with the payer before acting.
