---
title: Denial Code CO-31: Patient Cannot Be Identified as Our Insured and How to Fix It
description: CARC 31 means the payer could not match your patient to a covered member. Learn the common causes, a step-by-step fix, and how to stop identity denials at the front desk.
category: Denial management
date: 2026-12-15
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797336316/qurevanta/blog/denial-code-co-31.jpg
services: denial-management, pre-eligibility-verification, ar-follow-up
---
Denial code **31** means the payer looked at your claim and could not find your patient in its member file. The official claim adjustment reason code (CARC) wording is short: *"Patient cannot be identified as our insured."* Nothing in that sentence says the service was unnecessary or badly coded. The payer is saying it cannot tie this claim to a person it covers.

That makes CARC 31 one of the more fixable denials, and also one of the more annoying, because the cause is almost always a data problem that started before the visit. The member ID has a typo. The name on the claim does not match the card. The coverage ended in October and nobody asked. Fix the data, resubmit, and the claim usually moves. Skip the diagnosis and you will rebill the same bad information and collect a second denial.

## What CO-31 tells you, and what it does not

X12 publishes CARC 31 with the wording above (the entry has been in the code list since 1995). The group code printed next to it on your remittance matters as much as the number:

- **CO (contractual obligation)** means the payer is putting the loss on the provider. You cannot bill the patient for a CO-31 denial just because the claim failed. Fix the claim first.
- **PR (patient responsibility)** means the payer is pointing at the patient. Even then, confirm the identity problem is real before you send a statement. If the denial happened because your registration had a typo, the patient did nothing wrong.

CARC 31 is also not the same as a coverage-termination denial. If the payer recognises the member but says coverage was not active on the date of service, you are looking at a different problem. Our guide to [denial code CO-27](/resources/denial-code-co-27) covers that. CO-31 is about matching the person, not about the dates.

## The usual causes, ranked by how often we see them

Payers match a claim to a member using a handful of fields: member ID, name, date of birth, and sometimes subscriber information. When any of those fails to match, the claim drops out. In practice the causes cluster like this.

1. **Member ID keyed wrong.** Transposed digits, a missing prefix or suffix, a letter O typed for a zero. Commercial plans often print a three-letter prefix on the card that gets left off.
2. **Name or date of birth mismatch.** Nicknames, hyphenated surnames, a married name the plan has not updated, and swapped month/day entries all cause misses.
3. **Wrong person as subscriber.** The patient is a dependent, but the claim lists the patient as the subscriber (or the reverse), so the ID is attached to the wrong record.
4. **Old or replaced ID.** The patient got a new card, changed plans at open enrollment, or was moved to a different product, and the old ID is still in your system.
5. **Coverage that never existed or has ended.** The patient brought a card that was no longer active, or the plan's records show someone else as the member.
6. **Wrong payer or wrong plan.** The ID is real but belongs to a different carrier, a Medicare Advantage plan instead of Original Medicare, or a different state Medicaid program.
7. **Medicare identifier problems.** Details below.

## Medicare: the MBI rules that trip people up

For Original Medicare, CMS says the Medicare Beneficiary Identifier (MBI) is 11 characters long, made up only of numbers and uppercase letters with no special characters, and it does not use the letters S, L, O, I, B or Z. CMS also states that providers must submit claims using MBIs regardless of the date of service, with a few exceptions (appeals and audits, certain claim-status inquiries and some span-date claims with older dates).

Two practical consequences for your front desk:

- An ID with a letter O, I or L in it is wrong on its face. A zero that was typed as an O is the classic example.
- If you are still holding a legacy health insurance claim number (HICN) in your system for a recent date of service, that is a data-cleanup task today.

CMS's guidance for providers also covers the case where the MBI has changed. If a eligibility response comes back as an invalid member ID, the MBI may have been replaced, and the recommended path is to run a historic eligibility search to find the termination date of the old MBI. Your Medicare Administrative Contractor (MAC) offers a secure MBI look-up tool through its portal, which requires registration for the portal. Claims whose dates of service fall entirely after the effective date of the new MBI should use the new one.

Before you spend time on a Medicare patient's CO-31, rule out the simplest explanation: the patient has Part A but not Part B, or switched to a Medicare Advantage plan and the claim should have gone to that plan. Your eligibility response should show both.

## A worked example (illustrative)

Suppose a primary care office sees a patient, "Maria Gonzalez-Reyes," on a Tuesday. At check-in, the front desk types the name as "Maria Gonzalez" and keys the member ID from the card. The claim goes out on Thursday. Eight days later the remittance shows CO-31 on the line.

Here is how a biller would work it:

1. **Pull the claim and the registration screen side by side.** The name field says Gonzalez. The card says Gonzalez-Reyes.
2. **Run eligibility again** using the full name, date of birth and ID exactly as on the card. The eligibility response returns an active member record, but under the hyphenated surname.
3. **Correct the patient record** in the practice management system so the claim and future claims carry the matching name.
4. **Submit a corrected claim** (or a new claim, depending on how that payer wants denied claims handled), and note in the account who changed what and when.
5. **Add a note to the registration checklist** that this plan requires the surname exactly as printed on the card.

