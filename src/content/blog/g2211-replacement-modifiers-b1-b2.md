---
title: G2211 Is Replaced by Modifiers B1 and B2 in 2027: How to Bill Them
description: G2211 ends for 2027 dates of service. See how modifiers B1 and B2 work, who can use each, the modifier 25 rule, sample dollar math and a setup plan.
category: Coding
date: 2026-12-16
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797422794/qurevanta/blog/g2211-replacement-modifiers-b1-b2.jpg
services: coding-audit, charge-entry, claims-submission
---
For dates of service on or after January 1, 2027, Medicare replaces the add-on code G2211 with two modifiers that go directly on the E/M visit line. **B1** raises the payment for that visit by 16%. **B2** raises it by 32% and is limited to practitioners in certain accountable care organizations (ACOs). There is no second claim line any more.

The clinical test for using them is essentially the one you already apply to G2211, and so is the modifier 25 restriction. What changes is the mechanics: where it sits on the claim, how much it pays at each visit level, and how your software decides to add it. Visits on December 31, 2026 or earlier still use G2211, even if you submit them in January.

## The two modifiers side by side

**Modifier B1**

- Any practitioner who can bill office, outpatient, home or residence E/M visits may use it when the visit qualifies.
- Valued at 16% of the base E/M code.
- Tied to being the continuing focal point for the patient's health care, or to ongoing care for a single serious or complex condition.

**Modifier B2**

- Limited to participants, professionals and providers/suppliers in a Medicare Shared Savings Program ACO, and to Participant Providers in the new LEAD Model. The final rule also lets ACO Primary Care Flex participants use it.
- Valued at 32% of the base E/M code.
- Same underlying visit complexity and continuity requirement.
- Optional. An eligible ACO practitioner chooses B2, B1 or neither for each visit, based on what the visit supports.
- May be used for any Medicare patient the practitioner treats, not only patients assigned or aligned to the ACO.

Being in an ACO does not turn every visit into a B2 visit. CMS said in the final rule that it does not expect all E/M services from ACO participants to meet the longitudinal care standard, and that each code or modifier billed has to be medically reasonable and necessary. A scrubber rule that stamps B2 on every E/M for an ACO provider is a compliance problem waiting to be found.

## Which visits can carry B1 or B2

The modifiers attach only to office or other outpatient E/M visits and home or residence E/M visits. For reference, those are the families G2211 could be reported with:

- Office and outpatient: CPT 99202-99205 and 99211-99215
- Home or residence: CPT 99341, 99342, 99344, 99345 and 99347-99350

They do not apply to hospital inpatient, emergency department or nursing facility visits. The final rule also says they may not be used with E/M visits in skilled nursing facilities, rural health clinics, federally qualified health centers or critical access hospitals.

Telehealth is allowed. If an office or home visit is furnished by telehealth and every other requirement is met, B1 or B2 can go on it. Those claims may already carry telehealth modifiers, so read our guide to [2027 Medicare telehealth billing](/resources/medicare-telehealth-billing-2027) before building the edit.

## When the visit actually qualifies

The question is about the relationship between the practitioner and the patient, more than how sick the patient looks on that particular day. CMS's published G2211 guidance is the best working reference, because the final rule carries the concept over to the modifiers.

A visit is a good candidate when:

- The practitioner is the patient's ongoing home base for care, as a primary care clinician usually is. Even a routine sick visit can qualify in that relationship.
- A specialist is managing a single serious or complex condition over time. CMS gives HIV and sickle cell disease as examples.
- A team-based practice shares that continuing responsibility, so a colleague covering the visit may also qualify if all other requirements are met.

A visit is a poor candidate when the relationship is discrete, routine or time-limited. CMS's examples include a mole removal, a simple virus, seasonal allergy counseling, initial onset reflux and fracture treatment, where the practitioner has not taken on ongoing responsibility for the patient.

