# Session excerpt: Chair Filler

> **Fictional example**, shortened. It shows how the skill talks: one question at a time, a reaction to every answer, pushback backed by sources, and a written verdict. Full result: [`ideas/chair-filler.md`](../ideas/chair-filler.md).

---

**Founder:** I want to build a text-message waitlist for dental practices. When someone cancels, it texts patients who want an earlier slot and books whoever replies first.

**Partner:** Here's your idea in one sentence: for office managers at solo dental practices who lose revenue to late cancellations, a text waitlist that offers the freed slot automatically, unlike calling down a paper list. Is that right?

**Founder:** Yes.

**Partner:** I'll ask nine quick questions, one per dimension, before discussing anything.

**Question 1:** Think of the last time a practice you know had a late cancellation. What happened, and what did they do about it?

---

*(Diagnostic continues. Then, on Problem:)*

**Founder:** No-shows are huge in dentistry. I read they run 15% or more.

**Partner:** That number matters, so I checked it. The 15% figure comes from a blog by a company that sells scheduling software ([Clerri](https://clerri.com/blog/dental-patient-no-show-statistics/)). Data from more than 2,500 practices puts the average at about 4%, and top practices at 1% ([Becker's](https://mail.beckersdental.com/dentists/43787-where-dental-practices-stand-on-scheduling-patient-retention.html)).

My view: the problem is real, but probably a quarter of the size you assumed. Steve Blank: "The dumbest person with a fact trumps anyone with an opinion."

**Question:** Of the three office managers you talked to, how do they fill a cancelled slot today?

**Founder:** Two use their practice software's waitlist. One calls a paper list.

**Partner:** That's the most important answer so far. Two of three already have your product, inside software they pay for. Rob Fitzpatrick: "If they haven't looked for ways of solving it already, they're not going to look for (or buy) yours." These two looked and found one.

I also checked the market. Waitlist texting is an existing product category ([DoctorConnect](https://doctorconnect.net/dental-waitlist-management-software-optimizing-patient)). Weave's $199/month plan includes two-way texting ([Capterra](https://www.capterra.com/p/141842/Weave/pricing/)).

**Question:** What would make a practice with a working waitlist switch to yours?

**Founder:** A simpler interface. Their software is clunky.

**Partner:** Pushing back. Office managers don't switch their practice software for one feature, and a standalone tool would have to sync with it, which is the hardest part to build. Both managers who use a waitlist said it works fine. A simpler interface is better for you; it has to be better for them. The Working Backwards test: if it isn't "meaningfully better (faster, easier, cheaper) than what is already out there", it "isn't worth building."

**Question:** Is there a version where the third practice, the one with a paper list, is the whole market?

---

*(Solution exploration, stress tests, then:)*

**Partner:** Verdict: **Kill.** Edge fails on facts: the feature exists inside software practices already pay for, and two of three practices you interviewed use it. This is a cheap kill: about 45 minutes, and no code. What would reopen it: 10 interviews where at least 5 practices have no texting software and have looked for a fix in the past year.

Writing `ideas/chair-filler.md` and updating the README table.
