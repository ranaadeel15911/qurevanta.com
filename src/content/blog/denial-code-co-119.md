---
title: Denial Code CO-119: Benefit Maximum Reached and What to Do Next
description: CO-119 means the patient has used up a plan limit for a period or occurrence. Learn how to check the count, fix errors and handle patient billing correctly.
category: Denial management
date: 2026-12-22
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1797940998/qurevanta/blog/denial-code-co-119.jpg
services: pre-eligibility-verification, denial-management, ar-follow-up
---
Denial code **CO-119** means the payer believes the patient has already used the maximum allowed benefit for a given time period or occurrence. The official description of claim adjustment reason code 119 is "Benefit maximum for this time period or occurrence has been reached." The limit could be a number of visits, sessions, units or services, counted over a year, a benefit period or a single episode.

Before you write anything off, check two things: whether the payer's count is actually right, and which group code came with the denial. If the count is wrong, you correct it and ask for reprocessing. If the count is right, the group code (CO or PR) and any signed notice on file decide who pays. Everything below walks through that order.

## What CO-119 actually tells you

Reason code 119 is a frequency or quantity limit. It is not a medical necessity denial, a coverage termination or a missing authorization. The service itself may be a covered benefit. The payer is saying there is no benefit left for this slot of time.

A few points that trip up billing teams:

- The limit is usually counted per patient, not per provider. Another practice, a hospital outpatient department or an urgent care may have used the benefit before your visit.
- The look-back window differs by service and by payer. Some limits run on a calendar year, some on a rolling 12 months, and some on a plan's own benefit year.
- A claim processed earlier can use up the benefit even if that claim was later voided or corrected, if the payer has not yet reversed it in their count.

If you are seeing the code on repeat service lines, such as therapy visits, behavioral health sessions or screenings, you are probably dealing with a limit that the practice should have been tracking before the visit.

## CO vs PR: who owes the balance

The group code in front of 119 matters as much as the number.

- **CO-119:** a contractual obligation. The payer is treating the amount as the provider's write-off.
- **PR-119:** patient responsibility. The payer is assigning the exhausted-benefit amount to the patient.

Medicare gives a clear example. For services such as G0444 billed more than once in a 12-month period, CMS instructs contractors to deny with CARC 119 and remark code N362, "The number of days or units of service exceeds our acceptable maximum." CMS then tells the MAC to use group code PR when the claim carries a GA modifier showing a signed ABN is on file, and group code CO when the claim carries a GZ modifier showing no signed ABN is on file. The same pattern is described for tobacco cessation counseling (99406 and 99407) that goes past a combined total of 8 sessions in 12 months.

In plain terms: with Original Medicare, a signed ABN before the service is what allows the patient to be billed. Without one, a CO-119 is yours to absorb. Our guide to [ABN modifiers GA, GX, GY and GZ](/resources/medicare-abn-modifiers-ga-gx-gy-gz) explains when each modifier belongs on the claim. Commercial plans and Medicare Advantage plans set their own rules, so read your contract before treating a CO-119 as patient-billable.

For how patient-responsibility codes post, see [PR-1, PR-2 and PR-3](/resources/denial-codes-pr-1-pr-2-pr-3).

## Remark codes that travel with 119

Look at the remark code on the same line. It narrows the cause.

- **N362:** the number of days or units exceeds the acceptable maximum. This is the pairing CMS uses for frequency-limited preventive and counseling services.
- **N386:** the decision was based on a National Coverage Determination. CMS pairs this with 119 for services where the NCD sets how often the service is covered.
- **Medicare Summary Notice 20.5:** the patient-facing message, "These services cannot be paid because your benefits are exhausted at this time."

If the remittance gives you a policy reference, open it. It usually states the exact limit and how it is counted.

## A 7-step plan for working a CO-119

1. **Read the full line.** Note the group code, the remark code, the service dates, the units billed and the amount denied.
2. **Pull the patient's history in your own system.** List every date of service you billed for that service in the look-back window. Include claims that were corrected, voided or rebilled.
3. **Ask the payer for their count.** Call or use the portal and request the dates they have counted against the limit. Get the rep's name and a reference number.
4. **Compare the two lists.** Look for a duplicate submission, a claim that should have been reversed, a service that belongs to a different category, or units counted under another provider.
5. **Correct what is yours.** If you sent a duplicate or the wrong units, fix the claim. If your coding was right but the payer's count includes a claim that was reversed, ask for a reprocess with proof.
6. **Decide on liability.** If the limit is genuinely used up, check the group code and any signed notice. For Medicare, that means the GA or GZ result described above. For other plans, check your contract.
7. **Post and move on.** Write off or transfer to patient responsibility according to the answer, and record why. Do not leave it sitting in the denial queue.