No specific diagnosis code unlocks G2211, and CMS has not set extra documentation requirements for it. That does not mean the chart can be silent. Reviewers can look at diagnoses, the assessment and plan, and claims history to confirm the relationship. A short, patient-specific line does more than a template phrase. An illustrative example: "Continuing primary care for this patient. Today's knee pain reviewed against CKD stage 3; avoiding NSAIDs. Recheck kidney function at next diabetes follow-up."

## The modifier 25 rule

This was the open question when the final rule came out, and the answer is in the rule text: CMS did not change the policy. The E/M visit cannot earn the visit complexity payment when it is reported with [modifier 25](/resources/modifier-25-explained), with one group of exceptions. It is still payable when the same-day service is:

- An annual wellness visit
- Vaccine administration
- Another Medicare Part B preventive service, including the Initial Preventive Physical Examination

So a problem visit billed with modifier 25 next to an annual wellness visit can still take B1. A problem visit billed with modifier 25 next to a joint injection should not.

### How this meets the new same-day payment reduction

The same final rule adds a 20% reduction when an office or outpatient E/M visit is performed on the same day as a procedure with a 0-day global period, by the same practitioner or one of the same specialty in the same group. The highest-valued service is paid in full and the others are paid at 80%.

Put the two rules together and a same-day procedure visit can lose twice compared with what a biller might expect: no B1 on the modifier 25 visit, and a reduced payment on whichever service is valued lower. Neither one is a denial you can appeal when it has been applied correctly. Our [2027 fee schedule final rule overview](/resources/cms-2027-physician-fee-schedule-final-rule) works through an example of the 80% payment.

## What it pays: the percentage changes the math

G2211 adds the same amount whether it rides on a level 2 or a level 5 visit. A percentage does not. In explaining the change, CMS noted that G2211 carries 0.52 total non-facility relative value units (RVUs). That added about 29% to the value of a 99212 (1.78 RVUs) but only about 9% to a 99215 (5.76 RVUs).

Here is an illustrative comparison using those RVU figures from the rule's discussion and the 2027 non-qualifying conversion factor of $32.63, before any geographic adjustment:

**99212**

- Old flat add-on value (0.52 RVU): about $16.97
- B1 at 16%: about 0.28 RVU, or $9.29
- B2 at 32%: about 0.57 RVU, or $18.59

**99215**

- Old flat add-on value (0.52 RVU): about $16.97
- B1 at 16%: about 0.92 RVU, or $30.07
- B2 at 32%: about 1.84 RVU, or $60.14

These are not your allowed amounts. Final 2027 RVUs for each code, your locality and your qualifying APM status all change the result. The pattern is what matters: with B1, visits valued below about 3.25 total RVUs gain less than the old flat value, and visits above it gain more. A practice heavy in lower-level visits should not assume B1 is a like-for-like swap for G2211. Model it with your own level distribution, including how often you bill [99214](/resources/cpt-99214-explained).

## What happens to physician productivity reports

This is the item billing teams most often leave off the list. G2211 carried work RVUs. B1 and B2 add payment but no separate work RVU value, so a compensation formula based on work RVUs will show a drop even when collections hold up or rise.

CMS acknowledged the shift and published a public use file with the final rule that maps the B1 and B2 values to comparable RVUs at each E/M level. It is listed with the downloads for the CY 2027 final rule. Whoever runs provider compensation should see it before the first 2027 productivity report goes out. Check your employment agreements too, since the fix may be a contract question and not a billing one.

## A setup plan before the first 2027 claim

