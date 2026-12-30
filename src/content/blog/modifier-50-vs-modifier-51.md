---
title: Modifier 50 vs Modifier 51: Bilateral and Multiple Procedures Explained
description: Modifier 50 is for the same procedure on both sides of the body, and modifier 51 is for multiple different procedures. See how Medicare pays each and how to bill them.
category: Coding
date: 2026-12-30
image: https://res.cloudinary.com/dr3ie9gpz/image/upload/f_auto,q_auto,c_fill,w_1200,h_720/v1798632181/qurevanta/blog/modifier-50-vs-modifier-51.jpg
services: charge-entry, coding-audit, claims-submission
---
Modifier **50** and modifier **51** both tell a payer that more than one procedure happened in the same session, and that is why they get mixed up. They are not interchangeable. Modifier 50 says the *same* procedure was done on *both sides* of the body. Modifier 51 says *different* procedures were done by the same physician on the same day. Using the wrong one, or using either on a code that never takes it, is a steady source of underpayments and rejected lines.

This guide uses the Medicare Claims Processing Manual (Chapter 12, the version issued 05-07-26) as the baseline, because most commercial payers copy or adapt Medicare's logic. Where payers differ, we say so.

## The short answer

- **Modifier 50 (bilateral procedure):** the same procedure, both sides, same session. Think a bilateral knee arthroscopy or cataract surgery on both eyes in one session.
- **Modifier 51 (multiple procedures):** two or more *different* procedures by the same physician, same patient, same day. Think a skin lesion excision plus a separate repair at another site.
- **Neither one** belongs on a code whose descriptor already says "bilateral," or on codes that Medicare flags as not subject to the adjustment.

Both modifiers trigger a payment reduction rather than full payment on every line. They also interact when a bilateral procedure and another procedure happen on the same day, which is where most billing errors start.

## How Medicare treats modifier 50

Chapter 12, section 40.7 of the manual defines bilateral surgeries as procedures performed on both sides of the body during the same operative session or on the same day. A few rules matter in daily work.

1. **If the code descriptor already says bilateral, do not add 50.** The manual gives code 27395 ("multiple, bilateral") and 52290 ("unilateral or bilateral") as examples. The fee schedule already reflects the extra work.
2. **If the descriptor does not say bilateral, report modifier 50.** Medicare wants it as a **single line item**. The manual notes this differs from CPT guidance, which describes bilateral procedures as two line items.
3. **Medicare's system also recognizes the same code on two lines with LT and RT.** The manual says the system identifies bilateral surgeries either by the 50 modifier or by the same code reported once with LT and once with RT. In practice, follow your contractor's instructions for the format it prefers.
4. **A fee schedule indicator decides whether the adjustment applies.** For the bilateral indicator, values of 0, 2 or 3 mean the bilateral payment rules do not apply, and payment is the lower of the billed amount or 100 percent of the fee schedule amount. A value of 1 means the standard rule applies: the lower of the billed amount or **150 percent** of the fee schedule amount.

That 150 percent is why billing two separate unilateral lines at full price does not work. The payer pays one and a half times the single-side allowable, not double.

> The manual adds a useful warning: some codes with a bilateral indicator of 0 can legitimately be performed more than once in a day, but they would never be considered bilateral and should not carry modifier 50.

## How Medicare treats modifier 51

Section 40.6 covers multiple surgeries: separate procedures by the same physician (or physicians in the same group) on the same patient, in the same operative session or on the same day, for which separate payment may be allowed. Two ideas are worth separating right away.

First, **bundled work is not a multiple procedure.** The manual says multiple surgeries are distinguished from procedures that are components of, or incidental to, a primary procedure. Those are not separately billable at all, which is a [CO-97 denial](/resources/denial-code-co-97) waiting to happen, not a modifier 51 situation.

Second, **the billing instruction is simple.** Report the more major procedure without modifier 51. Report the additional procedures performed that day with modifier 51. The "more major" procedure is chosen by the fee schedule amount, not by which line has the larger charge, so the line you bill first may not be the one Medicare treats as primary.

For the standard multiple procedure rules, Medicare ranks the procedures by fee schedule amount and pays:

- 100 percent of the fee schedule amount for the highest-valued procedure
- 50 percent for the second through fifth highest-valued procedures
- the sixth and any later procedures are reviewed manually and paid "by report," and that payment should not fall below 50 percent of the full amount for codes under the standard rule

Some code families use special rules. The manual describes a separate method for multiple endoscopies from the same base procedure: full value for the highest-valued endoscopy plus the difference between each additional endoscopy and the base endoscopy. A code with a multiple surgery indicator of 0 is not subject to the reductions at all.

CMS publishes these indicators in the Medicare Physician Fee Schedule relative value files, so the first step for any unfamiliar code pair is to look up its indicators for the date of service.

## A worked example (illustrative numbers)

These amounts are invented to show the mechanics; they are not real fee schedule values.

A surgeon performs the same bilateral-eligible procedure (call it Procedure A) on both knees, and also a different procedure (Procedure B) in the same session.

- Procedure A: fee schedule amount $800, bilateral indicator 1
- Procedure B: fee schedule amount $500, unilateral

**Step 1: price the bilateral procedure.** $800 × 150 percent = $1,200, treated as one payment amount.

