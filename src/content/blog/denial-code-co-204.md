---
title: Denial Code CO-204: Service Not Covered Under the Patient's Benefit Plan
description: CO-204 means the payer says the plan does not cover the service. Learn how to tell a true exclusion from a coding or eligibility error, and what to do next.
category: Denial management
date: 2026-12-24
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1798113761/qurevanta/blog/denial-code-co-204.jpg
services: denial-management, pre-eligibility-verification, charge-entry
---
**CO-204** is a denial that tells you the payer does not pay for this service under this patient's plan. The official claim adjustment reason code (CARC) 204 text reads: *"This service/equipment/drug is not covered under the patient's current benefit plan."* The "CO" group code stands for contractual obligation, which in practice means the payer is assigning the unpaid amount to the practice rather than to the patient.

Before you write the balance off, work out whether the plan truly excludes the service or whether something on your side made it look that way. A wrong diagnosis pointer, a wrong plan on file, or a service billed under the wrong code can all produce the same CARC as a genuine exclusion. One of those is fixable; the other is a lesson for next time. This guide shows how to tell which you have.

## What CARC 204 actually says

CARC 204 has been on the X12 code list since 2007. It is a coverage statement, not a documentation or timing statement. The payer is saying the benefit does not exist for this patient, for this service, on this date.

That makes it different from the denials that ask you for something:

- **CO-16** asks for missing or corrected claim information.
- **CO-197** says a required authorization was absent. See our guide to [denial code CO-197](/resources/denial-code-co-197).
- **CO-50** says the payer does not consider the service medically necessary, which assumes the benefit exists in the first place. See [denial code CO-50](/resources/denial-code-co-50).

With CO-204, no amount of extra paperwork helps unless the paperwork shows the payer made a mistake about what the plan covers or what you billed.

## CO-204 versus PR-204

The same CARC can arrive under a different group code. The X12 group code list defines CO as "Contractual Obligation" and PR as "Patient Responsibility."

- **CO-204** lands on the practice. In most commercial and Medicare scenarios you cannot bill the patient unless you had a valid advance agreement or notice in place before the service.
- **PR-204** moves the amount to the patient. Payers use it when the plan documents or the member contract make the patient liable for non-covered services.

Do not assume either one. Read the group code on every line, because a single claim can carry both. If your payment posting team applies adjustments automatically, make sure CO-204 amounts are not rolling onto patient statements by default. Our [patient statements](/services/patient-statements) workflow depends on posting the group code correctly first.

## Remark codes that explain the denial

The RARC printed next to the CARC often tells you which kind of CO-204 you have. A few from the official remark code list that show up with it:

- **N130:** "Consult plan benefit documents/guidelines for information about restrictions for this service." The payer is pointing to a limit or restriction in the plan.
- **N216:** "We do not offer coverage for this type of service or the patient is not enrolled in this portion of our benefit package." This points to a true exclusion or to a plan that lacks the benefit rider.
- **N425:** "Statutorily excluded service(s)." The service is excluded by law, typically for Medicare.

If no remark code accompanies the denial, call the payer and ask which benefit provision they applied. Get the representative's name and a call reference number.

## The six common causes

CO-204 commonly traces back to one of these.

1. **A true plan exclusion.** The plan simply does not cover the service, for example a cosmetic procedure, a service excluded by the employer's plan design, or an item the benefit package leaves out.
2. **Wrong plan or wrong coverage on file.** The patient has a new card, switched employers, or the policy changed at the start of the plan year. The claim went to a plan the service is not covered under.
3. **A carved-out benefit.** The plan covers the service but through a separate vendor, such as behavioral health, vision, or therapy managed by another company. The primary payer denies it because it belongs elsewhere.
4. **Coding or diagnosis mismatch.** The diagnosis you linked makes the service look like an excluded type, such as a screening service billed with a problem diagnosis or the reverse.
5. **Benefit maximum or limit reached.** Some plans stop covering after a visit or dollar cap. Our guide to [denial code CO-119](/resources/denial-code-co-119) covers the limit scenario, though some payers use 204 instead.
6. **Medicare statutory exclusion.** The service never counts as a Medicare benefit, regardless of necessity.

## Step-by-step: how to work a CO-204 denial

Set aside about fifteen minutes per claim the first time. Once you build the habit, it gets faster.

1. **Read the full remittance.** Record the group code, the CARC, every RARC, the line affected and the amount.
2. **Verify eligibility for the date of service.** Re-run eligibility and compare the plan name, plan ID and group number to what your claim carried. If they differ, you likely have a registration problem, not an exclusion. Bring the patient's current card into the file.
3. **Check benefits for the specific code.** Ask the payer, through the portal or by phone, whether this CPT or HCPCS code is covered under this plan with this diagnosis. Ask for the benefit provision, not just a yes or no.
4. **Check for a carve-out vendor.** If the plan has a behavioral health, radiology benefit or therapy network operated by another company, find out who should have received the claim.
5. **Audit your own claim.** Look at the CPT or HCPCS code, modifiers, diagnosis pointers and place of service. A transposed digit or a missing modifier can change how the payer's system classifies the service.
6. **Decide the path.** What you do next depends on what you find.

