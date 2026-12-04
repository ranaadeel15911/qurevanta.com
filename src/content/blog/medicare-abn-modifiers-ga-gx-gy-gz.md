---
title: Medicare ABN and Modifiers GA, GX, GY and GZ: A Billing Guide
description: When a Medicare ABN is required, how modifiers GA, GX, GY and GZ differ, what to do if no notice was signed, and when you can bill the patient.
category: Compliance
date: 2026-12-04
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1796385829/qurevanta/blog/medicare-abn-modifiers-ga-gx-gy-gz.jpg
services: pre-eligibility-verification, charge-entry, denial-management
---
The Advance Beneficiary Notice of Non-coverage (ABN), form CMS-R-131, is how a practice tells an Original Medicare patient, before the service, that Medicare is likely to deny it and that the patient may have to pay. The four modifiers tell Medicare what happened with that notice: **GA** means a required ABN was issued and is on file, **GX** means a voluntary notice was issued, **GY** means the item is statutorily excluded or is not a Medicare benefit, and **GZ** means you expect a medical necessity denial and did not get an ABN.

If an ABN was required and you did not deliver a valid one, you will likely absorb the denial. GZ does not rescue that balance, and GA without a good form behind it will not hold up.

Check your form version before anything else. CGS, a Medicare contractor, announced that the updated ABN, with an expiration date of March 31, 2029, had to be used starting May 12, 2026. Preprinted pads and old EHR templates are the usual places an outdated copy survives.

## Which patients and services the ABN covers

The ABN belongs to fee-for-service Medicare. The Medicare Claims Processing Manual, Chapter 30, says it is not used for Medicare Advantage items and services or for Part D drugs. For a Medicare Advantage or commercial patient, follow that plan's own advance notice or waiver rules.

Plan identification is therefore the first control. [Insurance eligibility verification](/resources/insurance-eligibility-verification) before the visit settles which plan you are dealing with.

### When the ABN is mandatory

For most physician practices, the trigger is a service Medicare usually covers but may not pay for this patient, this time. Common reasons include:

- The service is not considered reasonable and necessary for the patient's diagnosis or condition
- The service exceeds a frequency limit, including a covered preventive service done too often
- The item or service is experimental, investigational or for research use only
- The care is custodial

Hospices, home health agencies and equipment suppliers have additional triggers, and the CMS booklet also lists outpatient therapy above the threshold amounts.

### When the ABN is optional

No ABN is required for care Medicare never covers because it is excluded by statute or falls outside any benefit category. Chapter 30 gives examples such as routine eye care, dental care, routine foot care and personal comfort items.

CMS still encourages a voluntary notice as a courtesy. Handle it differently: the patient should not be asked to check an option box or sign, and giving the notice does not change who is liable.

### When you should not use it

- To shift liability for a service denied by a Medically Unlikely Edit
- To charge separately for part of a service that Medicare pays in full through a bundled payment
- To pressure a patient who is in a medical emergency or under great duress
- To move liability to the patient when Medicare otherwise pays for the item or service

For units problems, see our guide to [CO-151 denials](/resources/denial-code-co-151).

## GA, GX, GY and GZ compared

### GA: required ABN on file

The CMS descriptor is "Waiver of Liability Statement Issued, as Required by Payer Policy." Use it when you issued a mandatory ABN and kept it. You do not send the form with the claim, but you must produce it on request. GA does not force a denial. Medicare still makes a coverage determination, and if it pays, you refund what the patient should not have paid.

### GX: voluntary notice issued

The descriptor is "Notice of Liability Issued, Voluntary Under Payer Policy." It applies when you gave a voluntary notice for something statutorily excluded or not a Medicare benefit. It can be reported alone or together with GY.

### GY: excluded or not a benefit

The descriptor is "Item or Service Statutorily Excluded or Does Not Meet the Definition of Any Medicare Benefit." Use it for exclusions, with or without a voluntary notice. Medicare contractors have discretion to auto-deny GY claims. Practices often bill these because the patient or a secondary insurer needs a formal Medicare denial.

