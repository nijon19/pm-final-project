# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview
# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Show a short, curated selection near the top of the StreamLine homepage. Treatment sees the Spotlight Curated Rail. Control sees the current homepage. |
| Persona | The Wanderer |
| Expected outcome | More new Wanderers find a title worth watching and start playback during their first session. |
| Primary success metric | Percentage of eligible new Wanderers who start playback at least once in their first session. Target +5 percentage points vs. control. |
| Baseline rate | Enter the current first-session play-start rate for new Wanderers from M3. The 11% shown in the builder is an example for a different metric. |
| Guardrail metric | Percentage of existing subscribers’ sessions that last 30 minutes or more. Measure this in a separately randomized existing-subscriber cohort. |
| Guardrail boundary | The 30+ minute session rate among existing subscribers should stay at or above control. |
| Second guardrail | · |
| Minimum Detectable Effect | +5 percentage points |
| Sample size per arm | Use the calculator with your M3 baseline, a 5-point MDE, 80% power, and 5% significance. If your actual baseline is 11%, detecting an increase to 16% takes approximately 735 new Wanderers per arm. |
| Traffic split | 50/50 |
| Test duration | 14 days |
| Significance threshold | p < 0.05 |

## Control vs. Variant
- **Control (A):** Viewers see the current StreamLine homepage and browse the existing rows. The moment of misery is scrolling through rows of titles and still being unsure what’s worth watching. Across the overall funnel, 71% of visitors browse and 29% start playing. Use the experiment’s control group to measure the baseline for new Wanderers.
- **Variant (B):** Add one Spotlight rail with six hand-picked titles near the top of the homepage. From the M4 PRD: “StreamLine header, Spotlight heading, and one curated rail. Cards show artwork, title, and runtime. They support tap, click, and keyboard activation.” Selecting a card opens that title’s detail page. Playback requires an explicit Play action.
- **Held constant (isolation check):** Both groups use the same app version, catalogue, recommendation engine, existing homepage rows, search, title pages, playback flow, onboarding, notifications, and signup messaging. The Spotlight rail is the only difference.

## Hypothesis
> I believe that Show a short, curated selection near the top of the StreamLine homepage. Treatment sees the Spotlight Curated Rail. Control sees the current homepage. for The Wanderer will result in More new Wanderers find a title worth watching and start playback during their first session., as measured by a +5 percentage points change in Percentage of eligible new Wanderers who start playback at least once in their first session. Target +5 percentage points vs. control. within 14 days. We will protect Percentage of existing subscribers’ sessions that last 30 minutes or more. Measure this in a separately randomized existing-subscriber cohort. throughout the test.

## Shipping criteria
> We will **ship** if Percentage of eligible new Wanderers who start playback at least once in their first session. Target +5 percentage points vs. control. improves by ≥ +5 percentage points at p < 0.05 and Percentage of existing subscribers’ sessions that last 30 minutes or more. Measure this in a separately randomized existing-subscriber cohort. does not reach The 30+ minute session rate among existing subscribers should stay at or above control. after 14 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 14 days, no results reviewed before this date.


_____

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | _____ |
| Experiment design (A/B, etc.) | _____ |
| Primary metric | _____ |
| Guardrail metric | _____ |
| Decision rule (ship / kill / pivot) | _____ |

## Findings & decision _(after running it)_

_____
