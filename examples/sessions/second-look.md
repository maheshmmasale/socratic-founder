# Session excerpt: Second Look

> **Fictional example**, shortened. This one shows a contrarian belief checked against data, a legal pushback with a source, solution exploration, and a test with pass marks set in advance. Full result: [`ideas/second-look.md`](../ideas/second-look.md).

---

*(After the diagnostic. Stress test: contrarian check.)*

**Partner:** Peter Thiel's question, which he asks every job candidate: "What important truth do very few people agree with you on?"

**Founder:** Appeals work. Insurers deny because most people never push back, not because the denials are right.

**Partner:** That's checkable, so I looked:
- HealthCare.gov insurers denied 19% of in-network claims in 2024, and fewer than 1% of denials were appealed ([KFF](https://www.kff.org/patient-consumer-protections/claims-denials-and-appeals-in-aca-marketplace-plans-in-2024/)).
- In Medicare Advantage, 11.5% of denied prior authorizations were appealed in 2024, and about 81% of those appeals won ([KFF](https://www.kff.org/medicare/medicare-advantage-insurers-made-nearly-53-million-prior-authorization-determinations-in-2024/), [AHA](https://www.aha.org/node/708261)).

My view: the data supports you. A pushback on the leap, though: those are patients appealing and prior authorizations, not practices appealing claim denials. The best practice-side number I found is hospital data: 54% of appealed private-payer denials eventually paid ([Merits, citing Premier](https://meritsappeals.com/research/the-25-billion-rework)). Your aged, small denials will likely do worse. Your belief is plausible, not proven for your segment.

**Question:** What recovery rate on denials older than 60 days would make this worth doing?

---

*(On Money.)*

**Founder:** I'll charge 20% of whatever we recover. Practices only pay if it works.

**Partner:** Easy for a practice to say yes to. But there's a rule you need to know about. For Medicare, a billing agent's pay must not be "related in any way to the dollar amounts billed or collected" ([42 CFR 424.73](https://www.law.cornell.edu/cfr/text/42/424.73)). One practitioner view is that a percentage contract can still be legal if the provider receives the money directly ([AAPC](https://aapc.com/codes/scc_articles/article_pdf/44/compliance-better-a-flat-fee-than-a-round-target-on-your-back)). That's a lawyer's call, not ours.

Here are three ways to price it, as drafts:

| Option | Example | Trade-off |
|---|---|---|
| Percentage of recovered dollars, invoiced after the payer pays the practice | Common among billing companies | Best alignment; needs legal review |
| Flat fee per appeal worked | Claimable charges patients about $50 per case ([PYMNTS](https://www.pymnts.com/artificial-intelligence-2/2026/insurance-denials-meet-their-match-in-ai-powered-appeals/)) | Clean legally; practice pays even when appeals lose |
| Monthly subscription | Most denial software | Predictable; the hardest sell to a small practice |

**Question:** Which would you test first, and what would make you switch to another?

**Founder:** Percentage, with payers paying the practice directly. If the lawyer says no, flat fee.

**Partner:** Recorded as an open item: lawyer review before the first invoice.

---

*(XYZ and kill criteria.)*

**Partner:** Draft hypothesis: "At least 30% of 50 denials older than 60 days are overturned and paid within 60 days, and both practices pay the invoice." Pass marks:
- **Go:** 30% or more recovered, and both practices pay.
- **Unclear:** 15–30% recovered, or only one practice pays. Try a flat fee.
- **Stop:** under 15%, or neither practice pays.

I set 30% below the hospital figure on purpose, because aged denials are harder.

**Founder:** Agreed. 60 hours, by 2027-03-31.

**Partner:** Verdict: **Test.** Evidence 20/36. No fatal flaw found. The riskiest assumption is recovery rate and payment on aged denials, and there's a concierge pilot to test it. Before any patient data moves: sign a BAA and get a lawyer to review the fee structure. Writing `ideas/second-look.md`.
