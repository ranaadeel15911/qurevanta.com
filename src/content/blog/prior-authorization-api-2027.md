---
title: 2027 Prior Authorization API Rule: What Practices Should Do Now
description: Payer prior authorization APIs start in 2027 under CMS-0057-F. See which plans are covered, what changes for your practice and how the MIPS bonus works.
category: Practice management
date: 2026-11-29
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1795954024/qurevanta/blog/prior-authorization-api-2027.jpg
services: prior-authorization, pm-ehr-setup-support
---
Starting in 2027, many government-related health plans must run an electronic connection, called a Prior Authorization API, that can tell your software what needs authorization, what documentation the plan wants, and whether a request was approved, denied or needs more information. The requirement comes from the CMS Interoperability and Prior Authorization final rule, CMS-0057-F, and it generally takes effect January 1, 2027.

The build obligation sits with payers, not with your practice. You do not have to switch off the portal or throw out the fax workflow on New Year's Day. You should, however, find out which of your plans are covered, whether your EHR can actually connect, and whether your clinicians want the 10 MIPS bonus points available for 2027. Those answers take weeks to collect, so December is the time to ask.

## Which plans are covered

CMS calls them "impacted payers." The compliance date depends on the type of plan:

- **Medicare Advantage organizations:** January 1, 2027
- **State Medicaid and CHIP fee-for-service programs:** January 1, 2027
- **Medicaid managed care plans and CHIP managed care entities:** the first rating period beginning on or after January 1, 2027
- **Individual market Qualified Health Plan issuers on the Federally-Facilitated Exchanges:** plan years beginning on or after January 1, 2027

The second pair matters. A Medicaid managed care plan whose rating period starts later in the year is not late if its API is not live in January. Ask each plan for its date.

Original Medicare and employer-sponsored commercial plans are not on the impacted payer list. One payer brand can sell several products, some covered and some not, so build your tracking list by plan product rather than by logo. Accurate [eligibility verification](/resources/insurance-eligibility-verification) is what tells you which product the patient has.

Drugs are outside this rule altogether. CMS has proposed a separate rule on drug prior authorization (CMS-0062-P), which was still a proposal in the sources reviewed for this article.

## What already changed in 2026

Some of the most useful parts of CMS-0057-F are not waiting for 2027. If your team has not been holding payers to them, start now.

### Decision deadlines

Impacted payers, except Exchange plan issuers, must decide as quickly as the patient's condition requires, and no later than 72 hours for expedited requests or seven calendar days for standard requests. These are calendar days, not business days. CMS says the deadlines apply whether the request arrives by API, portal, fax, phone or another channel.

There is a catch. Many request types can be extended by up to 14 additional calendar days under conditions that differ by program. A payer that is past day seven may have taken a permitted extension, so ask before escalating.

Two details from the CMS FAQ help with follow-up:

- The clock starts when the payer receives the prior authorization request. An electronic check on whether authorization is needed does not start it.
- If the payer asks for documentation it had not told you about when you submitted, the clock does not stop or restart, although the payer may use an extension where program rules allow.

An illustrative timeline for a Medicare Advantage patient: a standard imaging request received Tuesday, January 12, 2027, is due for a decision by Tuesday, January 19, absent an extension. An expedited request received Friday, January 15, at 2:00 p.m. is due by Monday, January 18, at 2:00 p.m. The weekend counts.

### Specific denial reasons

Impacted payers must give a specific reason when they deny a prior authorization for a medical item or service, however you submitted it. The reason can come by portal, fax, email, mail or phone. If your staff are logging "denied, not approved" with nothing further, they are missing information the payer owes you.

### Public performance numbers

Impacted payers must post prior authorization metrics for the prior calendar year on their websites. The first set, covering 2025, was due March 31, 2026, and the reporting repeats annually. It includes:

