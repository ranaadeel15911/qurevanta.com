---
title: Authorization Denial Codes CO-284, CO-296, CO-198 and CO-302 Explained
description: Four CO codes all say "authorization problem" but need different fixes. Learn what CO-284, CO-296, CO-198 and CO-302 mean and how to work each one.
category: Denial management
date: 2027-01-01
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1798804904/qurevanta/blog/authorization-denial-codes-co-198-co-284-co-296-co-302.jpg
services: prior-authorization, denial-management, claims-submission
---
If the remittance says your authorization number "may be valid but does not apply," the payer is not telling you the authorization is missing. It is telling you that something on the claim does not line up with what was approved. That is **CO-284** (wrong service) or **CO-296** (wrong provider), and both are usually fixable without a formal appeal.

Authorization denials are a family, and the codes in it point to very different root causes. This guide covers the four that cause the most confusion after CO-197: CO-198, CO-284, CO-296 and CO-302. It ends with a triage routine you can hand to whoever works your denial queue. For the "no authorization at all" case, see our guide to [denial code CO-197](/resources/denial-code-co-197).

## The official wording, side by side

These are the claim adjustment reason code (CARC) descriptions as published on the X12 code list:

- **CO-198:** "Precertification/notification/authorization/pre-treatment exceeded."
- **CO-284:** "Precertification/authorization/notification/pre-treatment number may be valid but does not apply to the billed services."
- **CO-296:** "Precertification/authorization/notification/pre-treatment number may be valid but does not apply to the provider."
- **CO-302:** "Precertification/notification/authorization/pre-treatment time limit has expired."

The group code **CO** means contractual obligation. Unless your contract or the plan says otherwise, the balance is yours to write off and you cannot bill the patient for it. Authorization denials are the ones that turn into write-offs most often, because the fix depends on the practice doing its own paperwork correctly and on time.

## A note on CO-15

Older payer manuals and billing software still mention CARC 15, "The authorization number is missing, invalid, or does not apply to the billed services or provider." The X12 list shows a stop date of 05/01/2018 for it. Codes 284 and 296, added in 2017 and 2018, describe the same kind of problem more precisely. Some payers and reports may still show the old code, so treat it as an authorization mismatch and work it the way you would 284 or 296.

## CO-284: the approval exists, but not for this service

The payer found your authorization number and matched it to the patient. What it could not do was match it to the procedure, diagnosis, units or site you billed. Typical causes:

- The authorization was for one CPT code and you billed a different one, for example a related or more extensive procedure performed on the day.
- You billed more units or visits than were approved.
- The authorized place of service differs from the one on the claim, such as an outpatient hospital approval and an office claim.
- The authorization was keyed to a different diagnosis than the one now on the claim.
- The approval has a **date span**, and the date of service falls outside it.

Remark code **N54**, "Claim information is inconsistent with pre-certified/authorized services," often accompanies this denial and confirms that the payer is comparing claim to approval.

## CO-296: the approval exists, but for a different provider

The mirror image. The authorization number is real, but it is attached to another rendering provider, group NPI or facility. This one shows up when:

- The authorization was requested under the ordering physician, and a partner or a covering clinician performed the service.
- It was requested under an individual NPI and the claim goes out under the group, or the reverse.
- A provider moved between locations or tax IDs, and the payer's record did not follow.
- A mid-level provider rendered care under an approval issued to a physician.

Fixing it usually means asking the payer to update the authorization to the correct provider or to confirm that your billing provider and rendering provider are both covered. Payers differ on which field they match, so the phone call or portal request matters more here than the resubmission.

## CO-198: the approval was used up

CO-198 means the claim goes beyond what was authorized. The service was approved, but the payer has already paid for the approved visits, units or days, or the claim asks for more than the approval allows. Common examples are therapy visits past the approved count, extra inpatient days, or repeat imaging beyond the approved number.

This is the code where clinical and billing teams need to talk. Someone has to find out whether the extra services were medically necessary, request additional visits or an extension, and check whether the payer allows a **retro-authorization** request. Many do not, or they allow it only for urgent care within a short window. Check your contract and the payer's provider manual rather than assuming.

## CO-302: the authorization window closed

CO-302 is about timing. The authorization may have been correct on its face, but a time limit expired. Either the service was performed after the approval period ended, or the request or notification was made outside the timeframe the payer requires. It is the code version of "you needed to do this by a certain date, and you did not."

There are two sub-problems to separate:

- **The service date is outside the approval window.** The patient was scheduled late, rescheduled, or the procedure was delayed. Ask the payer for an extension or a new approval, if the plan allows it.
- **The notification or request was late.** For inpatient admissions and some urgent services, plans require notification within a set number of days. Once that time has passed, the options narrow to an appeal based on circumstances.

CO-302 is the hardest of the four to overturn, so the prevention step (below) matters most here.

## Which remark codes help you diagnose

Read the remittance remark codes (RARCs) along with the CARC. Two worth knowing:

- **M62:** "Missing/incomplete/invalid treatment authorization code." This points to the authorization number field itself: blank, mistyped, or in the wrong format.
- **N54:** "Claim information is inconsistent with pre-certified/authorized services." This points to a mismatch between claim and approval.

