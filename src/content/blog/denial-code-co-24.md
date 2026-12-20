---
title: Denial Code CO-24: Managed Care and Medicare Advantage Claims Sent Wrong
description: CO-24 means the charges fall under a managed care or capitation plan. See how to find the right payer, rebill in time and stop January plan-switch denials.
category: Denial management
date: 2026-12-20
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797768525/qurevanta/blog/denial-code-co-24.jpg
services: pre-eligibility-verification, denial-management, claims-submission
---
Denial code **CO-24** means the payer considers the charges covered under a capitation agreement or managed care plan, so it will not pay this claim the way you sent it. The most familiar case: you billed Original Medicare, but on the date of service the patient was enrolled in a Medicare Advantage (MA) plan. The fix there is to identify the plan and bill the plan.

The other case is a true capitation arrangement. Your practice already receives a set payment for that member, and the service you billed is inside it. Those two situations look identical on the remittance and need opposite responses, so your first job is to work out which one you have. Rebilling a capitated service gets you nowhere, and writing off a misrouted MA claim throws away money the plan may owe you.

## What the code says

The claim adjustment reason code (CARC) 24 reads: *"Charges are covered under a capitation agreement/managed care plan."* The **CO** in front of it is the contractual obligation group code. CMS describes that group code, in connection with this exact reason code, as meaning the patient may not be billed for these services.

CMS has put the code to work on Medicare claims. A 2019 instruction (Change Request 10813) told contractors to use group code CO with CARC 24 on an edit that stops certain Part A outpatient claims for managed care enrollees from paying under Original Medicare, and it notes that those claims are set up to reject without appeal rights. If you bill professional claims, your remittance wording and remark codes may differ, so read them before deciding how to respond.

CO-24 is easy to confuse with two neighbors. [CO-22](/resources/denial-code-co-22) says another payer may be responsible under coordination of benefits. [CO-109](/resources/denial-code-co-109) says the claim is not covered by this payer or contractor and must go to the correct one. CO-24 is narrower: it points at managed care or capitation.

## What to do first

Work these five checks in order.

1. **Read the whole remittance.** Note every remark code and message. Some will name the plan or tell you that no appeal rights apply.
2. **Run eligibility for the date of service.** Today's coverage is not the question. A patient can be in a plan now that did not exist for them in November, or the reverse.
3. **Check your own contracts.** Is this patient on a capitation roster for your practice? If so, is the billed code on the list of capitated services or outside it?
4. **Check for an exception.** Hospice and clinical trials change who pays for an MA enrollee. Both are covered below.
5. **Note the other payer's deadline.** Do this before you correct anything, so the claim does not age out while it sits in a work queue.

## Finding the Medicare Advantage plan

For Original Medicare eligibility you need the patient's Medicare Beneficiary Identifier, first and last name, and date of birth. CMS says you can check through your Medicare Administrative Contractor's portal, through a billing agency, clearinghouse or software vendor, or through the HIPAA Eligibility Transaction System (HETS).

When the patient is an MA enrollee, the response shows the plan, the enrollment effective and termination dates, and plan contact information. That is what you need to rebill. CMS then directs you to send your eligibility query to the plan itself, because Medicare does not hold the plan's coverage and claims information. So the Medicare response tells you *who*, and the plan tells you *what*: network status, referral or authorization rules, cost sharing and filing limit.

Watch for the card problem. Plenty of patients hand over the red, white and blue Medicare card at every visit, including after they join a plan. Ask for every insurance card, and ask one direct question: "Did you join or change a health plan since your last visit?" Our guide to [insurance eligibility verification](/resources/insurance-eligibility-verification) covers what else to pull from the response.

## Rebilling the plan

A CO-24 from Medicare is a routing problem, so an appeal to Medicare is normally the wrong tool. Send a claim to the MA plan instead.

- Use the plan's member ID and payer ID. The Medicare number on the original claim is usually not what the plan matches on.
- Confirm whether the plan required prior authorization or a referral for the date of service. If it did and you have none, you may be trading a CO-24 for an authorization denial. See [CO-197](/resources/denial-code-co-197) for how to work that one.
- Find out your network status with that specific plan. Being enrolled in Medicare does not put you in an MA plan's network.
- Read the filing limit in your contract or the plan's provider manual. Do not assume you get the 12 months that Original Medicare generally allows.
- Keep the Medicare remittance. If the plan questions a late filing, it shows when and where you first billed. It does not guarantee the plan will waive its limit.

Then fix the patient account. Make the MA plan primary with the correct effective date and end-date the Original Medicare entry, or the next visit will repeat the mistake.

## When the service really is capitated

Under capitation, the plan or medical group pays a fixed amount per member for a defined set of services. A CO-24 on one of those services is often the expected result, not an error. Post it as a contractual adjustment under its own adjustment code so it does not sit in accounts receivable looking like unpaid money.

Dispute it only when your contract says the service is outside the capitation. Common things to compare are the carve-out list, the member's effective date on your roster and the provider or location named in the agreement. If the billed code is carved out, send the plan the contract language with your reconsideration request.

If you have no capitation agreement with this payer and the patient is not in a plan you recognize, call. Ask which entity holds the risk for this member on that date. It may be a medical group or a delegated organization with its own claims address.

## Two Medicare Advantage exceptions

Do not set up a rule that pushes every MA patient's claim away from Original Medicare. Some services still belong there.

### Hospice

