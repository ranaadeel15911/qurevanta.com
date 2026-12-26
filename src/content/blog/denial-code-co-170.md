---
title: Denial Code CO-170: Payment Denied for This Type of Provider
description: CO-170 means the payer won't pay for this service when billed by this provider type. Learn the real causes, how to tell a data error from a policy limit, and a fix plan.
category: Denial management
date: 2026-12-26
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1798286662/qurevanta/blog/denial-code-co-170.jpg
services: denial-management, medical-credentialing, claims-submission
---
Denial code **CO-170** carries the official description *"Payment is denied when performed/billed by this type of provider."* The payer is not saying the service was unnecessary or undocumented. It is saying that, under its policy, this category of provider is not paid for this code.

The first question is always the same: is the payer right about who you are, or is it looking at the wrong information? Sometimes your practice sent the wrong provider, the wrong taxonomy or the wrong specialty. Sometimes the payer's file on you is out of date. And sometimes the policy really does exclude your provider type, in which case no amount of resubmitting helps. This article shows you how to sort those three situations quickly, and what to do in each.

## What CO-170 means on the remittance

Every adjustment on an 835 remittance pairs a claim adjustment reason code (CARC) with a group code. **CO** stands for contractual obligation, which means the amount is the provider's responsibility and is not normally billed to the patient. If you see **PR-170** instead, check the payer's rules, but the CO version is the one you will meet most often.

CARC 170 is maintained by X12, and its usage note points you to the 835 healthcare policy identification segment (the REF in loop 2110) when the payer has supplied one. That segment can carry the policy number the payer applied, so look for it before you do anything else.

The remark code attached to the line tells you more. Two worth knowing:

- **N95:** *"This provider type/provider specialty may not bill this service."* This is the most direct companion to CO-170 and usually points to a policy limit.
- **N570:** *"Missing/incomplete/invalid credentialing data."* This points toward enrollment or provider-record problems rather than policy.

If no remark code is present, call the payer and ask which provider type and specialty they have on file for the billing and rendering NPI. That one answer settles most of these denials.

## CO-170 vs. similar codes

Billers often confuse CO-170 with neighbors on the CARC list. The difference matters because the fix is different.

- **CO-185:** *"The rendering provider is not eligible to perform the service billed."* This is about the individual rendering provider, often an enrollment or credentialing status problem.
- **CO-B7:** *"This provider was not certified/eligible to be paid for this procedure/service on this date of service."* This is date-driven, so look at effective dates.
- **CO-170:** Payment is denied for this *type* of provider. The question is category, such as physician, nurse practitioner, physical therapist, or facility versus professional.

A practical shortcut: CO-185 and CO-B7 ask "is this person set up correctly?" CO-170 asks "does this payer pay anyone of this type for this code?"

## The five most common causes

### 1. The wrong provider type or specialty is on file

The payer's system holds a specialty for every enrolled provider. If it says internal medicine and you bill a service the policy limits to another specialty, the claim denies. This happens after a provider changes scope, adds a second specialty, or enrolled years ago under a category that no longer reflects the work.

### 2. The taxonomy code on the claim does not match enrollment

The NUCC health care provider taxonomy is a code set describing a provider's area of specialty. The NUCC notes that these codes are self-selected by the provider and describe specialty, not the services rendered, and that scope of licensure is outside the code set. That is why they are easy to get wrong. A taxonomy sent on the claim that differs from the one the payer enrolled can push a claim into the wrong edit. Compare the taxonomy in your practice management system, the one in NPPES and the one the payer has.

### 3. The wrong person is in the billing or rendering field

Common versions: a supervising physician billed as rendering when a nurse practitioner did the service, a resident or locum billed under their own identifiers, or the group NPI sitting where an individual NPI belongs. Each of these changes the provider type the payer evaluates. If you bill under supervision rules, review the [incident-to billing rules](/resources/incident-to-billing-rules) first, since those rules decide who may be shown as the billing provider.

### 4. A real policy exclusion

Some codes are limited by payer policy to certain provider types. A payer may decline to pay a specific procedure when billed by a provider category it does not recognize for that service, such as a care-management or screening code billed outside the specialty list. In this case the denial is correct. Pull the policy before you appeal, because appealing a valid exclusion costs time and leaves your denial rate unchanged.

### 5. Provider records changed and the payer was not told

New location, new group, new tax ID, a provider who switched employers: any of these can leave a mismatch between the claim and the payer's file. If a CO-170 appears suddenly on a code you have billed without trouble for months, suspect this one first. A recent credentialing or revalidation event is the usual trigger, so check the [Medicare revalidation due date guide](/resources/medicare-revalidation-due-date) if Medicare is involved.

## A step-by-step triage you can run in ten minutes

Take one denied claim and work through this order. Do not skip ahead to the appeal.

1. **Read the full remittance line.** Note the group code, the CARC, every RARC and any policy reference in the line-level detail.
2. **Confirm who was billed.** Check the billing NPI, rendering NPI, taxonomy code and the specialty your system shows for that provider on the date of service.
3. **Check the payer's file.** Use the provider portal or call provider services. Ask what provider type and specialty they hold for each NPI, and the effective date.
4. **Check the payer policy for the code.** Does it restrict provider type or specialty? Write down the policy name and date.
5. **Classify the denial.** Data error on your side, outdated payer record, or valid policy exclusion.
6. **Act on the class**, using the next section.