- The list of items and services that require prior authorization, excluding drugs
- Approval and denial rates for standard and expedited requests
- The percentage of standard requests approved after appeal
- The percentage of requests where the review timeframe was extended and the request was approved
- Average and median decision times

These figures are useful in two places. A high approved-after-appeal rate suggests that appealing that plan's denials is worth the effort. And decision-time data gives you something concrete to bring to a contract or provider relations meeting.

## What the 2027 APIs actually do

### Prior Authorization API

This is the one your authorization staff will care about. It must be loaded with the plan's list of items and services that require authorization, identify documentation requirements, and support the request and the response. The response has to say one of three things: approved, with the date or circumstance when the authorization ends; denied, with a specific reason; or more information needed.

It does not promise instant answers. CMS states that the rule does not require real-time decisions through the API, and some requests will still need clinical review. Scheduling should keep its authorization lead times until you have your own data showing otherwise.

### Provider Access API

Less talked about, and potentially handy. Impacted payers must share patient data with in-network or enrolled providers who have a treatment relationship with the patient: claims and encounter data (without provider payment details or patient cost sharing), standard clinical data elements, and specified prior authorization information, again excluding drugs.

Two limits apply. The payer decides who has a treatment relationship through its own attribution process, and patients can opt out. A brand-new patient may not show up right away, so ask each plan how attribution works.

CMS also requires payers to add prior authorization information to the Patient Access API, so patients may be able to see request details in apps they connect. Expect more specific questions at the front desk.

## The MIPS measure: optional in 2027, required in 2028

CMS-0057-F originally made an "Electronic Prior Authorization" measure part of the MIPS Promoting Interoperability category starting with the 2027 performance period. The CY 2027 Physician Fee Schedule final rule changed that. If you read older summaries saying it is mandatory in 2027, they are out of date.

### Rules for the 2027 performance period

- The measure is **optional** and worth **10 bonus points** in Promoting Interoperability.
- Answering "No" does not affect the category score.
- You attest "Yes" if at least one non-drug item or service ordered during the performance period had its prior authorization requested electronically through a Prior Authorization API using certified EHR technology.
- The technology must be certified to one or more of ONC's three electronic prior authorization criteria, 45 CFR 170.315(g)(31), (32) and (33). A certified application connected to your primary EHR can count.

The rule is also specific about what does **not** qualify. If you query the payer and the answer is that no authorization is required, that transaction does not count. Sending a request and never getting a payer response does not count either. The request has to end as satisfied, approved or denied. A portal submission or a fax is not an API request.

### Rules beginning with 2028

The measure becomes required, and it gets harder. Within the same qualifying request, the clinician must use certified technology to discover coverage requirements, complete the documentation using templates and rules, submit the request and receive the payer's response.

Exclusions are available to a clinician who orders no medical items or services needing authorization, or only orders them from payers without a compliant API. CMS also says the first exclusion can apply if none of the year's requests needed the certified functionality. A clinician who answers "No," skips the attestation or fails to claim an applicable exclusion scores zero for the whole Promoting Interoperability category, which is weighted at 25% of the MIPS final score.

A separate measure for electronic prior authorization of **prescription drugs** is also required beginning with the 2028 performance period, with its own exclusions, including one for low-volume prescribers.

So treat 2027 as a paid rehearsal. The other fee schedule changes your billing team has to absorb are covered in our [2027 final rule summary](/resources/cms-2027-physician-fee-schedule-final-rule).

## What to do first: a December plan

Work these in order. Each step feeds the next.

1. **Pull your authorization volume.** List the last three to six months of requests by plan product, CPT or HCPCS code and ordering clinician. Mark drugs separately.
2. **Flag the impacted plans.** Next to each plan, note whether it is on the CMS list and what compliance date applies.
3. **Call your EHR vendor.** Ask the questions below and get answers in writing.
4. **Ask your top plans about their APIs.** How do providers register? What is the go-live date? Which clearinghouses or intermediaries connect? How does patient attribution work for the Provider Access API?
5. **Check MIPS status.** Confirm which clinicians report Promoting Interoperability, and decide whether the 2027 bonus is worth pursuing.
6. **Pick one pilot.** Choose a high-volume service with one payer whose API is live. One clean workflow teaches more than five half-built ones.
7. **Write the fallback.** Decide who switches to portal or phone, and how quickly, when an electronic request gets no response.

