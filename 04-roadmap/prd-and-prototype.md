# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A new StreamLine subscriber who fits the Wanderer profile. They have limited time to unwind and want to quickly find something worth watching.
- **Primary success metric (M3), your leading indicator:** First-session play-start rate among new Wanderers. Measure the percentage who intentionally start a film or episode in their first session. Target a 5-percentage-point lift versus the current homepage in an A/B test.
- **Moment of misery (M2), the specific friction blocking the goal:** After scrolling through rows of titles, the viewer still can’t tell which one is worth their evening. They close StreamLine without starting anything and look on Google or another streaming service.
- **Guardrail metric (M3), what must not drop or break:** 30+ minute session rate among existing subscribers. If the updated homepage is shown to existing subscribers, the share of their sessions reaching 30 minutes should stay at or above the control group’s rate.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** A1: Spotlight Curated Rail. A short, hand-picked list on the homepage gives time-pressed Wanderers a place to start. It’s the most direct test of whether curation improves first-session play starts, and it could reuse the existing homepage rail.

A3: Hidden Gem Badge. A badge can help overlooked titles stand out while viewers browse. It looks like a low-effort win if the team already has a reliable way to identify which titles qualify.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I lowered A5, Personalized Spotlight Queue from Value 4 to 3. The cohort data gives us a reason to test curation, but it doesn’t isolate the benefit of AI personalisation. New Wanderers also have little viewing history in their first session.
I lowered A9, Advanced Filter Engine from Value 2 to 1 because my persona already struggles to choose, and adding more filters asks them to do more of the work.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes, slightly. A9 was the Engineering request I downgraded. My M2 finding was that viewers struggle to decide what’s worth watching. More filters could help someone with a specific title or preference in mind. The Sales requests, A8 Watch Party and A10 Offline Download, were already scored at 1.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** No. A1, Spotlight Curated Rail already had the maximum Value score of 5. The funnel shows that 71% of homepage visitors browse and only 29% start playing. Spotlight-exposed Wanderers also had 22 percentage points lower churn than unexposed Wanderers. That makes A1 the first thing I’d test. The churn gap is an observed association.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** A1 Spotlight Curated Rail, A4 Mood-Based Entry Point, and A9 Advanced Filter Engine. Build A1 first and use it for the Lab 2 prototype.
- **What I cut, and the “no” I’m protecting the scope from:** A6 Spotlight Digest Email. It encourages return visits, while this sprint focuses on helping new Wanderers start watching in their first session.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/nijon19/pm-final-project/blob/main/04-roadmap/Screenshot%202026-12-02%20at%2014.23.21.png?raw=true


- **The "Now" feature I'm scoping (name + one-line core description):** _(not filled in)_
- **My finalized Must-Haves (after overriding the AI):** _(not filled in)_
- **What I demoted from Must → Should/Won't, and why:** _(not filled in)_
- **One thing my PRD makes explicit that a vague brief would have missed:** _(not filled in)_
- **Where the prototype revealed a gap in my PRD logic (what I updated):** _(not filled in)_
- **My shareable prototype URL:** _(not filled in)_
