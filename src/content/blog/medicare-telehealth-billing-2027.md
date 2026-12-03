---
title: Medicare Telehealth Billing in 2027: BB and BC Modifiers, POS Codes and Rules
description: Medicare telehealth billing for 2027: when modifiers BB and BC are required, how to choose POS 02 or 10, audio-only rules and what expires after 2027.
category: Coding
date: 2026-12-03
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1796299541/qurevanta/blog/medicare-telehealth-billing-2027.jpg
services: telehealth-billing, claims-submission, coding-audit
---
For dates of service starting January 1, 2027, Medicare requires two new telehealth modifiers. **BB** identifies certain services furnished through a virtual platform tied to a contract or payment arrangement, and **BC** identifies telehealth furnished incident to a physician's or practitioner's professional service. CMS says neither one changes payment.

Most 2026 coverage rules carry through 2027. Patients can still receive Medicare telehealth from home anywhere in the United States, the wider group of eligible practitioners can still bill, and audio-only visits in the home remain available. The larger break comes on January 1, 2028. So the work for this month is mostly claim setup: know which visits need BB or BC, and make sure your system can add them.

## What changes and what stays the same

### New or different for 2027

- Modifiers BB and BC are required.
- Several codes join or are swapped on the Medicare Telehealth Services List.
- The originating site facility fee (HCPCS Q3014) rises to $32.68, from $31.85 in 2026, based on a 2.6% Medicare Economic Index update.
- Remote physiologic and remote therapeutic monitoring get new initiating visit rules.

### Continuing through December 31, 2027

- No rural or medical facility requirement for the patient's location.
- Physical therapists, occupational therapists, speech-language pathologists and audiologists can still furnish Medicare telehealth.
- Audio-only telehealth is permitted for patients in their homes.
- The in-person visit requirement tied to mental health telehealth does not yet apply.
- Rural health clinics (RHCs) and Federally Qualified Health Centers (FQHCs) can keep billing non-behavioral telehealth services.

These extensions come from the Consolidated Appropriations Act, 2026. For behavioral health telehealth, removal of geographic and place of service restrictions is already permanent.

## Modifiers BB and BC explained

Congress directed CMS to create these modifiers, and the 2027 Physician Fee Schedule final rule did so.

### Modifier BB: virtual platform arrangements

CMS describes BB as applying to "telehealth services that are furnished through a telehealth virtual platform by a physician or practitioner that contracts with an entity that owns such virtual platform, or for which a physician or practitioner has a payment arrangement with an entity for use of such virtual platform."

Read both halves. One is a contract with the entity that owns the platform. The other is a payment arrangement for use of the platform. The wording is broad, and the final rule says guidance on using the modifiers will be available on the CMS website, with any updates issued through subregulatory guidance.

That leaves a practical question for many offices: does an ordinary paid video subscription count? Do not settle it by guesswork in either direction. List every tool your clinicians use, pull each agreement, and compare it with the CMS definition and the latest CMS and Medicare Administrative Contractor (MAC) instructions. Write down your conclusion and the date you reached it.

### Modifier BC: incident-to telehealth

BC is for "telehealth services that are furnished incident to a physician's or practitioner's professional service."

This one connects to supervision. Since January 1, 2026, CMS has allowed direct supervision to be met by virtual presence through real-time audio and video (not audio only) for services without a 010 or 090 global surgery indicator, which covers most incident-to services. Virtual supervision and the BC modifier are separate questions, though. BC turns on whether the telehealth service itself was furnished incident to the billing practitioner's service. All the usual incident-to conditions still need to be met, which we walk through in our guide to [incident-to billing rules](/resources/incident-to-billing-rules).

### What BB and BC do not do

They do not raise or lower payment. They also do not tell Medicare where the patient was or whether video was used, so do not treat them as a replacement for your place of service code or your audio-video and audio-only modifiers.

They are Medicare requirements created under federal law. Check each commercial, Medicare Advantage and Medicaid plan separately before adding them to those claims.

## Choosing POS 02 or POS 10

For professional claims, the patient's location drives the place of service code.

- **POS 10:** the patient is at home, meaning a private residence rather than a hospital or other facility where the patient receives care. Medicare pays these at the non-facility rate.
- **POS 02:** the patient is somewhere other than home. This is paid at the facility rate.