### GZ: denial expected, no ABN

The descriptor is "Item or Service Expected to Be Denied as Not Reasonable and Necessary." It is an admission that a notice should have been considered and none was issued. Under Chapter 23 of the claims manual, A/B MACs automatically deny GZ lines and do not perform complex medical review on them. Do not plan on billing the patient.

> Do not report GA and GZ for the same item or service. Medicare treats that line as having an invalid modifier and therefore unprocessable.

## A five-question decision path

Run these in order at scheduling or before the service.

1. **Is the patient in Original Medicare?** If not, stop. Use the plan's process.
2. **Is the service ever a Medicare benefit?** If it is excluded or not a benefit, an ABN is optional. Bill with GY if a claim is needed, and add GX if you gave a voluntary notice.
3. **Is there a specific reason to expect denial for this patient?** Look at the relevant national or local coverage determination, the diagnosis and the frequency history. If there is no identifiable reason, do not issue an ABN.
4. **If there is a reason, can you deliver a complete notice before the service, with time to decide?** If yes, issue it. Report GA when the patient accepts the service and a claim goes to Medicare.
5. **Did the service happen without a valid notice?** Report GZ if you expect a necessity denial, record why the notice was missed, and fix that step.

For question 3, Florida practices should check First Coast Service Options policies along with national determinations. A diagnosis that falls outside a policy often surfaces later as [CO-167](/resources/denial-code-co-167) or [CO-50](/resources/denial-code-co-50).

## How to fill out an ABN that holds up

The form must fit on a single page, and all required blanks have to be completed before the patient signs. Work through it like this:

1. **Identify the notifier.** Put your name, address and phone number in the header. If another entity bills, you can list both and say whom to call about billing.
2. **Name the patient.** An internal ID number is optional. Never put a Medicare Beneficiary Identifier or Social Security number on the form.
3. **List the specific item or service.** For repeated care, include frequency or duration.
4. **Give a plain-language reason.** CMS's examples include "Medicare does not pay for this test for your condition." Every listed item needs a reason that applies to it.
5. **Estimate the cost in good faith.** Grouped items can share one estimate. An estimate well above the actual cost is generally still acceptable. Saying no estimate is available is allowed in limited situations and should not be a habit.
6. **Let the patient choose.** Pre-selecting an option invalidates the notice.
7. **Explain, then get a signature and date.** Answer questions before the patient signs, and give them a copy.

### What the three options mean for billing

- **Option 1:** the patient wants the service and wants Medicare billed for an official decision. Submit the claim. The patient can appeal a denial.
- **Option 2:** the patient wants the service but does not want Medicare billed. You can collect from the patient, no claim is filed and there are no appeal rights. CMS says not filing at the patient's request under this option does not violate mandatory claim submission rules.
- **Option 3:** the patient declines the service. Do not perform it, and there is nothing to bill.

If the patient refuses to choose or sign, note the refusal on the form. A witness is allowed but not required. Then consider whether to provide the service at all, weighing patient safety and your liability.

### Two situations that need edits to the form

**Non-participating providers** who do not accept assignment must strike the last sentence of Option 1 with a single line and add the CMS-approved unassigned claim statement, word for word, in the Additional Information section. Copy it from the current form instructions. If your status is changing for the new year, see our guide to [participating versus non-participating](/resources/medicare-participating-vs-non-participating-2027).

**Dually eligible patients** (Qualified Medicare Beneficiary and/or Medicaid) must be instructed to check Option 1, with part of that paragraph struck through as the instructions show. You cannot bill the patient when the ABN is delivered. Wait for both Medicare and Medicaid to adjudicate, then follow the limited rules on when a charge is allowed.

## Timing, repeat care and record keeping

Deliver the notice in person where possible. Phone, mail, secure fax and email are alternatives when you follow HIPAA requirements, document the contact and obtain the patient's response. A phone discussion should be followed immediately by a written notice.

