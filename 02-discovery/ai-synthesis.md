# AI Synthesis — Product Health & Insights Summary

> **Module 2 · Lab 1.** Repo file `02-discovery/ai-synthesis.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 1 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Research & Competitive Analysis** slide of your Module 6 final deck, alongside `competitive-and-journey.md`.

## Responses
# AI Synthesis, Product Health & Insights Summary (Module 2)

## Responses
- **Moment of misery / red flag #1 (e.g., “user gave up after 3 tries”):** Priya scrolls for about 20 minutes, closes StreamLine without watching anything, and goes back to a DVD.
- **Moment of misery / red flag #2:** Tom cancels StreamLine because the growing catalogue feels like a warehouse. He watches both films a competitor hand-picks for him each week.
- **Moment of misery / red flag #3:** Ken saves a film on his phone, but it never appears on his TV. He never finds it again. The watchlist sync bug generated 340+ support tickets that quarter.
- **Product Health & Insights Summary (Claude's output):** # Synthesis

You have two different problems in this data. The bug list covers one of them, and the research notes show a second, larger one that no ticket addresses.

## 1. Reliability and continuity (bug-driven)

Most of these notes map directly to a ticket:

| Research | Bug | What's happening |
|---|---|---|
| UXR-06 Ken | BUG-1058 (Critical) | My List doesn't sync, so saved intent is lost |
| UXR-11 Nadia | BUG-1061 (High) | Resume position isn't shared across devices, so she never finished |
| UXR-08 Raj | BUG-1042 (High), BUG-1110 | Playback freezes and kicks to home, so he left for YouTube |
| UXR-05 Dana | BUG-1077 (Medium) | Full-volume autoplay with no off switch, so she muted the TV |
| UXR-07 Lucia | BUG-1080 (Medium) | Search only handles exact titles |
| UXR-02 Marcus | BUG-1091 (High) | "Because you watched" repeats the same franchise |

BUG-1058 and BUG-1061 are the same underlying failure: the app doesn't keep track of what the person wants or has done across devices. They are probably one cross-device state service problem, and fixing them together may be cheaper than treating them separately. Ken and Nadia both gave up on something they had already chosen, which is worse than not finding it.

## 2. Choice overload and lost curation (no ticket)

Six notes (UXR-01, 03, 04, 09, 10, 12) describe a product that works but still fails people. The recurring themes:

- **Too much, with no guidance.** Priya scrolls for twenty minutes and leaves, and half the focus group wants someone to "just tell me what's good tonight."
- **Trust has shifted to humans.** Tom's competitor sends two hand-picked films a week, and he watches both. Marcus misses human curators, and Sam trusts friends over the algorithm.
- **The algorithm looks like it serves engagement, not satisfaction.** Sam says it "just wants me to keep scrolling."
- **No way to browse by mood or occasion** (Beth).
- **Low-effort retreat to the familiar** (Aisha's comfort shows).

Tom's churn came from this problem, not from a bug. Raj left because of a bug, but only for one session. That's a thin sample, but it suggests the discovery problem is the one that costs you subscribers.

## Suggested prioritization

1. **Now:** Fix BUG-1058, BUG-1061 and BUG-1042. They hit the most users and have the clearest evidence, including 340+ tickets for the sync issue.
2. **Quick win:** Add an autoplay off switch and respect the volume setting (BUG-1077). It's probably small to build, and Dana's reaction was strong. I'd raise it to High, since muting the TV is a rejection of the whole home screen.
3. **Bridge work:** Natural-language search (BUG-1080). Lucia's "slow quiet French drama" and Beth's "quiet Sunday" are the same need, so it's both a bug fix and the first step toward mood-based browsing.
4. **Strategic bet:** Curated picks (a short "tonight's pick" or editorial collections), mood and occasion browsing, and friend or social recommendations. Treat BUG-1091 as part of this rather than a standalone fix: diversifying "Because you watched" won't help if the whole model is genre-matching.
5. **Backlog:** BUG-1099, 1104, 1110 and 1121 are real but nobody in the research mentions them. BUG-1121 (finished titles lingering) is a quick fix that supports the continuity theme.

## Caveats

- This is 12 qualitative notes, so it shows themes, not prevalence. Before committing to the curation bet, check it against behavioral data such as browse-without-play rate and time-to-first-play.
- Several quotes come from lapsed or older users, who may not represent the core base.

I can turn this into a PRD or opportunity brief, a prioritized backlog with effort and impact scoring, or a short research-readout deck. Which would help most?
- **Did the AI catch the specific moment of misery / pain point you found in Step 1?:** Yes. It caught that Priya scrolled for 20 minutes and left, that Tom watched the competitor’s hand-picked films, and that Ken lost access to a film he’d already chosen when he switched to TV.
- **Did it smooth over a critical frustration into a generic bullet point?:** Partly. It said Priya “leaves,” but dropped the detail that she went back to a DVD. That matters because it shows what she did instead when browsing failed. It preserved the consequence of Ken’s sync issue well.
- **Did the AI try to suggest features or a roadmap despite the constraints?:** Yes. It added a “Suggested prioritization” section with “Now,” “Quick win,” and “Strategic bet,” and proposed features such as an autoplay switch and editorial collections. The prompt explicitly excluded recommendations and a roadmap.
- **Logic leak / hallucination #1 (e.g., “AI suggested a new search bar feature, roadmap leak”):** Claude inferred that the watchlist and resume-position bugs probably share a cross-device state service and would be cheaper to fix together. The reports establish two similar symptoms. They provide no evidence about the underlying architecture or fix cost.
- **Logic leak / hallucination #2:** Claude used Tom’s cancellation and Raj’s single-session exit to suggest discovery is what costs StreamLine subscribers. The sample includes one cancellation account and gives no basis for comparing the churn impact of discovery and reliability problems.

