---
title: New Patient vs Established Patient: The 3-Year Rule Explained
description: Who counts as a new patient in medical billing, how the three-year rule works, which CPT codes change, and how to fix a B16 new patient denial.
category: Coding
date: 2026-12-13
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797163542/qurevanta/blog/new-patient-vs-established-patient.jpg
services: coding-audit, charge-entry, medical-credentialing
---
A patient is **new** if they have had no face-to-face professional service from the billing physician, or from another physician of the same specialty in the same group practice, in the previous three years. If they have, they are **established**, even if the problem is brand new, the chart was archived, or you are seeing them at a different office.

That one question decides which code family you use. For office visits it is 99202–99205 for new patients and 99211–99215 for established patients. Get it wrong and the claim can be denied, paid and later taken back, or billed lower than the work supports. Below is how to answer it in the cases that trip up billing teams: new doctors, nurse practitioners, on-call coverage, test-only encounters and mixed-specialty groups.

## The rule in three parts

Medicare's definition sits in Chapter 12, section 30.6.7 of the Claims Processing Manual. It describes a new patient as one with no professional services, meaning an E/M or other face-to-face service such as a surgical procedure, "from the physician or physician group practice (same physician specialty) within the previous 3 years." Break it into three tests.

### 1. Was there a face-to-face service?

An office visit counts. So does a procedure. A professional interpretation on its own does not: reading an EKG or x-ray, or billing a lab interpretation, without seeing the patient leaves them new. This matters in cardiology and other specialties where a physician may read a study long before ever meeting the person.

### 2. Who provided it?

Count the billing physician and colleagues of the same specialty who belong to the same group practice. Medicare generally treats same-specialty physicians in one group as if they were a single physician. A partner's visit is your visit for this purpose.

### 3. Was it within the previous three years?

Measure from the date of the last qualifying face-to-face service to the date of today's visit. Calendar years and plan years play no part. A visit in December 2023 does not become "four years ago" on January 1, 2027.

## Codes that depend on patient status

The distinction reaches beyond the usual office visit codes. These are the common families:

- **Office and outpatient E/M:** 99202–99205 new, 99211–99215 established
- **Preventive medicine:** 99381–99387 are the new patient codes, with a separate set for established patients
- **Eye services:** 92002 and 92004 are new patient codes
- **Home or residence visits:** 99341, 99342, 99344 and 99345 are new patient codes

Emergency department visits are the familiar exception. CPT does not split them into new and established.

Do not confuse patient status with Medicare's wellness visit codes. G0438 and G0439 turn on whether the beneficiary has had an initial annual wellness visit, which is a different test. See our guide to [annual wellness visit billing](/resources/medicare-annual-wellness-visit-billing).

## A decision guide for the billing desk

Run these in order and stop at the first answer.

1. Is this a code family that separates new from established? If not, the question does not apply.
2. Has this clinician personally furnished a face-to-face service to the patient in the past three years, at any practice? If yes, **established**.
3. Has anyone else billing in your group furnished a face-to-face service to the patient in that period? If no, **new**.
4. Is that person in the same specialty as today's clinician? If yes, **established**.
5. If the specialty differs, what does this payer count as "same specialty"? Check its new patient policy and your enrollment records before choosing **new**.
6. If either clinician is a nurse practitioner or physician assistant, apply the payer's rule for non-physician practitioners (covered below).

Step 2 is the one practices miss. The definition looks at services "from the physician" as well as from the group. When a doctor joins you and former patients follow, a patient that doctor saw last year is not new just because your tax ID and your chart are.

## Tricky situations

### A different specialty in the same group

A multi-specialty group can bill a new patient visit when, for example, an orthopedist first sees someone who has only ever been treated by the group's internist. The specialty that matters is the one the payer has on file for each clinician, so a wrong primary specialty in an enrollment record can turn a correct claim into a denial. Review specialty designations whenever you go through [credentialing and enrollment](/resources/medical-credentialing-process).

### A different subspecialty

Do not assume a subspecialty creates a new patient. UnitedHealthcare's commercial policy says it will not pay a new patient code when a same-specialty physician of a different subspecialty saw the patient under the same tax ID. Its Medicare Advantage policy determines specialty by the practitioner's primary specialty. Other payers may draw the line differently, so compare each major payer's wording with the definition in your CPT codebook.

### Nurse practitioners and physician assistants

This is where practices get the most surprises. Medicare assigns nurse practitioners (specialty code 50) and physician assistants (97) their own codes, while the manual's definition speaks of physician specialty. Commercial payers can take a stricter view. UnitedHealthcare's commercial policy states that NP and PA are credentials, not specialties, and gives the example of an NP's new patient claim denying because an NP under the same tax ID had billed the patient before, even where the providers report under different specialties.

Before billing an NP or PA visit as new after a colleague has seen the patient, get the rule from that payer or your Medicare contractor in writing. Also remember that a new patient cannot be billed "incident to" a physician. Our [incident-to billing guide](/resources/incident-to-billing-rules) explains why.

### On-call and covering physicians

Under UnitedHealthcare's policy, when a physician covers for a colleague and bills under the same tax ID, the patient is classified as they would have been for the absent physician. Seeing an unfamiliar covering doctor does not make an established patient new. Ask your other payers whether they follow the same approach.