For repetitive or continuous care, one ABN can cover the course if it lists the non-covered items and the treatment period. It stays effective while the care, the patient's health status and the coverage rules remain unchanged. If any of those change, issue a new one. You may also renew after a year, though that alone does not require it. A notice signed midway through a series protects only the care given after delivery, and it cannot be backdated.

Routine ABNs are a compliance problem. Blanket notices for every patient, generic wording such as "Medicare may not pay," and signatures collected on blank forms will not protect you. There are narrow exceptions, including experimental items and frequency-limited services, where a routine notice can be valid if it states that specific reason.

Keep signed notices, refusals and declined-care forms for five years from completion of care unless state law requires something else. Scanned copies are acceptable.

## Collecting from the patient and refunding

With a properly delivered ABN and the patient's agreement, you can generally collect at the time of service unless another Medicare, state or local rule prohibits it. The charge may be your usual fee and is not limited to the Medicare fee schedule.

If Medicare or a secondary insurer later pays, or Medicare finds you liable, refund the proper amount. CMS considers a refund timely within 30 days after you receive the remittance advice, or within 15 days after an appeal or review determination when one was requested in time. Put a payment posting alert on every account with a prepaid ABN service so these do not sit as credit balances.

## An illustrative example

*This scenario is hypothetical.* Charge review finds that a completed procedure carries a diagnosis outside the local policy, with no ABN in the chart. The biller does not ask the patient to sign afterward. If the record supports a covered diagnosis that was left off, the claim goes to coding review. If it does not and a necessity denial is expected, the line goes out with GZ, the balance is treated as provider liability and the order template gets a coverage check.

## What to do this week

- Replace old ABN versions in paper stock, templates and e-signature tools
- List your high-volume services with frequency limits or diagnosis-restricted policies
- Add an ABN prompt to scheduling or order entry for those services
- Hold claims that carry GA with no scanned ABN, or both GA and GZ
- Review GZ volume monthly by provider and service
- Sample ten signed notices for blank fields, generic reasons and pre-checked options

## Frequently asked questions

### Can I bill a Medicare patient without a signed ABN?

It depends on the reason for denial. Statutorily excluded services do not require an ABN. Where one is required, such as for likely necessity or frequency denials, failing to deliver a valid notice will likely leave the practice liable.

### What is the difference between GA and GZ?

Both relate to an expected necessity denial. GA says the required ABN is on file. GZ says none was issued, and those lines are denied automatically.

### How long is an ABN good for?

For repetitive care, it remains effective while the care, the patient's health status and the coverage guidelines are unchanged. A provider may issue a new one after a year.

### Do Medicare Advantage patients sign an ABN?

No. The CMS-R-131 ABN is for Original Medicare. Check the Medicare Advantage plan's provider manual for its notice and coverage determination process.

## How we help

ABN problems usually start before the patient reaches the exam room. Our [pre-eligibility verification](/services/pre-eligibility-verification) service confirms plan type and benefits ahead of the visit, and our [denial management](/services/denial-management) team traces necessity and exclusion denials back to the missed step so it can be corrected.

## Sources

- [CMS: Fee-for-Service Advance Beneficiary Notice (ABN)](https://www.cms.gov/medicare/forms-notices/beneficiary-notices-initiative/ffs-abn)
- [CMS MLN Booklet: Medicare Advance Written Notices of Non-coverage (MLN006266)](https://www.cms.gov/files/document/mln006266-medicare-advance-written-notices-non-coverage.pdf)
- [CMS Medicare Claims Processing Manual, Chapter 30: Financial Liability Protections](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c30.pdf)
- [CMS Medicare Claims Processing Manual, Chapter 23: Fee Schedule Administration and Coding Requirements](https://www.cms.gov/regulations-and-guidance/guidance/manuals/downloads/clm104c23.pdf)
- [CGS Medicare: Updated Advance Beneficiary Notice of Noncoverage form](https://www.cgsmedicare.com/jc/pubs/news/2026/03/news-198371.html)

> This article is general educational information, not legal, medical or coverage advice. Forms, instructions and payer policies change, so verify current requirements with CMS, your Medicare Administrative Contractor or the patient's plan before acting.
