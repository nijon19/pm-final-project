# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | | _____ | _____ |
| _Leading indicator_ | | _____ | _____ |
| _Guardrail_ | | _____ | _____ |

# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A StreamLine subscriber who opens the app after a busy day and has limited time to watch.
- **Goal , what this user is ultimately trying to achieve:** Quickly find something worth watching that fits their mood and the time they have, then settle in and enjoy it.
- **Friction / moment of misery , the specific pain blocking their goal:** After scrolling through rows of titles, the viewer still can’t tell which ones are worth their evening. They close the app without starting anything.
- **Current workaround , the external tool or manual process they rely on (M2):** They look up recommendations on Google or open another streaming service to find something to watch.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Every time viewers leave to find something worth watching, the platform risks losing their evening to a competitor and their subscription at the next renewal.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For viewers with limited time to unwind, Spotlight will bring a small, curated selection of titles that helps them choose and start watching sooner, because every evening they spend on a competing service weakens their reason to renew.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** The funnel partly confirms my M2 finding: viewers browse but struggle to choose something worth watching. While 71% of homepage visitors browse titles, only 29% start playing, and search-to-play fell from 41% to 34%. The data also points to a problem beyond choosing a title: only 11% reach a 30-minute session, down from 19% six months ago. The funnel shows where viewers drop off, but it can’t tell us why they leave or whether they switch to a competitor.
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** Yes, the retention pattern is consistent with my M2 persona turning to Google or another streaming service when they struggle to find something worth watching. Month 1 retention was 74–79% for Spotlight cohorts versus 63–68% for Full Library cohorts. The biggest drop still happened in the first month across all cohorts, suggesting onboarding could do more to help new subscribers find something they want to watch in their first few sessions. Whether subscribers actually switched to a competitor remains open.
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** My time-pressed evening viewer fits the Wanderers segment. Trending titles make up 61% of their content mix, compared with 18% curated, and they have the lowest reported LTV at $8.40. That pattern supports my Module 2 finding: when choosing something worth watching feels like work, popular titles may be an easy fallback. The data shows what they watch and how much value they generate, while the interviews explain why browsing feels frustrating.
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** _(not filled in)_
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** _(not filled in)_
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** _(not filled in)_

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** From my persona summary: “After scrolling through rows of titles, the viewer still can’t tell which ones are worth their evening. They close the app without starting anything.”
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** 71% of homepage visitors browse titles, but only 29% start playing. Search-to-play fell from 41% to 34%. Month 1 retention was 74–79% for Spotlight cohorts versus 63–68% for Full Library cohorts, and Spotlight-exposed Wanderers had 22 percentage points lower churn than unexposed Wanderers.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** A time-pressed evening viewer in the Wanderers segment who wants to find something worth watching quickly, but often gives up after browsing and looks elsewhere.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** New Wanderers spend too much of their limited viewing time browsing without finding a title they feel confident starting.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** More new Wanderers start watching early in their subscription, giving them a reason to return and stay subscribed through Month 1.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** First-session play-start rate: the percentage of eligible new Wanderers who start a title in their first session after seeing their assigned homepage.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** 30+ minute session rate among existing subscribers stays at or above the control group’s rate if they also see the updated homepage.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Run a randomised A/B test for at least six weeks and wait until enough participants have reached Month 1 to assess retention reliably. Scale if first-session play starts rise by at least 5 percentage points versus control, Month 1 retention improves, and the guardrail holds. Pivot if starts improve without a retention gain. Stop if the test rules out the target lift or shows harm to existing subscribers.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** My Module 1 hook was about losing viewers to competitors, and the data narrowed it to a testable bet: helping new Wanderers find something worth watching in their first session could improve first-month retention.