**Step 2: rank everything by value.** The manual says to consider the bilateral procedure at 150 percent as one amount, rank it with the remaining procedures, and then apply the multiple procedure reductions. A ($1,200) ranks above B ($500).

**Step 3: apply the multiple procedure percentages.** A at 100 percent is $1,200. B at 50 percent is $250.

**Total allowed:** $1,450.

**How it would be coded.** Procedure A is billed with modifier 50 on one line, one unit. Procedure B is billed with modifier 51 (or without it if your payer says it applies the reduction automatically). Check the line order so the higher-valued procedure comes first.

## Modifier 50 vs 51 at a glance

- **Meaning:** 50 is the same procedure on both sides. 51 is different procedures, same session.
- **Medicare payment:** 50 is up to 150 percent of one side when the indicator allows. 51 uses 100 percent for the top procedure and 50 percent for the next four under the standard rule.
- **Where it goes:** 50 on the single bilateral line. 51 on the additional procedures, not on the most major one.
- **Common error:** 50 on a code that is already bilateral by definition. 51 on a service that is really bundled and should never be billed separately.

## Where payers differ

Medicare's manual is clear, but real claims run into a mix of contractors and commercial plans. Three differences cause the most grief.

- **Whether to append 51 at all.** The manual tells physicians to report additional procedures with 51, yet some payers and contractors tell billers to leave it off and let the system apply the reduction. Others require it. Read your payer's policy rather than assuming.
- **One line or two for bilateral.** CPT guidance describes two lines (often with RT and LT), while the Medicare manual asks for one line with 50. Commercial payers go either way. A claim billed in the wrong format can reject or pay only one side.
- **The percentage.** Commercial plans set their own bilateral and multiple procedure percentages in their policies and contracts. Do not assume they match Medicare's 150 percent and 100/50 percent figures. Your contract controls.

## Modifier 50, 51 and the other modifiers

Several other modifiers sit close by, and the combination often decides whether a line pays.

- **Modifier 59 or X modifiers:** these say two procedures were distinct and are about getting past a bundling edit, not about a payment reduction. See [modifier 59 explained](/resources/modifier-59-explained). Using 51 where 59 is needed will not break the bundle, and 59 does not substitute for 51.
- **Modifier 25:** this belongs on an E/M visit on the same day as a procedure, not on procedure lines. See [modifier 25 explained](/resources/modifier-25-explained).
- **Global period modifiers (24, 57, 58, 78 and 79):** procedures and visits that fall inside a global period raise separate questions. See the [global period modifiers guide](/resources/global-period-modifiers-24-57-58-78-79).

## A checklist before you release the claim

1. Does the code descriptor already say "bilateral" or "unilateral or bilateral"? If yes, no modifier 50.
2. Look up the bilateral and multiple procedure indicators for each code on the date of service.
3. Confirm the note documents both sides, or each separate procedure, and the laterality.
4. Is any pair actually bundled under NCCI? If so, 51 will not rescue it.
5. Put the highest-valued procedure first and the additional procedures after it.
6. Check the payer's rule on 51, and on one line vs two for bilateral.
7. Confirm the unit count the payer expects on a bilateral line billed with modifier 50.

A periodic [coding audit](/services/coding-audit) is a quick way to see whether your surgeons' charge entry matches these rules, and a good [clean claim rate](/resources/clean-claim-rate) depends on getting them right at charge entry.

## Frequently asked questions

### Can I bill modifier 50 and modifier 51 on the same claim?

Yes, when a bilateral procedure and a different procedure are performed in the same session. The bilateral procedure carries 50. The other procedure may carry 51 if your payer wants it. Under Medicare's method, the bilateral procedure is first priced at 150 percent as one amount, then ranked with the rest.

### Does Medicare pay 200 percent for a bilateral procedure?

For codes where the bilateral indicator is 1, the manual says Medicare bases payment on the lower of the billed amount or 150 percent of the fee schedule amount. Some commercial contracts differ, so check yours.

### Should modifier 51 go on the first procedure on the claim?

No. The Medicare manual says to report the more major procedure without modifier 51 and add 51 to the additional procedures. "More major" is based on the fee schedule amount.

### Can I use modifier 51 to get a bundled code paid?

No. Modifier 51 describes multiple separately payable procedures. It does not override NCCI edits or bundling. If two codes are bundled and the work was truly distinct, that is a modifier 59 or X modifier question with documentation behind it.

### Do I use RT and LT or modifier 50?

It depends on the payer. Medicare's manual describes one line with 50, and it also recognizes the same code once with RT and once with LT. Follow the format the payer's billing instructions give.

## How we help

Surgical and procedural claims fail most often at charge entry, where laterality, sequencing and modifier choices are made. Our [charge entry](/services/charge-entry) team applies payer-specific modifier rules before submission, and our [claims submission](/services/claims-submission) specialists watch for lines that pay short so they can be appealed or corrected quickly.

## Sources

- [Medicare Claims Processing Manual, Chapter 12: Physicians/Nonphysician Practitioners (CMS)](https://www.cms.gov/Regulations-and-Guidance/Guidance/Manuals/downloads/clm104c12.pdf)
- [Physician Fee Schedule Relative Value Files (CMS)](https://www.cms.gov/medicare/payment/fee-schedules/physician/pfs-relative-value-files)

> This article is general educational information, not legal or coding advice. Verify current Medicare rules, fee schedule indicators and your payer contracts before billing or appealing a claim.