1. **Split the logic by date of service.** G2211 for 2026 dates, B1 or B2 for 2027 dates. Date your scrubber rules so that late December charges entered in January are not rewritten.
2. **Turn off G2211 for 2027.** Remove it from 2027 superbills, order sets, charge master entries and auto-add rules.
3. **Confirm your software accepts B1 and B2.** Ask your EHR, practice management and clearinghouse vendors separately. One of the three being ready is not enough.
4. **Check modifier slots.** Some systems allow only four modifiers per line. CMS points to the manual instruction for more than four: report modifier 99 in the fourth position and list the additional modifiers in the claim narrative. Test that path with your clearinghouse.
5. **Build the ACO roster.** Flag exactly which rendering providers are eligible for B2, and set an owner to update the list when people join or leave.
6. **Write the modifier 25 edit.** Hold any line with 25 plus B1 or B2 unless an allowed preventive service is on the same date. If a minor procedure is also billed that day, send it to a person for review.
7. **Keep the decision with the clinician.** Give providers a two-question prompt: am I the continuing focal point, or am I managing a serious or complex condition over time? Is that visible in today's note?
8. **Ask your commercial and Medicare Advantage plans.** The final rule does not dictate how Medicare Advantage organizations pay contracted providers. Get each major plan's position in writing: G2211, B1 and B2, or neither.
9. **Watch the first remittances.** For the first few weeks, compare paid amounts on B1 lines with the expected 16%. A modifier that is accepted but not priced produces no denial, only a quiet underpayment.

That last step is the easiest to miss. Payment posting that matches only on denial codes will sail past a line paid at the base rate. Build an expected-amount check, or pull a manual sample each week in January and February.

## Sample decisions

These scenarios are illustrative.

- **Established primary care patient with diabetes and hypertension, office follow-up, no other service.** B1 is supportable if the continuing relationship shows in the record.
- **Same patient, annual wellness visit plus a separately identifiable problem visit with modifier 25.** B1 can go on the problem visit, because the same-day service is preventive.
- **Same patient, problem visit with modifier 25 plus a minor procedure.** No B1.
- **Urgent care visit for a simple virus, no continuing relationship.** No B1.
- **Specialist following a patient with HIV as part of ongoing care.** B1 is supportable.
- **Eligible ACO primary care provider, complex longitudinal visit.** B2 may be reported in place of B1.

## Frequently asked questions

### Is G2211 deleted in 2027?

It stops being payable by Medicare for 2027 dates of service, replaced by modifiers B1 and B2. Keep it available for 2026 dates that are still unbilled, being corrected or under appeal.

### Can B1 be billed with modifier 25?

Only in the preventive situations: the same-day service is an annual wellness visit, vaccine administration or another Part B preventive service. In other modifier 25 cases, the visit complexity payment is not allowed.

### Do patients pay coinsurance on B1 and B2?

Part B coinsurance and deductible apply to G2211 today, and the modifiers raise the payment for the E/M visit itself, so expect patient shares to move with it. CMS acknowledged that the higher ACO modifier increases beneficiary cost sharing. Brief your front desk before statements go out.

### Can we report both B1 and B2 on the same visit?

Treat them as alternatives. The final rule describes an ACO practitioner appending B1, B2 or no modifier, depending on the visit.

### Will commercial insurers use B1 and B2?

Not automatically. Some plans pay G2211 and some do not, and each sets its own timing for new modifiers. Verify by payer before changing rules for non-Medicare claims.

## How we help

The switch is small on paper and touches charge capture, edits, posting and provider education at once. Our [coding audit](/services/coding-audit) reviews whether notes support the visit complexity being billed, and our [charge entry](/services/charge-entry) and [claims submission](/services/claims-submission) teams help set date-based modifier rules and monitor how payers respond.

## Sources

- [Federal Register: CY 2027 Physician Fee Schedule final rule](https://www.federalregister.gov/documents/2026/11/09/2026-22743/medicare-and-medicaid-programs-cy-2027-payment-policies-under-the-physician-fee-schedule-and-other)
- [CMS: CY 2027 Medicare Physician Fee Schedule final rule fact sheet](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule)
- [CMS: Frequently Asked Questions about HCPCS code G2211](https://www.cms.gov/files/document/hcpcs-g2211-faq.pdf)

> This article is general educational information, not coding, legal or financial advice. Medicare rules and payer policies change, so verify current CMS guidance, your Medicare Administrative Contractor's instructions and each payer's policy before billing.