The clinician's location does not decide this. Ask where the patient was.

### Modifiers 93 and 95

The place of service instructions in the Medicare Claims Processing Manual say POS 02 or 10 must be paired with the appropriate telehealth modifier: **93** for audio-only and **95** for audio and video. Neither changes the rate. MAC instructions on modifier 95 can be more detailed for particular settings, so confirm how yours wants it reported and build that into your claim rules.

RHCs and FQHCs follow their own claim instructions. Beginning with October 1, 2026 dates of service, they report the individual CPT or HCPCS code instead of G2025, with a revenue code and modifier 93 or 95.

### A note on CPT 98000-98015

CPT has telemedicine E/M codes in the 98000-98015 range, but CMS stated in its 2026 fee schedule rulemaking that they carry status indicator I, meaning not valid for Medicare purposes, and declined to add them to the telehealth list. For Original Medicare, report the appropriate code from the Medicare list, such as an office visit code, with the right place of service and modifier. Other payers may accept the 98000 series, so keep payer-specific rules in your system.

## Audio-only visits

Through December 31, 2027, Medicare patients may continue to receive audio-only telehealth in their homes. Starting in 2028, audio-only remains an option for behavioral health services to a patient at home when the practitioner is technically capable of video but the patient is not capable of it or does not consent to it.

Even while the broader flexibility lasts, a short note recording why video was not used is cheap protection. Check that the specific code is on the Medicare list and permitted audio-only before you bill it.

## 2027 changes to the telehealth services list

CMS finalized these additions:

- **G0572 and G0573:** advance care planning by clinical staff under a treating practitioner's direction.
- **G0686 and G0687:** shared medical appointments (group sessions of 2-10 patients) and the related add-on.
- **G0903:** individual speech, language, voice, communication or auditory processing treatment for a pediatric population. Check the final code file for the exact age wording.
- **G0576:** an add-on to certain office and home visit codes for vaccine adverse effects.

It also made replacements for deleted CPT codes. Speech therapy code 92507 comes off the list and 92654 through 92663 go on. Adaptive behavior codes 0362T and 0373T come off, and 97148, 97149, 97159, 97160 and 97173 go on. If speech or behavior analysis services are part of your practice, update charge masters, templates and authorizations together.

## Remote monitoring: related, but not "telehealth"

CMS treats remote monitoring as inherently non-face-to-face, so it sits outside the telehealth statute. It still has 2027 changes your telehealth scheduler should know:

- Remote therapeutic monitoring is limited to established patients.
- Both remote physiologic and remote therapeutic monitoring need a separately reportable initiating visit at onset. It must be face-to-face, either in person or by telehealth that meets the applicable rules.
- Patients already receiving monitoring before January 1, 2027 do not need a new initiating visit to continue, provided all other requirements are met.

## A decision path for each Medicare telehealth claim

Run these in order, as a claim edit or a manual review sheet.

1. **Is the code on the Medicare Telehealth Services List for this date of service?**
2. **Can this practitioner furnish and bill it by telehealth?** Confirm licensure in the relevant state and Medicare enrollment.
3. **Where was the patient?** Home is POS 10. Anywhere else is POS 02.
4. **What technology was used?** Audio and video, or audio only? Apply 95 or 93 as your instructions require.
5. **Was a platform contract or payment arrangement involved, as CMS defines it?** If yes, add BB.
6. **Was the service furnished incident to a practitioner's professional service?** If yes, add BC after confirming incident-to requirements.
7. **Does the note support each answer?** Patient location, modality, who performed the service and who supervised should all be readable without asking anyone.

### Illustrative examples

These are made-up scenarios to show the logic, not coding determinations.

- **Established patient at home, video visit, platform under a paid agreement that your review found meets the definition.** POS 10, modifier 95 as required, plus BB.
- **Patient at home who declines video, phone visit.** POS 10, modifier 93. Record the reason. Add BB or BC only if their own conditions are met.
- **Patient connecting from a location other than home, service furnished by auxiliary staff incident to a practitioner's service.** Confirm the code and incident-to requirements first, then POS 02 with the modality modifier and BC.

