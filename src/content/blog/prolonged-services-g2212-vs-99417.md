---
title: Prolonged Office Visits: G2212 vs 99417, Time Thresholds and Billing Rules
description: Medicare pays prolonged office visits with G2212, not CPT 99417. See the exact minute thresholds, when to use each code, and a documentation checklist.
category: Coding
date: 2027-01-02
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,g_auto,w_1200,h_720/v1798891525/qurevanta/blog/prolonged-services-g2212-99417.jpg
services: coding-audit, charge-entry, claims-submission
---
If you bill Medicare for a long office visit, the add-on code is **HCPCS G2212**, not CPT +99417. Medicare also starts counting prolonged time later than CPT does: for a level 5 established visit, G2212 is reportable at 69 minutes of total time, while the CPT add-on code starts at 55. Bill 99417 to Medicare and you are using a code the program does not use for this purpose, which invites a rejection or a payment adjustment.

The rest of this guide covers the minute-by-minute thresholds, which payers want which code, what counts toward the clock, and a short worksheet your coders can use before a prolonged code goes on a claim.

## The short version

- Both codes are add-ons. They only go on a claim next to a primary office or outpatient E/M code, and only when you chose the visit level by **total time**, not by medical decision-making.
- Medicare's code is G2212. CPT's code is 99417. The time rules differ.
- Each unit is a full 15 minutes. Fourteen extra minutes is zero units.
- Total time means the practitioner's own time on the date of the encounter, including the time spent on the primary visit.

## How the thresholds work

The office visit time ranges come from CPT, and both code sets measure from the top of level 5. The difference is where "extra" begins.

CPT's 99417 counts each 15 minutes beyond the minimum time of the primary code. For an established patient at 99215 (40 minutes minimum), that puts the first unit at 55 minutes. For a new patient at 99205 (60 minutes minimum), the first unit is at 75 minutes. These thresholds appear in the time tables published by professional societies such as the AAFP, based on the CPT code set.

Medicare's G2212 is measured from the **maximum** time of the primary code. CMS's Medicare Learning Network (MLN) E/M booklet (May 2026 edition) lists these totals:

- 99215 alone: 40 to 54 minutes
- 99215 plus one G2212: 69 to 83 minutes
- 99215 plus two G2212: 84 to 98 minutes
- 99215 plus three or more G2212: 99 minutes or more, adding one for each additional 15 minutes
- 99205 alone: 60 to 74 minutes
- 99205 plus one G2212: 89 to 103 minutes
- 99205 plus two G2212: 104 to 118 minutes

Notice the gap. An established-patient visit that runs 60 minutes supports 99215 for Medicare and nothing more. The same visit reported to a commercial plan that follows CPT could support 99215 plus one unit of 99417, because 60 is past 55. That is why a biller needs to know the payer before assigning units.

### A quick side-by-side

- **Established patient, one prolonged unit:** CPT 99417 at 55 minutes or more; Medicare G2212 at 69 minutes or more.
- **New patient, one prolonged unit:** CPT 99417 at 75 minutes or more; Medicare G2212 at 89 minutes or more.

## Which payers want which code

Medicare's own guidance says to report prolonged E/M services using Medicare-specific coding, so traditional Medicare uses G2212. What other payers do varies. Many commercial plans accept either code, some follow CMS and require G2212, and others follow CPT. Medicare Advantage plans set their own policies under their contracts, so confirm each one.

The practical move is to build the rule into your payer setup instead of relying on whoever codes the visit to remember it. If your practice management system lets you map a billing rule by payer, map it once: Medicare and the plans that follow it get G2212 with the CMS threshold; plans that publish a CPT-based policy get 99417 with the CPT threshold. If a policy is unclear, ask the payer in writing and save the answer with the payer's profile.

## What counts toward total time

The time rules come from CPT's E/M guidelines, and CMS points providers to them for qualifying activities. In plain terms, you can count the practitioner's own work on the date of the visit, whether or not the patient was in the room. Typical activities include:

- Reviewing records, labs or imaging for that visit
- Taking the history and examining the patient
- Counseling the patient or family
- Ordering tests, medications or referrals
- Documenting in the record
- Coordinating care with other clinicians, when it is done by the practitioner

What does not count: clinical staff time, time on a different date, and time spent on separately billed services. A procedure done during the same visit has its own code, so its minutes do not count toward the E/M time.

Two more rules from the MLN booklet matter for prolonged services:

- **Date of service only.** For office visits, the total time is all the reportable time you spend with the patient on the date of the visit.
- **Split or shared visits.** For prolonged visits in a facility setting, CMS says that starting in 2024 the practitioner who bills must have performed more than 50% of the total time (the substantive portion). Time is not simply added up and given to whoever signs.

## What you cannot bill with it

CMS lists G2212 as an add-on to CPT 99205, 99215 or 99483 (the cognitive assessment and care planning visit). The MLN booklet also says not to report G2212 on the same date as CPT 99358, 99359, 99415 or 99416, and not for fewer than 15 additional minutes.

