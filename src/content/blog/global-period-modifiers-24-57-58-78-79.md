---
title: Global Period Modifiers 24, 57, 58, 78 and 79: Which One to Use
description: Which global period modifier fits? A plain-English guide to modifiers 24, 57, 58, 78 and 79, with Medicare rules, a worked timeline and a denial checklist.
category: Coding
date: 2026-11-28
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1795867429/qurevanta/blog/global-period-modifiers-24-57-58-78-79.jpg
services: coding-audit, claims-submission, denial-management
---
Pick a global period modifier by asking what the service is. An unrelated office visit after surgery takes **24**. The visit where the surgeon first decides on a major operation takes **57**. A procedure during the post-op period takes **58** if it is staged, more extensive or follows a diagnostic procedure, **78** if it is a related, unplanned trip back to the operating or procedure room, and **79** if it has nothing to do with the first surgery.

If the service is ordinary recovery care, such as a wound check or suture removal by the surgeon, none of them applies. It is already paid inside the surgical fee. The rules below are Medicare's, taken from the CMS Global Surgery booklet and Chapter 12 of the Claims Processing Manual. Commercial plans often follow a similar framework, but not always, so check their policies.

## First, find the global period and count the days

Every modifier decision starts with the procedure code's global surgery indicator. You can look it up in the Medicare Physician Fee Schedule Look-Up Tool.

- **000:** endoscopies and some minor procedures. No post-op days beyond the procedure day.
- **010:** other minor procedures. The surgery day plus the 10 days after it.
- **090:** major surgery. The day before, the surgery day and the 90 days after, for 92 days in total.
- **XXX:** the global concept does not apply.
- **YYY:** the Medicare Administrative Contractor (MAC) sets the period.
- **ZZZ:** an add-on code that takes the global period of the primary procedure.

An illustrative count: a 090 procedure on March 10, 2027 has a global period that starts March 9 and ends June 8. A 010 procedure on the same date runs through March 20.

Count the days rather than adding "three months." Being off by one day is enough to trigger a denial or an unnecessary modifier.

## What is already included

For the surgeon, and for others in the same group with the same specialty, the surgical payment covers:

- Pre-op visits after the decision to operate (from the day before for major surgery, the day of surgery for minor procedures)
- The usual work of the operation itself
- Related follow-up visits and post-surgical pain management by the surgeon
- Complications that do **not** require a return to the operating room
- Routine items such as dressing changes, local incision care and removal of sutures, staples, drains, casts and splints

The complications line surprises people. Under Medicare, a surgical wound problem handled in the exam room is generally not separately billable, even if it takes real work. Commercial payers and CPT-based policies may treat complications differently.

Some things sit outside the package and can be billed, including diagnostic tests (radiology among them), clearly distinct procedures, and treatment of an underlying condition that is not part of normal recovery.

## Modifier 57: the decision for major surgery

Use **57** on an E/M visit, on the day of or the day before a **090** procedure, when that visit produced the first decision to operate.

- Do not use it with 000 or 010 procedures. For minor procedures, a decision made right before the service is treated as routine pre-op work.
- When the decision visit for major surgery happens on the day of surgery, Medicare wants 57, not 25.
- A pre-op visit the day before, held after the decision was already made, is part of the package. Adding 57 does not change that.

For minor procedures, the question is instead whether there was a significant, separately identifiable E/M service on the procedure day. That is [modifier 25](/resources/modifier-25-explained).

## Modifier 24: an unrelated visit after surgery

Use **24** on an E/M service that the same surgeon provides during the post-op period for a reason unrelated to the surgery.

CMS is strict here. The manual says the modifier is meant for services that are "absolutely unrelated to the surgery," and not for the surgeon's medical management of the patient after the operation. The record has to show why. A diagnosis code that clearly points to a different problem is acceptable documentation, and the MLN booklet says supporting documentation must be sent with the service. Ask your MAC how it wants to receive it.

Two more limits:

- During the hospital stay in which the surgery happened, inpatient care by the surgeon is generally part of the global payment unless the surgeon is treating an unrelated condition. There are narrow exceptions, so check section 40 before billing.
- If a visit on a procedure day is significant and separately identifiable, and also falls inside the post-op period of an unrelated earlier procedure, CMS calls for both **24 and 25**.

Unrelated critical care during a global period follows its own rule and uses modifier FT. Check the critical care section of Chapter 12 before billing it.

## Modifiers 58, 78 and 79: another procedure during the global period

Without one of these three, Medicare contractors are told to deny a second procedure that has a global period and falls inside the first one. Codes with an XXX indicator can be paid without them.

### Modifier 58: staged or related procedure

Use **58** when the later procedure by the same provider was:

- Planned at the time of the original procedure or before it,
- More extensive than the original, or
- Therapy that follows a diagnostic surgical procedure.

A **new post-op period begins** with the 58 procedure, so recalculate your end date. The manual also says 58 is not for treating a problem that requires a return to the operating room. That belongs to 78.

### Modifier 78: unplanned return for a related procedure

Use **78** when the patient goes back to an operating or procedure room for a procedure related to the first one, usually a complication. The CPT definition does not limit it to complications.

"Operating room" has a specific meaning: a place equipped and staffed only for performing procedures, including cardiac catheterization, laser and endoscopy suites. It does not include the patient's room, a minor treatment room, a recovery room or an ICU, unless the patient was too unstable to be moved to an OR in time.

Payment works differently, too:

- For 010 and 090 codes, Medicare pays only the intra-operative percentage of the code that describes the treatment.
- For a 000 code billed with 78, it pays the full value, because there are no pre-, intra- or post-op portions to split.
- Bill the code for what was done on the return trip. Do not repeat the original surgery code unless the identical procedure was performed again.

