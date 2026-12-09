# Audience panel: a simulated room, grounded in real comments

Load at: step 10 (panel round 1, on concepts: choose and fix), step 12 (panel round 2, on the script and hooks: rewrite, max 2 rounds), and on request at the director's cut (step 23). Verbatims come from `audience-mind.md` §2 and `pulse.md`; hooks from `hook-engine.md`; risk checklists from `checklists.md` and `india-insight.md` (risk map).

**What the panel is for: ranking options and finding problems. Never virality, CTR, hook rate or a star score.** It is a structured critique with voices, not audience research, and is never presented to a client as research (NN/g: synthetic users are for hypotheses, "not a substitute") **(source)**.

## 1. What the evidence allows

| Finding | Tag |
|---|---|
| LLMs reproduce aggregate, directional patterns but are weak on individuals, variance and subgroups (Argyle et al. 2023; individual-level correlations ~0.2 in a digital-twin megastudy, preprint) | (source) |
| Relative ranking transfers best: free-text reactions mapped to a scale recovered the ranking of 57 concept surveys (PyMC Labs × Colgate, preprint) | (source) |
| Failure modes: over-positivity and sycophancy, compressed variance, caricature, WEIRD defaults that worsen with cultural distance from the US (r = −.70, "Which Humans?") | (source) |
| Humour agreement with people is near noise: best Spearman ρ ≈ 0.27; models weight novelty, humans weight empathy | (source) |
| Stated preference diverged from field results for LLM-personalised ads on Meta (ICWSM) | (source) |
| Commercial predictors (System1, Kantar LINK AI) are trained on millions of real responses; a prompted persona panel cannot borrow their accuracy claims | (vendor) |
| No published validation of LLM panels on Indian audiences, by region, language or caste | (source: evidence gap) |

**Say so in every verdict:** humour reads and Indian regional / vernacular validity are weak; those seats are risk detectors, not audience simulators.

## 2. Seats (6–8)

Build each seat like the person file (`audience-mind.md`): a name, a city, a household, a phone and a data plan, a category habit, one specific recent memory, and **10–30 real verbatims** pasted in their own language mix (reviews, YouTube and Instagram comments on the brand's and rivals' ads, Reddit, Quora). No demographic-label prompts (Lutz et al. 2025) **(source)**.

| Seat | Spread rule |
|---|---|
| 1–4 | Spread across **tier** (metro and Tier 2/3), **language** (at least two languages or registers), **age** (Gen Z to 50+) and **gender**; no two seats from the same region; never a default North-India seat |
| Rejecter | A category non-user |
| Rival loyalist | A loyal user of the main rival (from the rival map), grounded in that rival's fans' comments and reviews; asks "why would I switch?" and flags any jab that reads as denigration |
| Harsh scroller | Paid to find the reason not to watch; base rate: most ads are skipped |
| Cultural / ASCI reviewer | Religion, caste, regional pride, gender portrayal, colourism, claims and ASCI/AI-label rules; a checklist-driven critic |

Mark regional, vernacular, older, rural and minority seats **low-confidence**.

**Expert lenses, separately.** After the seats, run three lenses in a fresh context, scored on the skill's 1–10 scale, diagnosing and never prescribing (Pixar Braintrust: candour, no authority, the director decides) **(company claim)**: **ECD** (idea, craft, freshness against `been-done-bank.md`) · **CMO** (strategy, brand linkage, business problem, risk) · **Platform lead** (first 2 s, sound-off, 9:16, skip point). LLM judges agree only moderately with human experts on creative work **(source)**; treat the lenses as checklists with a voice.

## 3. Method

1. **Fresh context.** Run the panel apart from the writing context. The model that wrote the script will like it.
2. **Blind, comparative stimulus.** Show 3–4 options in random order: the recommended idea, the alternates, and one **category-typical control** (a stock execution or a real competitor ad described neutrally). Never say "our ad".
3. **Independent answers.** Each seat answers alone, without seeing other seats or the rationale; a second sample per seat where possible. Discussion only after independent answers.
4. **Behaviour questions, in this order**, free text first:
   1. In the first 2 seconds, would you keep watching or swipe? Why?
   2. What do you think this is an ad for? (unprompted brand attribution)
   3. At the peak, which brand was it? (if a seat names a rival or "any brand", the peak fails the swap test)
   4. What did you feel, and when? (the second, and the feeling in their own words)
   5. Does this happen in real life? Who do you know who does this?
   6. Have you seen anything like this? Would you tell someone about it tomorrow, and how would you describe it? (described by its leap = surprise; by its plot or "a nice family ad" = not)
   7. Tomorrow, what would you remember?
   8. Would you send this to anyone? Who, and what would you type?
   9. Anything confusing, cringe or offensive?
   10. Forced ranking of all options.

   **Felt and real fail:** if most seats (more than half) answer question 4 with "clever", "weird", "interesting" or nothing, or question 5 with "no" or "not real", the option fails, whatever its rank, and goes back to step 9 from a real moment (`feeling-engine.md` §5, `audience-mind.md` §6).

   For hooks, show frame 1 muted and uncaptioned first ("would you stop?"), then with sound.
5. **Each seat names at least one weakness** in every option.
6. **Report spread.** Show how seats split, not only the winner. **Unanimous praise is a red flag**: rerun with the harsh scroller first and a sharper control, and say it happened.

## 4. Round 1: after concepts (step 10)

Stimulus: each of the top 3 routes as its concept line + frame 1 + a 3-line story, plus the control. Seats that call a route "seen it" or describe it only by plot lower its A1 surprise score. Use: **choose** the idea to recommend (rank + objections + the felt and real answers, then the CD decides; the panel has no vote) and **fix** what seats found (brand misattributed, a cringe read, confusion, a cultural risk). A fix that changes the mechanism sends the idea back through the step 9 tests. Then GATE A.

## 5. Round 2: after the script and hooks (step 12)

Stimulus: 10–15 hooks (blind, with a category-typical hook as control) and the script read as a timed description. Use: **pick the top 3 hooks** (`hook-engine.md` §7), find where attention drops, check the payoff answers the hook, check brand attribution and the cringe and offence reads. **Rewrite, then re-run: maximum 2 rounds.** If problems remain after round 2, list them as open risks; do not keep polishing on simulated feedback.

## 6. Verdict (default output, ≤6 lines)

```
PANEL (simulated, 8 seats + 3 lenses; ranking and problem-finding only)
R1 concepts  rank: A 5/8 first · B 2/8 · control 1/8 · spread: [who split and why]
Felt / real  felt: 6/8 (smile at 0:09, lump at 0:21) · real: 7/8 · "clever"/"weird"/"not real": 1/8 · never seen it / would tell: 5/8
R2 hooks     top 3: H4, H1, H9 · silent-frame test ✓ · brand named unprompted: 6/8 · brand at the peak: 7/8 · drop point: 0:0x
Fixed        [objection → change], [objection → change]
Open         [unfixed risk]
Confidence   low on humour and on [regional / vernacular seats]; not a forecast of views, CTR or sales
```

The `Other gates` line carries one panel entry: `Panel: R1 rank n/N, felt n/N, real n/N, R2 done in r rounds, open risks k` (`checklists.md`).

## 7. Calibration (when time allows)

Run 5–10 ads with known outcomes (Effie or Cannes winners against known flops in the category) blind through the same panel. If it cannot separate winners from flops, say so in the verdict and give it less weight (Kantar: never validate on a handful of ads) **(vendor)**.