Prolonged services outside the office also have their own Medicare codes. G0316 applies to certain hospital inpatient or observation visits, G0317 to nursing facility visits and G0318 to home or residence visits. Do not use G2212 for those. CMS also says not to report prolonged services with emergency department visits or critical care, and that you must use time to choose the visit level in each case.

Another trap is level selection. If you choose 99215 from medical decision-making (MDM) because the case was high complexity, you cannot then add a prolonged code just because the visit was long. The prolonged code depends on a level picked by time. Practices that document time well often choose time for long visits for this reason. Our [CPT 99214 guide](/resources/cpt-99214-explained) walks through the MDM-versus-time choice for the lower levels.

## A worked example (illustrative)

A Medicare patient with several chronic conditions comes in for a visit. The physician's documented time on the date of service:

- Reviewing outside records and labs before the visit: 12 minutes
- Face-to-face history, exam and counseling: 48 minutes
- Orders, referral letters and documentation after the visit: 15 minutes

Total: 75 minutes. The patient is established.

1. **Confirm the level was chosen by time.** The note says "Total time on date of encounter: 75 minutes" and lists the activities.
2. **Apply the Medicare table.** 99215 covers 40 to 54 minutes, and 69 to 83 minutes supports 99215 plus one unit of G2212.
3. **Bill 99215 and G2212 x 1.** Not 99417, and not two units: 84 minutes is the start of the second.
4. **Check for overlap.** If the physician also billed a separately reportable procedure or another timed service that day, remove those minutes first.

If the patient had been a commercial member and the plan follows CPT, the picture changes. Units start at 55 and 70 minutes, so the same 75 minutes would support 99215 plus 99417 x 2. One visit, two different unit counts, which is exactly why the payer rule has to come before the unit count.

## Documentation checklist before you bill

1. Does the note state that the visit level was selected by total time?
2. Is the total time recorded in minutes, for the date of the visit only?
3. Are the activities listed, in a way a reviewer could match to the time?
4. Was any time counted that belongs to a separately billed service, staff, or another date?
5. Is the time the billing practitioner's own, or properly split under the split or shared rules?
6. Does the unit count match the payer's rule (G2212 thresholds for Medicare, CPT thresholds where the payer follows CPT)?
7. Do the medical necessity and the diagnoses support the extra time?

Templates that auto-fill a round number like "60 minutes" on every long visit are a frequent audit finding. A note that reads the same on every chart does not support the time claimed. The [medical coding audit guide](/resources/medical-coding-audit-guide) explains how reviewers sample E/M records, and it is worth running a small time-based audit of your own before a payer does.

## Common denial and audit triggers

- **99417 sent to Medicare.** The program's guidance calls for G2212, so expect an edit or rejection.
- **Units beyond the time documented.** Time is the only basis for the add-on, so the note must reach the threshold.
- **Prolonged code with an MDM-selected level.** The claim does not match the documentation method.
- **Same-day conflicts.** G2212 billed with 99358, 99359, 99415 or 99416.
- **Repeated identical times.** Suggests cloned documentation rather than recorded minutes.

If a prolonged line is denied, look at the remittance codes first. Our guides to [modifier 25](/resources/modifier-25-explained) and [new versus established patients](/resources/new-patient-vs-established-patient) help with two other frequent causes of E/M denials on the same claim, and the [denial management](/services/denial-management) process is the right place to track and appeal the rest.

## Frequently asked questions

### Can I bill 99417 to Medicare?

Not for prolonged office visits. CMS tells providers to report prolonged services with Medicare-specific codes, and for office and outpatient visits that code is G2212.

### How many minutes do I need for G2212 with a 99215?

CMS's MLN E/M booklet shows 69 minutes of total time on the date of the visit for one unit of G2212 with 99215, and 84 minutes for two. Established 99205 visits need 89 minutes for the first unit.

### Can I bill a prolonged service when I chose the visit level by MDM?

No. The prolonged add-on depends on selecting the primary visit level by total time. A visit that is long but leveled by MDM does not qualify.

### Can nurses' or medical assistants' time count?

No. The time counted is the billing practitioner's own time. Clinical staff time is not added. In a facility setting, split or shared visits follow their own rules, including the more-than-50% substantive portion requirement.

## How we help

Time-based coding is easy to get wrong when several payers use different rules for the same visit. Our [coding audit](/services/coding-audit) team reviews a sample of your prolonged E/M claims against the documentation, and our [claims submission](/services/claims-submission) staff can set payer-specific rules so G2212 and 99417 go to the right plans.

## Sources

- [CMS Medicare Learning Network: Evaluation and Management Services booklet (MLN006764, May 2026)](https://www.cms.gov/Outreach-and-Education/Medicare-Learning-Network-MLN/MLNProducts/Downloads/eval-mgmt-serv-guide-ICN006764.pdf)
- [AAFP: Time and medical decision-making levels for evaluation and management services](https://www.aafp.org/family-physician/practice-and-career/getting-paid/coding/evaluation-management/time-and-medical-decision-making-levels-evaluation-and-management.html)

> This article is general educational information, not legal or coding advice. Medicare and payer rules change, so verify the current requirements with your Medicare Administrative Contractor and each payer before billing.