## Denials to watch in January

The Claims Processing Manual gives two useful signals. A service billed with POS 02 or 10 that is not a covered telehealth code is denied with **CO-96** and remark code **N776**. Telehealth from a practitioner who is not eligible to bill it is denied with **CO-185**.

For the first, check the list version for the date of service before you rebill, and see our guide to [denial code CO-96](/resources/denial-code-co-96). For modifier conflicts, our [CO-4 explainer](/resources/denial-code-co-4) covers how to trace the mismatch. Switching a telehealth claim to an in-person place of service just to get it paid is not a fix; the claim has to reflect what happened.

## What to do before January 1

Payment rates are changing too; see our summary of the [2027 Physician Fee Schedule final rule](/resources/cms-2027-physician-fee-schedule-final-rule).

1. **Inventory platforms.** Include the video tool inside your EHR, standalone apps, third-party telehealth companies and anything a clinician signed up for alone.
2. **Decide BB status per arrangement** and document the basis.
3. **Identify incident-to telehealth workflows** that will need BC.
4. **Add BB and BC to your practice management system**, with date-of-service logic so late December claims are not changed.
5. **Test with your clearinghouse.** Ask whether your claim layout holds every modifier you may need, in the order your payers want.
6. **Update the code list** for the additions and replacements above.
7. **Revise note templates** to capture patient location, modality and supervision.
8. **Review the first January remittances daily.** Catch a bad rule after ten claims, not four hundred.

## Plan now for January 1, 2028

Under current law, several things tighten after 2027:

- Except for behavioral health, patients will generally need to be in a medical facility in a rural area.
- Physical therapists, occupational therapists, speech-language pathologists and audiologists will no longer furnish Medicare telehealth services.
- The in-person visit rule for mental health telehealth takes effect: a visit within 6 months before the first service for new home-based patients, then ongoing in-person visits at 12-month intervals, with limited exceptions. CMS's FAQ says patients who began mental health telehealth on or before December 31, 2027 are treated as established and will not need the initial 6-month visit.

Congress has extended telehealth deadlines before, but do not budget on another extension. Run a report during 2027 showing how much of your volume depends on each flexibility.

## Frequently asked questions

### What are the BB and BC telehealth modifiers?

BB applies to telehealth furnished through a virtual platform where the practitioner contracts with the platform's owner or has a payment arrangement for its use. BC applies to telehealth furnished incident to a physician's or practitioner's professional service. Both are required beginning January 1, 2027, and neither affects payment.

### Is Medicare telehealth still covered in 2027?

Yes. The main flexibilities, including home as the patient's location without geographic limits, run through December 31, 2027.

### What is the difference between POS 02 and POS 10?

POS 10 means the patient was at home and is paid at the non-facility rate. POS 02 means the patient was elsewhere and is paid at the facility rate.

### Can practitioners furnish telehealth from their own homes?

Yes. CMS says a practitioner who has a physical practice location does not need to add a home address to Medicare enrollment and can bill from that location. A virtual-only practitioner whose only practice location is home does need to enroll that address, and can mark it so the street address is suppressed on Care Compare.

## How we help

New modifiers fail quietly: the claim looks normal until the remittance arrives. QureVanta's [telehealth billing](/services/telehealth-billing) team reviews platform arrangements, place of service and modifier rules, and early remittances. Our [coding audit](/services/coding-audit) service can sample telehealth notes to see whether they support what was billed.

## Sources

- [CMS: Telehealth FAQ, updated October 2026](https://www.cms.gov/files/document/telehealth-faq-updated-10-09-2026.pdf)
- [Federal Register: CY 2027 Physician Fee Schedule Final Rule](https://public-inspection.federalregister.gov/2026-22743.pdf)
- [Federal Register: CY 2026 Physician Fee Schedule Final Rule](https://public-inspection.federalregister.gov/2025-19787.pdf)
- [CMS: Medicare Claims Processing Manual, Chapter 26](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c26.pdf)
- [CMS: Medicare Claims Processing Manual, Chapter 12](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c12.pdf)

> This article is general educational information, not legal, coding or coverage advice. Telehealth rules change often, so verify current requirements with CMS, your Medicare contractor and each payer before billing.