### An illustrative example

*This example is hypothetical and meant only to show the process.* A multi-specialty group bills a preventive counseling code under a nurse practitioner's NPI. Three claims come back CO-170 with N95. The biller finds the payer's record lists the nurse practitioner under the wrong specialty, entered when the provider joined from another practice. The payer's policy lists nurse practitioners as eligible for the code. The fix is a record correction with the payer, followed by resubmission of the claims within the filing window. Now change one fact: if the policy had not listed nurse practitioners at all, the denial would be correct and the right action would be to stop billing that code under that provider type and decide with the physician whether another pathway applies.

## How to fix it, by cause

### If it was a data error on your claim

Correct the provider fields and send a corrected claim, not a duplicate. Use the right frequency code for a replacement claim and follow the payer's corrected-claim instructions. Fix the source in your practice management system so every future claim is right.

### If the payer's record is wrong

Submit an update through the payer's enrollment or provider data channel. For commercial plans this commonly runs through CAQH and the payer's provider-update form. Once the record is fixed, ask for the claims to be reprocessed or resubmit them. Keep the confirmation of the change with the effective date. Our [medical credentialing process guide](/resources/medical-credentialing-process) explains where those records live, and [Medicare credentialing in Florida](/resources/medicare-credentialing-florida) covers the state-specific side.

### If it is a valid policy exclusion

Do not rebill the same line again and again. Options to discuss with the clinical team:

- Verify whether a different, properly supported code applies, and bill only what the documentation and the rules support.
- Check whether the service can be billed by an eligible provider who actually performed or properly supervised it. Never change the rendering provider to get paid, because the provider shown has to be the one who furnished the service under the rules.
- Ask the payer for a policy clarification or exception in writing, especially if your contract language differs from the public policy.
- Document the decision so staff stop billing the code that way.

Do not move the balance to the patient. Because the group code is CO, the contract generally bars billing the patient for the denied amount. Check your payer agreement for exceptions.

## Appeal or correct: which one?

Use a corrected claim when the information you sent was wrong. Use an appeal when the information was right and the payer applied the wrong policy or the wrong record. An appeal packet for CO-170 typically includes the remittance, the payer's own policy showing the provider type is eligible, proof of the provider's enrollment and specialty, and a short letter naming the claim numbers and the exact error. Keep it to one page of argument. Reviewers are looking for a policy citation, not a story.

Watch the clock. Filing and appeal deadlines run from your original dates, and a delay spent working the problem can turn a CO-170 into a [timely filing denial](/resources/timely-filing-limits). Many payers also reject appeals that arrive late.

## Prevent CO-170 before it happens

- **Verify provider data quarterly.** Compare each provider's specialty, taxonomy and NPI in your system against what each major payer has on file.
- **Update payers on every change.** New location, group, tax ID or added specialty should trigger a payer update checklist.
- **Build a payer rule list.** For your top 20 codes, note which payers restrict provider type or specialty, and add an edit in your claim scrubber.
- **Review denials by provider.** If one provider produces most CO-170 denials, that is a record problem, not coincidence.
- **Link credentialing and billing.** Billing should be told the same day a provider's enrollment status or specialty changes. Related adjustments like [CO-16](/resources/denial-code-co-16) often show the same root cause upstream.

## Frequently asked questions

### What does CO-170 mean?

It means the payer will not pay for the billed service when it is billed by this type of provider. CO indicates the adjustment is a contractual obligation, so the practice generally writes it off if the denial stands.

### Can I bill the patient for a CO-170 denial?

Generally no. The CO group code assigns the amount to the provider under the contract. Review your payer agreement, but a provider-type denial is not a patient responsibility adjustment.

### How is CO-170 different from CO-185?

CO-170 concerns the provider *type* not being paid for the service. CO-185 says the rendering provider is not eligible to perform the service billed, which usually points to that individual's status or enrollment.

### Does fixing a taxonomy code fix a CO-170 denial?

Only if the taxonomy or specialty mismatch was the cause. If the payer's policy excludes your provider type, a corrected taxonomy will not change the result and could be seen as misreporting. Match the data to the provider's true specialty.

### Should I appeal or resubmit?

Resubmit a corrected claim if your data was wrong. Appeal if your data was right and the payer's record or policy application was wrong. Confirm the deadline for either path first.

## How we help

QureVanta's [denial management](/services/denial-management) team traces recurring denials like CO-170 back to the provider record, claim data or policy behind them. Our [medical credentialing](/services/medical-credentialing) specialists keep payer enrollment, specialty and taxonomy data current so claims go out matching it, and our [claims submission](/services/claims-submission) service adds provider-level edits before claims reach the payer.

## Sources

- [X12: Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [X12: Remittance Advice Remark Codes](https://x12.org/codes/remittance-advice-remark-codes)
- [CMS: Remittance Advice Remark Codes and Claim Adjustment Group Codes](https://www.cms.gov/medicare/coding-billing/electronic-billing/remittance-advice-remark-codes)
- [NUCC: Health Care Provider Taxonomy](https://nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40)

> This article is general educational information, not legal or coding advice. Payer policies and code sets change, so verify current rules, your contract terms and each payer's published policy before acting.
