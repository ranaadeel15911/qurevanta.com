---
title: Denial Code CO-236: Procedure Combination Not Compatible and How to Fix It
description: CO-236 means two codes billed on the same day failed an NCCI edit. Learn how to read the edit, when a modifier is valid, and a step-by-step plan to respond.
category: Denial management
date: 2026-12-18
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797597623/qurevanta/blog/denial-code-co-236.jpg
services: denial-management, claims-submission, coding-audit
---
**CO-236** means a payer found two services on the same date that it considers incompatible. The official wording of claim adjustment reason code 236 is that the *procedure or procedure/modifier combination is not compatible with another procedure or procedure/modifier combination provided on the same day according to the National Correct Coding Initiative* (or workers' compensation fee schedule rules). In plain terms, you billed a code pair that is bundled, and the second code was denied.

Whether you can fix it depends on one thing: what the edit allows for that specific code pair. Sometimes the right answer is a modifier that the record already supports. Sometimes the right answer is to accept the denial and write off the line. This guide shows how to tell the difference before you touch the claim.

## What CO-236 actually tells you

CMS instructs Medicare Administrative Contractors (MACs) to assign CARC 236 with group code CO and MSN 16.8 when a claim fails a procedure-to-procedure (PTP) edit. So on a Medicare remittance, three things are true:

- A PTP edit fired. This is a coding-edit denial, not a medical necessity or eligibility denial.
- The group code is CO, a contractual obligation. You cannot bill the patient for the denied line. (Our [CO-97 guide](/resources/denial-code-co-97) explains group codes in more detail.)
- The denial is line-level. Usually one code of the pair pays and the other does not.

Commercial payers use CARC 236 too, often with their own edit logic layered on top of NCCI, so the same remittance code can have a different cause in a different plan. Medicare behavior is the baseline here. For anyone else, read the payer's own bundling or reimbursement policy.

## How the edit works: Column 1, Column 2 and the modifier indicator

NCCI publishes PTP edits as code pairs. Each pair has a Column 1 code and a Column 2 code. When both are reported for the same patient, by the same provider, on the same date of service, CMS says the Column 1 code is eligible for payment and the Column 2 code is denied. The exception is when it is clinically appropriate to use an NCCI PTP-associated modifier, in which case both can be payable.

Each pair also carries a correct coding modifier indicator, and this number decides your options:

- **0:** NCCI PTP-associated modifiers cannot be used to bypass the edit. Only the Column 1 code is paid. No modifier will change that.
- **1:** a PTP-associated modifier may be used under appropriate circumstances.
- **9:** there is no active edit for this pair (CMS describes it as used where the deletion date equals the effective date).

The modifiers CMS lists as PTP-associated are the anatomic modifiers (such as RT, LT, and the finger and toe modifiers), the global surgery modifiers 24, 25, 57, 58, 78 and 79, and 27, 59, 91, XE, XS, XP and XU. Modifiers 22, 76 and 77 are not on the list. Appending them does not bypass a PTP edit.

## The rule that keeps you out of trouble

The CMS manual is direct about this. A modifier may be appended only if the clinical circumstances justify it, and it must not be added solely to get past an edit. In general, the circumstances that justify a bypass are separate patient encounters, separate anatomic sites, or separate specimens.

CMS also says that when two procedures are performed at the same encounter in contiguous structures of the same organ or anatomic region, PTP-associated modifiers generally should not be used. That one sentence explains many CO-236 denials that look unfair from the front office but are correct under the coding rules.

## Step-by-step: how to work a CO-236 denial

Work in this order. The sequence prevents the two expensive mistakes: adding a modifier the note does not support, and appealing a code pair that has no modifier option.

1. **Identify the pair.** On the remittance, find the denied line (Column 2) and the paid line it conflicts with (Column 1). Both will share the same date of service and rendering provider.
2. **Look up the edit.** Check the current quarterly NCCI PTP file or your clearinghouse's edit lookup for that exact pair. NCCI updates these files quarterly, and CMS sometimes posts replacement files, so a table you saved last year is not reliable. Record the modifier indicator.
3. **If the indicator is 0, stop.** No modifier applies. Write off the Column 2 line as a contractual adjustment. The only narrow alternative in the CMS manual is modifier 22 on the Column 1 code when the work was substantially more extensive than usual. The MAC then has discretion to review the payment, but it cannot override the edit itself.
4. **If the indicator is 1, read the note.** Did the services happen at separate encounters, different anatomic sites, or from separate specimens? Does the documentation say so in words a reviewer can follow, not just implied?
5. **Choose the most specific modifier.** CMS says 59 should be used only when no other modifier more appropriately describes the relationship. Anatomic modifiers, or XE, XS, XP and XU, usually say it better. Our [modifier 59 guide](/resources/modifier-59-explained) covers how to choose.
6. **Check where the modifier goes.** For Medicare, follow the current guidance for the pair. Payer rules on which line gets the modifier can differ, so confirm for commercial plans.
7. **Send a corrected claim or request a reopening.** Use whichever route the payer accepts for a coding correction. Do not resubmit a duplicate claim, which will trigger a different denial (see [CO-18](/resources/denial-code-co-18)).
8. **Watch the filing deadline.** A corrected claim must still land inside the payer's window. See our [timely filing guide](/resources/timely-filing-limits).

## An illustrative example

*This is a hypothetical scenario, not a real claim.*

A provider performs two procedures during one visit. The biller sends both codes with no modifiers. The remittance pays the first line and denies the second with CO-236.

The biller looks up the pair and finds an indicator of 1. The note shows the two procedures were done on different, clearly described anatomic sites, with separate documentation for each. That supports a site-specific modifier on the denied line. The corrected claim goes out with it, and the note is ready if a reviewer asks.

Now change one fact. If the note shows both procedures were performed through the same incision in the same area, the pair is not separate. A modifier would misstate the record, so the right outcome is to accept the denial. Both situations produce the same remittance code, which is why the note comes before the modifier.

## Common causes of CO-236

Most denials trace back to a short list of habits.

- **Missing modifier on a legitimate pair.** The services were distinct, but the claim never said so.
- **Wrong modifier.** Using modifier 76 or 77 (repeat procedure) when the issue is a bundling edit. Those do not bypass NCCI. See our guide to [modifiers 76, 77 and 91](/resources/modifiers-76-77-91-repeat-procedures).
- **E/M billed with a procedure without modifier 25.** A separately identifiable visit on the same day needs it. Our [modifier 25 article](/resources/modifier-25-explained) explains the documentation standard.
- **Global period collisions.** Unrelated or related services during a global period call for modifiers 24, 57, 58, 78 or 79. See [global period modifiers](/resources/global-period-modifiers-24-57-58-78-79).
- **Charge entry splitting one service into parts.** Billing component codes separately when a comprehensive code exists is unbundling, and the edit exists to stop it.
- **Stale edit tables.** A scrubber running last quarter's file will pass pairs that now fail, or flag pairs that no longer apply.

## When to appeal

Most CO-236 denials are corrected, not appealed. An appeal makes sense when you billed a valid modifier, documentation clearly supports separate sites, encounters or specimens, and the line still denied. Attach the relevant note, state the facts that distinguish the services, and cite the edit pair and indicator you checked.

CMS directs providers to send appeals and claim-specific questions to their MAC or the proper appeal level, not to the NCCI contractor. General questions about how the edits work can go to the NCCI inbox listed on the CMS NCCI page. Never include patient information in those emails.

## Preventing CO-236 denials

- **Run edits before release.** A scrubber loaded with the current quarter's NCCI files catches most pairs before they reach the payer.
- **Build a modifier decision aid** for coders: indicator 0 means stop, indicator 1 means check the note, and the note must name the site, encounter or specimen.
- **Review auto-populating modifiers** in the charge master. A default modifier applied to every claim defeats the purpose.
- **Train providers to document separation.** A line such as "second lesion, left forearm, separate from site above" does more than a modifier alone.
- **Track CO-236 by code pair, provider and payer.** Patterns show up fast and point to a training or setup problem.
- **Audit samples of 59 and X modifier usage.** Modifier 59 is described by CMS as often used incorrectly, and the [coding audit guide](/resources/medical-coding-audit-guide) shows how to structure a review.

A steady [clean claim rate](/resources/clean-claim-rate) depends on this kind of pre-bill editing more than on any post-denial skill.

## Frequently asked questions

### What does CO-236 mean?

It means the procedure, or the procedure and modifier combination, is not compatible with another service billed on the same day under NCCI rules. The Column 2 code of the pair is typically the one denied.

### Can I bill the patient for CO-236?

No. The CO group code assigns the amount to the provider under the payer contract. Unless the payer later reprocesses the claim with a different group code, the balance is a write-off.

### Does modifier 59 always fix CO-236?

No. It works only when the pair's indicator is 1 and the record supports distinct services. With an indicator of 0, no modifier bypasses the edit, and adding one without support risks audit exposure.

### Is CO-236 the same as CO-97?

They are related but not identical. CO-97 says the service is included in the payment for another service. CO-236 specifically points to an incompatible code or modifier pair under NCCI or similar edits.

### How often do NCCI edits change?

CMS updates the PTP and MUE files quarterly and can post replacement files outside that schedule. Check the current files before correcting a claim.

## How we help

Repeat bundling denials are usually a setup problem, not bad luck. Our [claims submission](/services/claims-submission) team applies current edits and modifier checks before claims go out, and our [denial management](/services/denial-management) service works each CO-236 back to its root cause. If you suspect modifier overuse, a [coding audit](/services/coding-audit) will show where it starts.

## Sources

- [CMS Medicare NCCI Policy Manual, Chapter 1: General Correct Coding Policies](https://www.cms.gov/files/document/01-chapter1-ncci-medicare-policy-manual-2026-final.pdf)
- [CMS MLN: How to Use the Medicare NCCI, Chapter 2 (Using the NCCI Tools)](https://www.cms.gov/outreach-and-education/mln/educational-tools/mln901346-how-to-use-the-medicare-ncci/ncci-medicare/chapter_2_using_the_ncci_tools/)
- [CMS Transmittal R4465CP: Medicare Claims Processing Manual update (CARC 236, MSN 16.8)](https://cms.gov/Regulations-and-Guidance/Guidance/Transmittals/2019Downloads/R4465CP.pdf)
- [CMS: Medicare NCCI](https://www.cms.gov/ncci-medicare)

> This article is general educational information, not legal or coding advice. Payer rules, NCCI edits and code descriptions change, so verify current requirements with each payer and official sources before billing or appealing.