## Worked example (illustrative)

A practice bills a screening service for an established patient in March. The remittance returns CO-119 with N362. Staff pull the patient's history and find a visit billed the previous July, inside the 12-month window. The payer's count matches the practice's. The question then becomes liability.

The claim had a GZ modifier because no ABN was signed, so Medicare's instruction points to group code CO and provider liability. The practice writes off the amount, adds a note to the patient's chart, and changes the front desk process so the next visit triggers a frequency check and, where appropriate, an ABN before the service.

Now change one detail. The July claim was actually a duplicate that the practice voided in August, but the payer's system still counted it. In that version, staff send the void confirmation, ask for the earlier claim to be removed from the count, and request reprocessing of the March claim. Same code, completely different outcome. That is why the count comes before the write-off.

## How to prevent CO-119 before the visit

Most CO-119 denials are predictable. The limit exists in the benefit summary or the coverage policy long before the claim goes out.

- **Build a frequency list.** Keep a short reference of the services in your specialty that carry limits, with the limit and the look-back rule for your main payers.
- **Check at scheduling, not at billing.** [Insurance eligibility verification](/resources/insurance-eligibility-verification) should include remaining visits or units for any limited benefit, not just active coverage.
- **Use the payer's own look-up tool.** Some payer portals show the last date a frequency-limited service was paid, so check what yours offers.
- **Prepare the ABN step.** If a Medicare service may fall outside the limit, the notice has to be handled before the service, not after the denial.
- **Track repeat services.** For therapy, counseling and similar series, put a running count in the chart so the clinician knows when the limit is close.

## Related denials to rule out

CO-119 is easy to confuse with other denials that mention quantity or frequency. See our guide to [CO-151](/resources/denial-code-co-151), where the payer says the documentation does not support the number or frequency of services. That one is about support for the service, while 119 is about the benefit having run out.

Also confirm you are inside the filing window before you rework anything. Our article on [timely filing limits](/resources/timely-filing-limits) covers how to track it.

## Frequently asked questions

### What does CO-119 mean on a remittance advice?

It means the payer applied a benefit maximum for a time period or occurrence and denied or reduced the line because the limit was already reached. The group code CO tells you the payer is treating the amount as a provider adjustment.

### Can I bill the patient for a CO-119 denial?

Not automatically. A CO group code generally assigns the amount to the provider. With Original Medicare, CMS instructions tie patient liability to a signed ABN on file (GA modifier); without one (GZ), the provider is liable. For commercial and Medicare Advantage plans, follow your contract and the plan's rules.

### What is the difference between CO-119 and PR-119?

The reason is identical. The group code differs: CO places the amount with the provider, PR places it with the patient. Always look at the group code before posting.

### Should I appeal a CO-119?

Appeal or ask for reprocessing only when you have a basis, such as a wrong count, a reversed claim still counted, or a different benefit category. If the limit is correctly used up, an appeal rarely helps and the time is better spent on prevention.

### How do I find out how many visits or units a patient has left?

Check the payer portal or call provider services during eligibility verification, and ask specifically about the service type and how the period is counted. For Medicare, check what your MAC portal shows for the service.

## How we help

QureVanta's [pre-eligibility verification](/services/pre-eligibility-verification) team checks remaining benefits for limited services before the visit, and our [denial management](/services/denial-management) team traces the count behind each CO-119 so the right party is billed. If these denials are sitting in your A/R, our [A/R follow-up](/services/ar-follow-up) service can work them to resolution.

## Sources

- [X12 Claim Adjustment Reason Codes](https://x12.org/codes/claim-adjustment-reason-codes)
- [CMS Transmittal 12763, Medicare Claims Processing Manual: G0444 billing requirements](https://www.cms.gov/files/document/r12763cp.pdf)
- [CMS Transmittal 11161, Medicare Claims Processing Manual: tobacco cessation counseling and other CARC/RARC messages](https://www.cms.gov/files/document/r11161cp.pdf)

> This article is general educational information, not legal or coverage advice. Payer rules, limits and code descriptions change, so verify current requirements with the payer and your contract before acting.