CMS describes a new post-op period for 58 and 79, but not for 78. Keep tracking the original end date.

### Modifier 79: unrelated procedure

Use **79** when the same provider performs a procedure that is unrelated to the original surgery. A **new post-op period begins** for it, while the first one may still be running. Track both.

If your problem is two codes bundling on the same date, that is a different question, covered in our [modifier 59 guide](/resources/modifier-59-explained).

## A four-question decision guide

1. **Is it an E/M visit or a procedure?** Visits point to 24, 25 or 57. Procedures point to 58, 78 or 79.
2. **For a visit: when and why?** First decision for a 090 surgery, on the day of or day before: 57. Unrelated problem during the post-op period: 24. Separate, significant service on a procedure day: 25. Routine or related recovery: no separate charge.
3. **For a procedure: is it related to the first surgery?** If not, use 79.
4. **If related: was it staged, more extensive or therapy after a diagnostic procedure?** Use 58. If it was an unplanned return to the OR or procedure room, use 78. If it was complication care outside an OR, it is generally included.

## Worked example (illustrative)

A surgeon sees a Medicare patient on March 9, 2027, decides to operate, and performs a 090 procedure on March 10. The global period ends June 8.

1. **March 9 visit:** E/M with 57, because it produced the decision for major surgery.
2. **March 20 wound check:** included. No charge for the visit.
3. **April 2 visit for an unrelated new problem:** E/M with 24, with a diagnosis and note that stand on their own.
4. **April 15 minor wound complication treated in the exam room:** included under Medicare rules.
5. **April 22 unplanned return to the OR for a worsening complication:** the procedure code for what was done, with 78. The June 8 end date stays.

Now change one fact. If the April 22 procedure were an unrelated operation, it would carry 79 and start its own global period. If it had been planned as stage two on March 10, it would carry 58 and a new period would begin.

## When the claim denies

Medicare's manual points to **CARC 97** with group code CO when a visit is billed separately although it belongs to a global surgery already billed, and **CARC B15** when that surgery has not yet been billed or adjudicated. Work them in this order:

1. Pull the surgery claim and confirm the date, code, performing provider and global indicator.
2. Recount the global period.
3. Read the note for the denied service without looking at the surgery note. Does it show an unrelated or separately payable reason?
4. If a modifier was missing and the record supports it, correct the claim through your MAC's correction or reopening process.
5. If the modifier was on the claim, appeal with the documentation that answers the specific question: unrelated, staged or returned to the OR.
6. If the service was routine post-op care, adjust it off. Do not move a CO amount to the patient.

Our [CO-97 guide](/resources/denial-code-co-97) covers the wider set of bundling causes.

## Two things to check for 2027

**Post-op visit reporting.** The December 2025 booklet says practitioners in groups of 10 or more in nine states, **including Florida**, must report certain post-op visits with CPT 99024. In the CY 2027 Physician Fee Schedule final rule, CMS finalized a pause of that data collection. The rule's policies generally take effect January 1, 2027. Confirm the effective date with your MAC before you change EHR settings, and consider whether you still want an internal record of post-op visits.

**Same-day E/M with a 0-day procedure.** The 2027 rule also reduces payment when the same physician bills a separately identifiable office visit on the day of a 0-day global procedure. Modifier 25 can still be correct, but the lower-valued service is paid at 80%. Details are in our [2027 fee schedule summary](/resources/cms-2027-physician-fee-schedule-final-rule).

## Frequently asked questions

### What is the difference between modifier 58 and 78?

Modifier 58 covers a staged, more extensive or post-diagnostic therapeutic procedure and starts a new post-op period. Modifier 78 covers an unplanned return to the operating or procedure room for a related procedure. For 010 and 090 codes, Medicare pays only the intra-operative portion with 78.

### Can modifier 24 and 25 be used together?

Yes. CMS says to use both when a significant, separately identifiable E/M service on a procedure day also falls within the post-op period of another, unrelated procedure.

### Do I use modifier 57 or 25 for the decision for surgery?

For a major (090) procedure, use 57 on the decision visit the day before or the day of surgery. Modifier 25 applies to separately identifiable visits on the day of minor procedures. Medicare may not pay an E/M billed with 57 for a 000 or 010 procedure.

### Can another doctor bill a visit during the global period?

Often, yes. A physician outside the surgeon's group who treats an underlying condition or medical complication reports the E/M code without a global modifier. Formal or expected transfers of post-op care follow separate rules using modifiers 54 and 55. A partner in the same group and specialty is treated like the surgeon.

## How we help

Global period errors cost money in both directions: payable services written off, and included services billed and denied. QureVanta's [coding audit](/services/coding-audit) checks surgical modifiers against the documentation, and our [denial management](/services/denial-management) team traces CO-97 and related denials back to the workflow step that caused them.

## Sources

- [Global Surgery booklet, MLN907166, December 2025 (CMS)](https://www.cms.gov/files/document/mln907166-global-surgery-booklet.pdf)
- [Medicare Claims Processing Manual, Chapter 12: Physicians/Nonphysician Practitioners (CMS)](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c12.pdf)
- [CY 2027 Medicare Physician Fee Schedule final rule fact sheet (CMS)](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule)
- [CY 2027 Physician Fee Schedule final rule, CMS-1848-F (Federal Register public inspection)](https://public-inspection.federalregister.gov/2026-22743.pdf)

> This article is general educational information, not legal or coding advice. Medicare contractors and commercial payers update their global surgery policies, so verify current rules before billing.