### What to do based on what you find

- **Claim was sent to the wrong plan.** Correct the registration, bill the right payer and watch the filing deadline. Our [timely filing limits](/resources/timely-filing-limits) guide explains why the original denial date matters.
- **Coding or diagnosis error.** Submit a corrected claim with the right code or diagnosis, supported by the note.
- **Carved-out benefit.** Send the claim to the vendor that manages the benefit.
- **The payer applied the wrong exclusion.** File an appeal with the plan's benefit language, the patient's eligibility record and the clinical note. Ask in the appeal for the specific provision relied on.
- **True exclusion and CO group code.** Adjust the balance off according to your contract and policy. Do not bill the patient unless your contract and any signed financial responsibility document allow it.
- **True exclusion and PR group code.** Bill the patient, with a clear explanation and, where appropriate, the payer's explanation of benefits.

## Medicare patients: GY, GX and the ABN

Original Medicare adds a wrinkle. If a service is something Medicare never covers, you can report the claim line with a modifier that tells Medicare the denial is expected. According to a Medicare contractor's published guidance, **GY** is used to report that Medicare statutorily excludes the item or service, or that it does not meet the definition of any Medicare benefit, and an ABN is not required in that case. **GX** is used when you voluntarily issued an ABN for such a service.

This is different from a service that Medicare normally covers but may deny as not reasonable and necessary, where the ABN is required to shift liability and **GA** or **GZ** apply. Our guide to [Medicare ABN modifiers GA, GX, GY and GZ](/resources/medicare-abn-modifiers-ga-gx-gy-gz) walks through each one.

A CO-204 on a Medicare claim without the right modifier can leave the practice holding a balance it could have shifted, or with a missed secondary claim. Check the modifier logic in your charge entry rules.

## Illustrative example

*The following is a hypothetical scenario for explanation only.*

A practice bills a visit for a patient who is new to the schedule. The claim denies CO-204 with N216. The biller reruns eligibility and sees the patient's employer changed plans on January 1. The card on file shows the old plan, which did not include the benefit, and the new plan does. The biller updates the insurance record, sends the claim to the current plan within the filing window, and notes on the account that the registration was updated. The denial was real, but it was a front-desk issue, not a coverage issue. That is why eligibility is the first check.

## How to prevent CO-204 denials

- **Verify eligibility and benefits before the visit.** Do this for every visit with a new plan, and at the start of each year for existing patients.
- **Check the specific service.** For anything outside routine office visits, confirm coverage by code, not only active coverage.
- **Collect card images at every check-in.** Compare against what is in the system.
- **Flag known exclusions in your scheduling and charge rules.** If you see the same service denied for the same payer repeatedly, add a front-end alert and a financial responsibility discussion.
- **Track CO-204 by payer and code.** A pattern usually points to a registration or configuration issue, not random bad luck. Our [revenue cycle KPIs](/resources/revenue-cycle-kpis) article explains how to track denial rate by reason.

## Frequently asked questions

### What does CO-204 mean in medical billing?

It means the payer determined the service, equipment or drug is not covered under the patient's current benefit plan. The CO group code indicates the practice, not the patient, bears the adjustment in most cases.

### Can I bill the patient for a CO-204 denial?

Usually not, unless your payer contract and a valid advance notice or signed financial responsibility agreement allow it. If the remittance uses PR instead of CO, the payer has assigned the amount to the patient. Always check your contract and the payer's policy first.

### What is the difference between CO-204 and CO-50?

CO-204 says the benefit does not exist under the plan. CO-50 says the benefit may exist but the payer does not consider the service medically necessary. The first calls for a coverage check; the second calls for clinical documentation and often an appeal.

### Can a CO-204 denial be appealed?

Yes, when you have evidence the payer applied the wrong plan, wrong exclusion or wrong code, or that the plan documents cover the service. If the plan clearly excludes the service, an appeal is unlikely to succeed.

### How do I stop CO-204 denials from recurring?

Verify eligibility and benefits by service before the visit, keep insurance records current, and review denial reports by payer and CPT code to spot patterns.

## How we help

Most CO-204 write-offs begin at the front desk or in the charge, not in the payer's system. Our [pre-eligibility verification](/services/pre-eligibility-verification) team checks plan and benefit details before the visit, and our [denial management](/services/denial-management) team works the denials that still arrive, from root cause through appeal.

## Sources

- [X12 Claim Adjustment Reason Codes (CARC 204)](https://x12.org/codes/claim-adjustment-reason-codes)
- [X12 Claim Adjustment Group Codes](https://x12.org/codes/claim-adjustment-group-codes)
- [X12 Remittance Advice Remark Codes (N130, N216, N425)](https://x12.org/codes/remittance-advice-remark-codes)
- [CGS Medicare: Advance Beneficiary Notices and modifiers](https://cgsmedicare.com/jb/claims/sub/abns.html)

> This article is general educational information, not legal or coding advice for a specific claim. Verify current rules, contract terms and payer policies before acting.