CMS states that Original Medicare, not the MA organization, pays the hospice when an enrollee elects the benefit, and the claims processing manual keeps fee-for-service payment responsibility for non-hospice claims too from the election date ([Chapter 11](https://www.cms.gov/Regulations-and-Guidance/Guidance/Manuals/Downloads/clm104c11.pdf)). On professional claims, modifier **GW** marks a service not related to the terminal condition, and modifier **GV** is used by an attending physician who is not employed or paid under arrangement by the hospice. Institutional claims use condition code 07 for treatment of a non-terminal condition. If the patient revokes hospice, fee-for-service responsibility continues until the first day of the following month.

### Qualifying clinical trials

For trials covered under National Coverage Determination 310.1, Original Medicare covers the routine costs for all Medicare enrollees, including those in MA plans. These claims carry clinical trial coding, such as modifier Q1 for routine care, diagnosis code Z00.6 and the trial's registry number, so check the current billing instructions before sending one. Other study types, including device (IDE) studies, can be the MA plan's responsibility.

## If the plan later drops the patient retroactively

Occasionally an MA plan disenrolls a patient back to a date before your service, then takes its payment back. By then Original Medicare's 12-month window may be tight or gone. CMS allows a filing extension when the plan recovered its payment 6 months or more after the service and the other conditions are met. You need proof of the earlier MA enrollment, of the notice that the patient is no longer enrolled, of the disenrollment date and of the recoupment. If approved, the extension runs through the end of the 6th calendar month after the month of the recoupment. Save the plan's recoupment letter the day it arrives.

## A worked example (illustrative)

The practice, patient and dates here are invented.

1. A patient is seen on January 12. The front desk copies the Medicare card already on file and marks Original Medicare as primary.
2. The claim comes back with CO-24.
3. The biller runs eligibility for January 12 and finds an MA plan effective January 1. The patient joined during fall open enrollment.
4. The plan portal shows that the practice is in network, no authorization was needed for the visit, and the filing limit is listed in the contract.
5. The biller updates the account, sends a new claim to the plan and sets a follow-up date.
6. The biller then searches the schedule for other Medicare patients seen since January 1 whose eligibility was not rechecked, and verifies them before their claims go out.

Step 6 is the one worth copying. One CO-24 in January often means there are more behind it.

## Stopping the January wave

Medicare's fall Open Enrollment runs October 15 through December 7, and those changes take effect January 1. After that, the Medicare Advantage Open Enrollment Period runs January 1 through March 31: people already in an MA plan can switch plans or return to Original Medicare, with coverage starting the first of the month after the plan gets the request. So verification done in January can be out of date in February.

Use this checklist from now through April:

- Reverify every Medicare patient at their first visit of 2027, even established ones.
- Reverify MA patients again each month through April.
- Compare the plan in your system with the eligibility response, not with last year's card.
- Run batch eligibility a few days before scheduled visits so there is time to get authorizations.
- Keep a list of the MA plans you are in network with and tell schedulers which ones you are not.
- Hold claims where eligibility shows an MA plan and the account says Original Medicare.
- Count CO-24 lines by week and by front desk location to see where the check is being skipped.

Commercial and Medicaid managed care members change plans too, so apply the same habit there. While you are preparing for January, review how your team handles the [2027 Part B deductible reset](/resources/medicare-part-b-deductible-2027).

## Frequently asked questions

### Can I bill the patient for a CO-24 denial?

Not on the strength of the CO-24 itself. CO is a contractual obligation code, and CMS notes the patient may not be billed for these services. If you then bill the correct plan, any copay or coinsurance comes from how that plan processes the claim and from your contract.

### Is CO-24 a denial or a contractual adjustment?

It can act as either. On a capitated service it records that you were already paid through the capitation. On a misrouted claim it behaves like a denial, because nobody will pay until the right payer receives a claim.

### Should I appeal CO-24?

Do not appeal to Medicare when the patient was in fact in an MA plan. Bill the plan. If the eligibility record is wrong and the patient had no MA coverage on that date, have the record corrected and follow your Medicare contractor's instructions for resubmitting or reopening the claim.

### Why did CO-24 appear when the patient says they have Medicare?

Both things can be true. MA enrollees still have Medicare, but their plan handles most claims. Patients often describe this as "I have Medicare" and show the older card.

## How we help

CO-24 is mostly an intake problem that shows up weeks later. Our [pre-eligibility verification](/services/pre-eligibility-verification) service checks plan type and effective dates before the visit, and our [denial management](/services/denial-management) team sorts capitated adjustments from misrouted claims, rebills the right payer and reports where the errors start.

## Sources

- [CMS Transmittal 2308, Change Request 10813: Medicare Advantage claim edit](https://www.cms.gov/Regulations-and-Guidance/Guidance/Transmittals/2019Downloads/R2308OTN.pdf)
- [CMS MLN8816413: Checking Medicare Eligibility](https://www.cms.gov/files/document/mln8816413-checking-medicare-eligibility.pdf)
- [Medicare Managed Care Manual, Chapter 4](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/mc86c04.pdf)
- [Medicare Claims Processing Manual, Chapter 1 (filing limits)](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c01.pdf)
- [Medicare.gov: Joining a plan](https://www.medicare.gov/basics/get-started-with-medicare/get-more-coverage/joining-a-plan)

> This article is general educational information, not legal, billing or coverage advice. Payer rules, contracts and deadlines change, so verify current requirements with the plan or Medicare contractor before acting on any claim.
