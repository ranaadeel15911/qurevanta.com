---
title: Modifier 26 vs TC: How to Bill Professional and Technical Components
description: Modifier 26 bills the interpretation and TC bills the equipment and staff. See when to use each, when to bill global and how to stop component denials.
category: Coding
date: 2026-12-21
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797870481/qurevanta/blog/modifier-26-and-tc.jpg
services: charge-entry, coding-audit, denial-management
---
Use **modifier 26** when your physician interpreted a diagnostic test and wrote the report, but someone else supplied the equipment and staff. Use **modifier TC** when your practice supplied the equipment and staff, but did not interpret the result. When the same billing entity did both, in the same Medicare payment locality, bill the code once with neither modifier. That is the global service.

All of that applies only to codes that can be split. Medicare marks each code with a PC/TC indicator, and only some values accept these modifiers. Most mistakes come from appending 26 or TC out of habit without looking up the indicator, or from two parties each billing as if they had done the whole test.

## The two halves of a diagnostic test

Think of a chest X-ray. One part of the work is making the image: the machine, the technologist, supplies and overhead. That is the technical component (TC). The other part is a physician reading the image and reporting what it shows. That is the professional component (PC), reported with modifier 26.

CMS prices the two parts differently. The professional line carries physician work, practice expense and malpractice expense. The technical line carries practice expense and malpractice expense only, with no physician work.

The January 2027 Medicare relative value file shows how the pieces fit together. These are total relative value units (RVUs) before geographic adjustment:

- **71046, chest X-ray, two views:** 0.30 with modifier 26, plus 0.69 with TC, equals 0.99 global.
- **93306, complete echocardiogram with Doppler:** 2.03 with modifier 26, plus 3.80 with TC, equals 5.83 global.

Two lessons come out of those numbers. The split is not 50/50, and it is different for every code. Billing global when you only did the read also claims far more than you earned: for the echocardiogram above, nearly three times the professional value. That creates an overpayment you will have to return, and it can block the other party's claim.

## Check the PC/TC indicator first

The indicator is in the Medicare Physician Fee Schedule relative value file, in the PC/TC column. You can also check codes one at a time with the Physician Fee Schedule search tool on cms.gov.

- **0, physician service codes.** Visits, consultations and surgical procedures. There is nothing to split, so no 26 or TC.
- **1, diagnostic tests and radiology.** This is the group built for 26 and TC.
- **2, professional component only.** The code already describes just the physician's portion. Example: 93010, the ECG interpretation and report. No 26 or TC.
- **3, technical component only.** The code already describes just the technical portion. Example: 93005, the ECG tracing. No 26 or TC.
- **4, global test only.** The code describes the whole test, and separate codes exist for each half. Example: 93000. No 26 or TC.
- **5, incident-to codes.** Services performed by auxiliary personnel under physician supervision. No 26 or TC.
- **6, laboratory physician interpretation.** Separate payment for a lab physician's interpretation. TC cannot be used.
- **7, private practice therapist services.** A payment restriction for hospital patients, not a splittable test.
- **8, physician interpretation codes.** Applies to 85060, an abnormal blood smear interpretation for a hospital inpatient. No TC.
- **9, concept does not apply.**

The ECG family is the clearest illustration of why this matters. If you only read the tracing, the answer is 93010, not 93000-26. If you only ran the tracing, it is 93005, not 93000-TC. If you did both, 93000 covers it. In the 2027 file, 93005 (0.20) and 93010 (0.25) add up to 93000 (0.45).

## A four-question decision guide

Work through these in order for every diagnostic test that reaches charge entry.

1. **What is the PC/TC indicator?** If it is not 1, stop thinking about 26 and TC for Medicare. Look for a component-specific code, or bill the code as it stands. Indicator 6 codes are the lab interpretation exception, so follow your contractor's instructions for those.
2. **Who owns the technical side?** Identify whose equipment and staff produced the test. A hospital, an imaging center and your own office lead to different claims.
3. **Who wrote the interpretation?** There must be a named physician and a report. A scribbled "normal" is not one.
4. **Same entity and same payment locality?** If yes to both, bill global. If either answer is no, the parts are billed separately.

On question 4, Medicare's rule is strict. Global billing is only possible when the TC and the interpreting physician are furnished by the same physician or supplier entity, in the same fee schedule payment locality. If your own physician reads from a location in a different locality, bill the interpretation separately with modifier 26.

Put 26 or TC in the first modifier position. Medicare contractor CGS states this as a requirement, because these modifiers change the price.

## Hospital and nursing facility patients

When the patient is a hospital patient, the practice usually has only the professional side to bill. Medicare contractors may not pay a physician or supplier claim for the TC of radiology services furnished to hospital patients; that money reaches the hospital through its own payment. The same is true for skilled nursing facility residents during a covered Part A stay, where the facility bills.

So a physician who reads hospital imaging bills the code with modifier 26. An unmodified code on that claim asks for the global service, which includes equipment the physician did not provide.

Outpatients of a skilled nursing facility who are not in a Part A stay are different. The supplier may bill, or the facility may bill under arrangement, so confirm which before anyone submits.

## What counts as an interpretation

For hospital patients, the professional component includes an interpretation and a written report that goes into the hospital's medical record. CMS separates that from a "review" of a film or tracing. A note such as "EKG normal" in an emergency department chart is treated as part of the visit, not as a separately payable read.

A report that supports the charge should address:

- what was tested and why
- the findings
- the clinical issue the test was meant to answer
- comparison with earlier studies, when available
- the interpreting physician's signature and date

Medicare generally pays for one interpretation of an emergency room X-ray or EKG. A second read is payable only in unusual circumstances, with documentation, such as a questionable finding that needs another physician's expertise or a second interpretation that changes the diagnosis. Modifier 77 may identify it. See our guide to [modifiers 76, 77 and 91](/resources/modifiers-76-77-91-repeat-procedures) before using it.

## Date of service, place of service and address

These three fields cause quiet errors because the two halves of a test often happen on different days and in different places.

**Date of service.** The technical component is dated the day the patient had the test. The professional component, billed alone, is dated the day the review and interpretation was completed. For a global claim, CMS allows either date. For anatomic pathology, the technical date is the date the specimen was collected.

**Place of service.** On a professional component claim, the POS code generally reflects where the patient received the technical service, not where the physician sat while reading. If a patient has an MRI on a hospital's on-campus outpatient department and your physician reads it from your office, the claim for the read carries POS 22.

**Service address.** A separately billed interpretation reports the address and ZIP code where the physician interpreted. A global claim reports where the test was performed. The ZIP code drives the locality used for payment, so a billing system that defaults to the main office can be wrong.

If your practice orders a test and bills for a part performed by a physician who does not share your practice, check Medicare's anti-markup payment limitation as well. It can cap what you are paid.

## A worked example (illustrative)

The practices and dates below are invented.

A cardiologist in a private group reads echocardiograms performed by a freestanding diagnostic center down the road. The patient is scanned on January 6. The cardiologist signs the report on January 7.

- The center bills **93306-TC** with a date of service of January 6.
- The cardiology group bills **93306-26** with a date of service of January 7.

Now change one fact. The group buys its own echo machine, employs the sonographer, and the same cardiologist reads the study in the same office. The group bills **93306** with no modifier, once.

Change one more. The patient is a hospital inpatient and the cardiologist reads the hospital's study. The group bills **93306-26** only.

The code never changed across the three versions. Ownership, staffing and patient status decided the claim.

## Fixing component denials

A common response to a modifier that does not fit the code is [CO-4](/resources/denial-code-co-4), which says the procedure code is inconsistent with the modifier used. Duplicate denials such as [CO-18](/resources/denial-code-co-18) can also show up when two claims appear to cover the same work. Work them this way:

1. Read the remark codes on the remittance to see which line or modifier the payer objects to.
2. Look up the PC/TC indicator for the code and date of service.
3. Confirm who performed each half, using the order, the equipment location and the signed report.
4. Check the patient's status that day: office, hospital outpatient, inpatient or Part A nursing stay.
5. Find out whether another entity already billed the global service. If so, contact them. Their claim needs correcting before yours can be paid properly.
6. Submit a corrected claim or follow the payer's reopening process. Do not simply add a modifier and resend as a new claim.

Commercial and Medicaid payers often follow the Medicare indicators, but not always. Check the payer's component billing policy before assuming.

## A short monthly audit

Pull a sample of diagnostic test lines and ask:

- Is 26 or TC appearing on any code whose indicator is not 1?
- Are unmodified diagnostic codes going out with a hospital place of service?
- Does every 26 line have a signed report?
- Do contracted reads match your reading agreement, so only one party bills the professional side?
- Are dates of service on 26 lines taken from the report, under your written policy?
- Has your charge master been refreshed with the current year's indicators and codes?

If one question fails repeatedly, fix the rule in your system rather than the individual claims.

## Frequently asked questions

### What is the difference between modifier 26 and TC?

Modifier 26 identifies the physician's interpretation and report. TC identifies the equipment, staff and supplies used to perform the test. Together they make up the global service, which is billed with no modifier.

### Can modifier 26 and TC be billed together?

Not on the same line. If one billing entity furnished both parts in the same payment locality, report the code once without either modifier. If the parts were furnished separately, each is its own line with its own modifier.

### Can you use modifier 26 on an E/M visit?

No. Visits carry PC/TC indicator 0, which means there is no technical and professional split. For separate E/M services on a procedure day, the question is usually [modifier 25](/resources/modifier-25-explained).

### Which date of service goes on a modifier 26 claim?

Under CMS guidance, when you bill only the professional component, use the date the review and interpretation was completed. Some payers have their own instructions, so check them.

## How we help

Component errors start at charge capture, where nobody may know who owned the machine or whether the report was signed. Our [charge entry](/services/charge-entry) team checks indicators and modifiers before claims leave, and our [coding audit](/services/coding-audit) service reviews diagnostic lines for global-versus-split mistakes.

## Sources

- [Medicare Claims Processing Manual, Chapter 13: Radiology and Other Diagnostic Procedures](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c13.pdf)
- [Medicare Claims Processing Manual, Chapter 23: Fee Schedule Indicators](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c23.pdf)
- [MLN Matters SE17023: Date of Service on Professional Claims](https://www.cms.gov/sites/default/files/repo-new/15/se17023_0.pdf)
- [CMS Physician Fee Schedule Relative Value Files](https://www.cms.gov/medicare/payment/fee-schedules/physician/pfs-relative-value-files)
- [CGS: Billing the Professional and Technical Components](https://www.cgsmedicare.com/partb/pubs/news/2025/02/cope172553.html)

> This article is general educational information, not legal or billing advice. Indicators, relative values and payer policies change, so verify current rules for the date of service before submitting a claim.