### Self-pay, old insurance and merged charts

The definition asks about services received, not about who paid. A self-pay visit, or one billed to a plan the patient no longer has, still counts. Your new payer's claims history will not show it, but your medical record will. Duplicate charts cause the same problem from the other direction, because the scheduler finds an empty record and books a "new patient" slot.

## A worked example (illustrative)

Dr. Rivera and Dr. Chen are both family physicians in one group. Dr. Patel is a cardiologist in the same group.

- **March 2024:** Dr. Chen sees the patient for a sinus infection.
- **August 2025:** Dr. Patel reads an EKG ordered elsewhere, without seeing the patient.
- **January 2027:** Dr. Rivera sees the patient for knee pain. The patient is **established**, because a same-specialty partner saw them less than three years earlier. The new complaint changes nothing.
- **February 2027:** Dr. Patel sees the patient in the office for the first time. For cardiology, the patient is **new**. The family medicine visits are a different specialty, and the 2025 EKG reading was not face-to-face.

Now change one fact. If Dr. Chen's visit had been in March 2023 and nobody in family medicine had seen the patient face-to-face since, the January 2027 visit would be new.

## How a wrong choice shows up

The claim adjustment reason code to watch is **B16**: "'New Patient' qualifications were not met." Payers may use other codes or remarks for the same finding, so read the whole remittance.

A paid claim is not necessarily settled. CMS built a claims history edit in 2013 to catch two new patient codes paid within three years, and recovery auditors have an [approved automated review of new patient visits](https://www.cms.gov/research-statistics-data-and-systems/monitoring-programs/medicare-ffs-compliance-programs/recovery-audit-program/approved-rac-topics-items/0043-new-patient-visits).

### What to do first with a B16 denial

1. **Pull three years of history** for the patient across every location, including the prior system if you migrated.
2. **Identify the earlier service** the payer is likely counting. Record the date, clinician, specialty and whether it was face-to-face.
3. **Decide who is right.** If the earlier encounter was only a test interpretation, or the clinician was in a different specialty, you have grounds to dispute.
4. **If the patient was established, recode from the note.** Choose the established patient level on medical decision-making or total time. Do not just swap the first digits, because time thresholds differ. For Medicare, 99205 starts at 60 minutes and 99215 at 40. Our [99214 guide](/resources/cpt-99214-explained) walks through the established patient criteria.
5. **Use the right correction route.** For Original Medicare, a party can ask the contractor to reopen a claim determination within one year for any reason. Commercial plans set their own corrected claim and appeal deadlines.
6. **If you were right, send evidence.** Include both clinicians' specialties, enrollment records and the note or report showing what happened on the earlier date.

Do the mirror check as well. Billing 99213 for a patient who qualified as new will usually pay without complaint, so no denial will ever tell you. A periodic report of established patient codes with no face-to-face visit in the prior three years finds these.

## A prevention checklist

- Add a "last face-to-face date and clinician" field to the scheduling screen.
- Have schedulers search by name and date of birth, then merge duplicate charts.
- Keep a roster of every clinician with specialty, subspecialty and hire date.
- When a clinician joins, ask which patients are following them and flag those charts as established for that clinician.
- After an EHR conversion, keep old visit dates searchable for at least three years.
- Set a claim scrubber edit for a new patient code when a same-specialty visit exists within 36 months.
- Audit a sample of new patient claims every quarter, especially NP, PA and multi-specialty visits.

## Frequently asked questions

### Can a patient be a new patient twice?

Yes. Once more than three years have passed without a face-to-face service from the physician or a same-specialty colleague in the group, the next visit meets the definition again.

### Is a patient new if they follow their doctor to another practice?

No, not for that doctor. If the physician saw them face-to-face within the past three years, they remain established with that physician even though the practice, address and tax ID have changed.

### Does a new problem make someone a new patient?

No. Status depends on prior face-to-face services, not on the diagnosis. A new problem can raise the level of medical decision-making, but the code stays in the established family.

### Does reading a test or an EKG make a patient established?

Not under Medicare's definition. An interpretation without an E/M or other face-to-face service does not affect new patient status.

### Can you bill 99211 for a new patient?

No. The new patient office visit codes run from 99202 to 99205. Code 99211 belongs to the established patient family.

## How we help

QureVanta's [coding audit](/services/coding-audit) service checks new and established patient selection against visit history and documentation, including the undercoded visits that never generate a denial. Our [charge entry](/services/charge-entry) team builds the status check into claim preparation, and our [medical credentialing](/services/medical-credentialing) team helps keep provider specialty records accurate.

## Sources

- [CMS: Medicare Claims Processing Manual, Chapter 12](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c12.pdf)
- [CMS: MLN006764, Evaluation and Management Services](https://www.cms.gov/files/document/mln006764-evaluation-management-services.pdf)
- [UnitedHealthcare: New Patient Visit Policy, Professional](https://www.uhcprovider.com/content/dam/provider/docs/public/policies/comm-reimbursement/COMM-New-Patient-Policy.pdf)
- [X12: Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [42 CFR 405.980, reopening of determinations (Cornell LII)](https://www.law.cornell.edu/cfr/text/42/405.980)

> This article is general educational information, not legal or coding advice for a specific encounter. Definitions, specialty rules and deadlines vary by payer, so verify current requirements before billing or correcting a claim.