Nothing about that case required an appeal. The claim was wrong; the correction was clerical. Most CO-31 work looks like this.

## Step-by-step: how to work a CO-31 denial

1. **Check the group code and any remark codes on the remittance.** Remark codes sometimes narrow the cause (a missing ID, a name mismatch). Do not guess from the CARC alone.
2. **Compare the claim to the card.** Get a copy of the front and back of the insurance card from the patient file. Check the ID, group number, name spelling, date of birth and relationship to the subscriber against what you billed.
3. **Run a fresh eligibility inquiry for the date of service.** Use the patient's identifiers exactly as they appear on the card. If it returns nothing, try the subscriber's information, or search with different combinations (ID and date of birth only, for example). Our overview of [insurance eligibility verification](/resources/insurance-eligibility-verification) lists what a good response contains.
4. **If eligibility finds the patient under different details, update your records to match.** Then correct and resubmit.
5. **If eligibility finds nothing, call the patient.** Ask for the card, confirm the plan name and ID, and ask whether coverage changed recently. A quick phone call at this stage saves weeks.
6. **Check for other coverage.** The patient may have a second plan where they are the member. If so, the correct payer might be someone else, which overlaps with [denial code CO-22](/resources/denial-code-co-22).
7. **Resubmit within the filing window.** Do not let a CO-31 sit while you wait for the patient to call back. Check the payer's [timely filing limit](/resources/timely-filing-limits) and calendar the deadline.
8. **If the patient has no active coverage at all,** convert the account to self-pay according to your financial policy and the payer contract, and tell the patient promptly. Do not bill the patient until you are sure the coverage truly does not exist.

Be careful with resubmission wording. Sending the identical claim again without changes usually triggers a duplicate response, which is its own problem. See [denial code CO-18](/resources/denial-code-co-18) if that happens.

## How CO-31 differs from similar denials

Billers sometimes confuse these. A quick way to separate them:

- **CO-31:** the payer cannot match the person.
- **CO-27:** the payer finds the person but coverage was not active on that date.
- **CO-22:** the payer finds the person but thinks another payer should pay first.
- **CO-16:** the claim lacks required information. See [denial code CO-16](/resources/denial-code-co-16).

If you are unsure which applies, the eligibility response usually decides it.

## Prevention at the front desk

Most identity denials are visible on the day of service. A few habits remove most of them:

- Scan the front and back of the card at every visit, not just the first one. Patients change plans without telling anyone.
- Ask the patient to confirm the spelling of their name as it appears on the card, and enter it that way.
- Run eligibility before the visit, not after the claim bounces. Practices that do this at scheduling catch the patient who is on the wrong plan while there is still time to ask them to bring the right card.
- Make the subscriber relationship a required field. A dependent entered as the subscriber is one of the quietest causes of CO-31.
- Track CO-31 denials by registration staff member and by payer. A pattern points to a training gap or a payer-specific format issue. Your [clean claim rate](/resources/clean-claim-rate) will show the impact.

## Frequently asked questions

### What does denial code CO-31 mean?

The payer could not identify the patient as its insured. The official wording is "Patient cannot be identified as our insured." It is almost always caused by a mismatch between the claim and the payer's member file, such as a wrong ID, name, date of birth or subscriber.

### Can I bill the patient for a CO-31 denial?

Not automatically. With a CO group code, the payer is not assigning the amount to the patient. Even with a PR group code, confirm whether the problem is a registration error on your side before sending a statement. If the patient truly has no active coverage, follow your self-pay policy and any payer contract terms.

### Do I need to file an appeal for CARC 31?

Usually no. A corrected or resubmitted claim with the right patient information is the normal fix. An appeal makes sense only if the payer's records are wrong and the patient can prove coverage, in which case the payer may need to correct its own file first.

### What if the patient's Medicare number is rejected?

Check that the MBI has 11 characters with no excluded letters (S, L, O, I, B, Z), then use eligibility tools to confirm the number is current. If it returns an invalid member ID response, search historic eligibility and use your MAC's portal to look up the current MBI.

## How we help

Identity denials are cheap to prevent and expensive to ignore. Our [pre-eligibility verification](/services/pre-eligibility-verification) team checks coverage before the visit, our [denial management](/services/denial-management) team works CO-31 and related denials to root cause, and our [A/R follow-up](/services/ar-follow-up) staff makes sure corrected claims are tracked until they pay.

## Sources

- [X12 Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [CMS: New Medicare Card and the MBI](https://www.cms.gov/medicare/new-medicare-card)
- [CMS: New Medicare Card for providers and office managers](https://www.cms.gov/training-education/partner-outreach-resources/new-medicare-card/providers-office-managers)

> This article is general educational information, not legal or coverage advice. Payer rules and code descriptions change, so verify current requirements with each payer and with official sources before acting.
