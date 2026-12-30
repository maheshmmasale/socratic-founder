# Second Look

> **Fictional example.** The founder, their conversations and their numbers are invented to show what the skill produces. Market facts are real and linked; they were checked in December 2026 and may have changed. Nothing here is legal advice.

**Status:** Testing
**Last session:** 2026-12-29
**One-liner:** For independent specialty practices that write off denied insurance claims because appeals take staff time, Second Look works their aged denials end to end, with AI-drafted appeals reviewed by a person, and is paid only when money comes back. Enterprise denial software, by contrast, can take months to implement.

## Idea map

| Dimension | Level (0-4) | Evidence and its source |
|-----------|-------------|-------------------------|
| Problem | 3 | Founder spent a day with the billers at each of 2 independent orthopedic practices. Both had denial backlogs; one had ~140 denials older than 60 days, mostly under $300, that it planned to write off (own data). |
| Demand | 3 | Both practice managers sent a de-identified export of last quarter's denials within a week of being asked (own data: they acted, not just agreed). Nobody has paid yet. |
| Edge | 2 | Enterprise tools target large organizations; one review puts Waystar implementations at 6-12 months ([Aegis Health](https://aegishealth.us/blog/best-healthcare-denial-management-software-hospitals), citing MD Clarity). Funded startups exist: Amperos ($16M Series A, April 2026, [MedCity News](https://medcitynews.com/2026/04/startup-helping-providers-manage-denied-claims-raises-16m/)). Edge: done-for-you, no implementation, paid only on recovery. Unproven. |
| Wedge | 2 | Orthopedics: 54% of orthopedic surgeons were in private practice in 2024; 47.4% of all physicians worked in practices of 10 or fewer ([AMA](https://www.ama-assn.org/practice-management/private-practices/smaller-share-doctors-private-practice-ever)). |
| Money | 2 | Reworking a denied claim costs about $25.20 (Change Healthcare data cited by MGMA, via [WeBill Health](https://webillhealth.com/2026-denial-benchmarks/)), so small denials often aren't worth working by hand. Price untested; percentage fees face a Medicare rule (see Blockers). |
| Reach | 2 | Founder's former revenue-cycle colleagues; 2 practices so far. No repeatable channel. |
| Moat | 1 | Belief: a growing record of which appeal arguments win with which payer compounds over time. |
| Build | 3 | Spike: drafted 12 appeal letters from de-identified denials; a biller rated 9 of 12 sendable with light edits (own data). HIPAA business associate agreement (BAA) with the AI vendor not yet in place. |
| Founder | 2 | Former hospital revenue-cycle analyst, now a software engineer; 10 hours/week; wants a company, not a side income (founder said). |

## What we established

- HealthCare.gov insurers denied 19% of in-network claims in 2024, ranging from 3% to 36% by insurer, and consumers appealed fewer than 1% of denials ([KFF](https://www.kff.org/patient-consumer-protections/claims-denials-and-appeals-in-aca-marketplace-plans-in-2024/)).
- Medicare Advantage: only 11.5% of denied prior authorization requests were appealed in 2024 ([KFF](https://www.kff.org/medicare/medicare-advantage-insurers-made-nearly-53-million-prior-authorization-determinations-in-2024/)), and about 81% of appeals were overturned ([AHA summary](https://www.aha.org/node/708261)).
- Those are consumer appeals and prior authorizations, not practices appealing claim denials, so they support "appeals are underused" only by analogy.
- Hospitals: 54.3% of appealed private-payer denials were eventually paid (Premier, cited by [Merits](https://meritsappeals.com/research/the-25-billion-rework)). Small, aged practice denials will likely do worse.
- Practices typically see 7-8% of claims denied on first submission (MGMA, July 2026, cited by [WeBill Health](https://webillhealth.com/2026-denial-benchmarks/)).
- The market is funded and active. Amperos raised $16M in April 2026 ([MedCity News](https://medcitynews.com/2026/04/startup-helping-providers-manage-denied-claims-raises-16m/)). Claimable (about $50 per case) and Counterforce Health serve patients, not practices ([PYMNTS](https://www.pymnts.com/artificial-intelligence-2/2026/insurance-denials-meet-their-match-in-ai-powered-appeals/)).
- Medicare rule: a billing agent's compensation must not be "related in any way to the dollar amounts billed or collected" ([42 CFR 424.73](https://www.law.cornell.edu/cfr/text/42/424.73)). One practitioner view is that a percentage contract can still be legal if the provider receives the payment directly ([AAPC](https://aapc.com/codes/scc_articles/article_pdf/44/compliance-better-a-flat-fee-than-a-round-target-on-your-back)).

## Open assumptions

1. Aged denials (over 60 days) are still recoverable often enough to pay for the work. Many may be past the payer's appeal deadline.
2. Practices pay an invoice for money they have already received.
3. Practices that outsource billing will let a second company work their denials.
4. A fee structure exists that is legal for Medicare claims and still aligned with results.

## Open items and disagreements

- **Contingency pricing.** The founder wanted 20% of recovered dollars. The partner raised 42 CFR 424.73. The founder proposed having payers pay the practice directly, then invoicing the practice. Partner's view: plausible, but it needs a healthcare lawyer before the first invoice. Open.
- **"Big players won't bother with small practices."** The founder believes this. The partner pointed to funded startups already selling to providers. The founder still disagrees. Revisit after the pilot.

## Pros

- Large, documented, underused appeals.
- Pay-on-recovery is easy to say yes to.
- Founder has domain experience and a working spike.

## Cons

- Crowded and funded market.
- Medicare rule constrains percentage pricing.
- HIPAA compliance is required from day one.

## End goal

The default way independent practices recover denied revenue, starting with orthopedics.

## Possible outcomes

- **Base case:** the pilot recovers some money but too little per claim; reshape to flat fees or a single payer.
- **Best case:** high recovery on aged denials, both practices pay, and referrals among practice managers.
- **Worst case:** most aged denials are past their deadlines; recovery is near zero.
- **Founder's odds:** 15% (base rate estimate: 10%).

## Next test

- **Hypothesis:** at least 30% of 50 denials older than 60 days are overturned and paid within 60 days, and both practices pay the invoice.
- **How:** a concierge pilot. Sign a BAA; work the denials by hand with AI drafts and human review; payers pay the practice directly; invoice afterward, after a lawyer reviews the fee structure.
- **Pass / fail:** 30% or more recovered and both practices pay: go. 15-30%, or only one practice pays: unclear; try flat-fee pricing. Under 15%, or neither pays: stop.
- **Deadline:** 2027-03-31
- **Hours cap:** 60

## Milestones

1. BAA and a lawyer's review of the fee structure.
2. Pilot result by 2027-03-31.
3. If go: 5 more orthopedic practices through referrals.

## Blockers

- HIPAA: a BAA with each practice and the AI vendor before handling any patient data.
- 42 CFR 424.73 and state rules on percentage-based billing: lawyer review.
- Payer appeal deadlines vary; aged denials may be past them.

## Time demand

60 hours through 2027-03-31, then about 10 hours/week.

## Premortem

1. Most aged denials were past the appeal deadline (founder).
2. Recovered amounts were too small to cover the fee (founder).
3. The practices' outsourced billing company refused to cooperate.
4. Payers answered appeals with form denials.
5. A funded competitor moved down-market first.
6. A HIPAA incident.

## Kill criteria

Under 15% recovery, or neither practice pays, by 2027-03-31, within 60 hours.

## Session log

- 2026-12-29: first session, about 70 minutes. Verdict: Test. Evidence 20/36. Riskiest: recovery rate and willingness to pay on aged denials.