If the denial came with M62, start with a simple check of what you typed into the prior authorization field on the claim form or the 837 equivalent. Format mistakes, extra spaces or a reference number typed instead of the authorization number are common.

## A triage routine for authorization denials

Use this when an authorization denial lands in the work queue.

1. **Read the code, group code and remarks.** Write down which of 197, 198, 284, 296 or 302 you have. The fix path starts here.
2. **Pull the authorization record.** Get the approval letter or portal screen, not your note about it. You need the number, approved codes, units, dates, rendering and billing provider, and place of service.
3. **Compare it with the claim, field by field.** CPT or HCPCS codes, modifiers, units, date of service, diagnosis, provider NPI, facility and POS. Mark every difference.
4. **Classify the cause.** Is it a typing or claim error (you fix and resubmit), a payer-side error (you send proof and ask for reprocessing), or a gap in the authorization itself (you need an update, extension or new request)?
5. **Act in the right order.** Corrected claims for your own errors. Reconsideration with the approval letter attached for payer errors. Authorization update requests before any appeal for gaps.
6. **Watch the deadlines.** A corrected claim or appeal has its own filing limit. Our [timely filing guide](/resources/timely-filing-limits) explains how to track those.
7. **Log the root cause.** Tag each denial in your system as wrong service, wrong provider, exhausted, expired or number error. After a month, the tags tell you where your front end is leaking.

## Illustrative example

*This example is hypothetical and for teaching only.* A patient has an authorization for a knee arthroscopy (one CPT code) at an outpatient surgery center with Dr. A. The day of surgery, Dr. B from the same group performs the case and also does an additional related procedure. The claim comes back with CO-296 on the primary line and CO-284 on the add-on line.

The fix is two requests, not one. First, ask the payer to add Dr. B, or confirm that the approval applies to the group. Second, ask whether the additional procedure can be added to the authorization, and send the operative note supporting the need. The practice then resubmits or requests reprocessing, and records "surgeon change" and "intra-op procedure change" as root causes so the scheduler knows to update approvals when either happens.

## Preventing authorization denials

Most of these denials are preventable before the claim exists.

- **Authorize the plan of care, not the first visit.** For therapy, injections and imaging, request the number of visits or units you expect to need.
- **Record everything the payer approved.** Store CPT codes, units, dates, provider and site in fields that the biller can see, not in a free-text note.
- **Re-check on any change.** A new surgeon, a rescheduled date, an added procedure or a different facility should trigger an authorization check.
- **Track expiration and remaining units.** A weekly report of authorizations about to expire catches CO-198 and CO-302 early.
- **Match the claim at charge entry.** Add an edit in your system that flags claims where the authorization number is empty or the service date is outside the approved dates.

A payer-side change is also on the way. Under the CMS interoperability and prior authorization rule (CMS-0057-F), impacted payers must give a specific reason for a denied prior authorization decision, starting in 2026, and decide standard requests within seven calendar days and expedited ones within 72 hours. That does not change how claim-level denials work, but better denial reasons at the authorization stage should make the record easier to reconcile. We cover the rule in [2027 prior authorization API rule: what practices should do now](/resources/prior-authorization-api-2027), and the day-to-day process in our [prior authorization workflow](/resources/prior-authorization-workflow).

## Frequently asked questions

### What does CO-284 mean?

It means the payer has an authorization number that may be valid but that does not apply to the service you billed. Compare the approved codes, units, dates and place of service with the claim, then correct the claim or ask the payer to update the authorization.

### What is the difference between CO-284 and CO-296?

CO-284 says the authorization does not apply to the billed services. CO-296 says it does not apply to the provider. In the first, check procedure, units, diagnosis, dates and site. In the second, check the rendering, billing and facility NPIs.

### Can I bill the patient for a CO-198 or CO-302 denial?

Usually not. The CO group code signals contractual liability, and many provider contracts bar billing the patient when the practice did not meet authorization requirements. Check your contract and any patient consent documents before making a decision.

### Can I get a retroactive authorization?

Sometimes. Some payers allow retro-authorization for urgent or emergent care within a short window, and others refuse it entirely. Look in the provider manual or ask the payer's utilization management department, and ask for the answer in writing.

### Is CO-15 still used?

The X12 code list shows CARC 15 with a stop date of 05/01/2018, so the current codes are more specific. You may still see it on old reports or from a payer with an outdated system. Treat it as an authorization mismatch and verify the details.

## How we help

Authorization denials usually trace back to one of two places: the request never matched the service, or the claim went out without checking it against the approval. Our [prior authorization](/services/prior-authorization) team requests and tracks approvals so the details on the claim match, and our [denial management](/services/denial-management) team works the denials that still come back, classifies root causes and reports the patterns to your front desk. If you would like claims checked against authorization data before they go out, see our [claims submission](/services/claims-submission) service.

## Sources

- [X12 Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [X12 Remittance Advice Remark Codes](https://x12.org/codes/remittance-advice-remark-codes)
- [CMS Interoperability and Prior Authorization final rule (CMS-0057-F) fact sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f)

> This article is general educational information, not legal or financial advice. Code descriptions, payer policies and authorization rules change, so verify current requirements with each payer and your contract before acting.