### Questions for your EHR or practice management vendor

- Which of the (g)(31), (g)(32) and (g)(33) criteria is your product certified to today? If not all three, what is the timeline?
- Which payers can you connect to now, and which are still in testing?
- Is there an added fee, and is it per transaction, per clinician or flat?
- Does the authorization number, approved codes, units and end date write back to the schedule and the claim?
- Can we run a report of API requests and their final status by clinician for MIPS documentation?

The write-back question deserves the most attention. An approval that sits in one system while the claim goes out of another without the number can still end in a [CO-197 authorization denial](/resources/denial-code-co-197).

## Keep your tracking log, and add a few fields

An API changes how the request travels. It does not remove the need to know where every request stands. Add these fields to whatever you use now:

- Plan product and whether it is an impacted payer
- Channel used: API, portal, fax or phone
- Date and time the payer received the request
- Standard or expedited, and the resulting due date
- Whether an extension was taken, and why
- Final status, specific denial reason and authorization end date

After a quarter, compare turnaround and rework by channel. That tells you whether the new route is saving staff time or only moving it. For the underlying process from order to approval, see our [prior authorization workflow guide](/resources/prior-authorization-workflow).

## Frequently asked questions

### Do providers have to use the Prior Authorization API in 2027?

The API requirements in CMS-0057-F apply to impacted payers. For practices, the main federal lever is the MIPS measure, which is optional for the 2027 performance period and required beginning with 2028, subject to exclusions. Individual payer contracts may add their own submission rules, so check them.

### Does the 2027 rule apply to Original Medicare or commercial insurance?

Neither Original Medicare nor employer-sponsored commercial plans appear on the CMS list of impacted payers. The list covers Medicare Advantage, Medicaid, CHIP and Qualified Health Plan issuers on the Federally-Facilitated Exchanges. Other programs, commercial policies and state laws can still impose their own requirements.

### How long does a payer have to answer a prior authorization request?

For impacted payers other than Exchange plan issuers, 72 hours for expedited requests and seven calendar days for standard requests, with extensions of up to 14 days allowed for many request types. Drugs follow separate rules.

### Are prescription drugs included in CMS-0057-F?

No. Its prior authorization policies exclude drugs. CMS has proposed separate requirements for drugs, and a MIPS drug prior authorization measure begins with the 2028 performance period.

## How we help

An electronic connection is only as good as the process around it. QureVanta's [prior authorization](/services/prior-authorization) team tracks requests, due dates, denial reasons and approval details so they reach the claim, and our [PM and EHR setup support](/services/pm-ehr-setup-support) helps practices configure the fields and workflows described above.

## Sources

- [CMS Interoperability and Prior Authorization Final Rule CMS-0057-F fact sheet (CMS)](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f)
- [Improving Prior Authorization Processes FAQ (CMS)](https://www.cms.gov/initiatives/burden-reduction/overview/interoperability/frequently-asked-questions/prior-authorization-api/improving-prior-authorization-processes)
- [Provider Access API FAQ (CMS)](https://www.cms.gov/initiatives/burden-reduction/overview/interoperability/frequently-asked-questions/provider-access-api)
- [CY 2027 Physician Fee Schedule final rule, CMS-1848-F (Federal Register public inspection)](https://public-inspection.federalregister.gov/2026-22743.pdf)

> This article is general educational information, not legal, medical or billing advice. Compliance dates, payer policies and MIPS requirements can change, so verify current rules with CMS, your payers and your EHR vendor.
