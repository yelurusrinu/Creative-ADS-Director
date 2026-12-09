# What matters most: a ranked factor model for ad success

Load at: the start of every job (director's priority order), step 4 (positioning: what the ad can and cannot move), step 8 (the idea: success gate and all-directions stress test), step 12 (director's vision), step 20 (director's cut), teardown mode, and whenever a client asks "what will make this work?".

**Evidence grades** (from the research notes): **A** = large multi-campaign econometric or sales-linked dataset · **B** = large observational dataset from a vendor selling a related tool · **C** = platform self-report or single case · **O** = opinion or framework. Convert to the five output tags with the legend in `SKILL.md`. Almost every headline number comes from a party with a commercial interest (TV bodies, pre-testing vendors, platforms): all are **(vendor)**. The *direction* holds across rival vendors (NCS, System1, Kantar, Thinkbox); treat the *magnitudes* as ±.

**Do not add or compare these numbers directly.** They measure different things: share of sales lift (NCS), share of explained variance (System1 × Ebiquity), maximum ROI multiplier (Thinkbox/Dyson), profit ratio (Kantar).

## 1. How much does creative matter?

| Study | Finding | Grade |
|---|---|---|
| Nielsen Catalina Solutions 2017 (~500 US CPG campaigns) | Creative 47% of sales lift (+2% context, often reported together as 49%); reach 22%, targeting 9%, recency 5%, brand 15%. Creative's share on digital: 56% | A (vendor) |
| NCSolutions 2023 update (~450 CPG campaigns) | Creative 49%, brand 21% (up from 15%), reach 14% (down from 22%), targeting 11%, recency 5% | A (vendor) |
| System1 × Ebiquity "Four New Habits" (30 Nov 2026; 320 UK campaigns, £653m media, model R² 86.2%) | Creative = **70% of explained variance**: emotional response (Star Rating) 49%, early branding ("Fast Fluency") 21%; brand/media/category context 30%. Modelled top creative beat bottom by ~+29% on the same spend. Observational, no out-of-sample test | A/B (vendor) |
| Thinkbox / Paul Dyson (~7,000 UK campaigns, 2023 update) | Maximum ROI multipliers: **brand size ×20**, **creative quality ×12** (the biggest lever inside one brand), budget setting ~×5 | A (vendor) |
| Kantar × WARC 2023 (~450 ads) | Most creative-and-effective ads earn >4× the profit of weaker ones; long-term brand response (meaningful, different, salient) predicts ROMI best | B (vendor) |
| Ebiquity/Thinkbox "Profit Ability 2" (UK, 2024; £1.8bn, 141 brands) | Profit ROI £1.87 short-term, £4.11 with long-term effects: more than half of profit arrives after the short term | A (vendor) |
| Advertising Council Australia (2026) | Marketing typically explains 5–25% of business outcomes; price, distribution, product and market do the rest | O |
| Meta "creative = 56% of auction outcomes" | No primary Meta document found; test with your own incrementality | C **(verify)** |

**Reading:** creative is the biggest factor the ad team controls. Brand size, loyalty, price and distribution are bigger overall but sit outside the ad. Tell the client which is which.

## 2. Ranked factor model

| Rank | Factor | Best evidence | Grade | What the director does |
|---|---|---|---|---|
| 0 | Brand size, loyalty, price, distribution (context, not a lever) | Brand size ×20; brand 15–21% of ad-driven sales | A | Note them in the positioning block; don't promise what the ad can't move |
| 1 | **Positive emotional response** | 49% of explained variance; each point of viewers feeling **happiness ≈ +3.5%** effectiveness; **disgust ≈ −10.8%** per point, anger ≈ −5.3%; ads in the top 10% for disgust were 23% less effective | A/B | One positive feeling, designed to peak; no disgust or anger beats |
| 1a | Surprise only if it resolves | Surprise alone ≈ no relationship (R² 0.005); surprise that resolves into happiness ≈ +19%; surprise in the last 3 s almost never resolves positively | A/B | Put the twist where there is time to land the warmth after it |
| 2 | **Early, fluent branding with owned assets** | Fast Fluency 21% of explained variance; top vs bottom decile ≈ +14%; branding only at the end ("Final Fluency") not significant. ~16% of ads are both remembered and correctly branded (Sharp 2010) | A/B | Owned asset by 1.5–2 s; brand present in the peak moment |
| 3 | Reach and share of voice | Reach 14–22% of sales lift; ESOV ≈ +0.5–0.7 share points per year per 10 points of excess share of voice (IPA) | A | Precondition, not a substitute: a strong ad at negative ESOV still shrinks. Flag media weight to the client |
| 3a | Creative × ESOV | A 2-star ad ≈ 0.5 share points per 10 ESOV points; a 5-star ad ≈ 3 points | A/B | Strong creative multiplies the media budget |
| 4 | **Consistency: characters, fluent devices, long-running platforms** | Memorable characters ≈ +30% chance of profit (method not retrieved); Super Bowl 2025 brand characters 3.7 stars vs 2.8 for celebrity ads; wear-in: each star gained on second viewing ≈ +1.91% (early research) | B | Design a device the brand can run for years |
| 5 | Brand vs activation balance | IPA default "just over 60%" brand / "a little under 40%" activation; ranges ~44–80% brand by category, purchase type and life stage; integrated brand + performance up to +90% ROI (Analytic Partners/Google) | A/B | Even performance cuts carry a brand-building moment |
| 6 | Channel and budget level | Budget ×5; full ROI by channel ~£3.5–5.6+ (UK) | A | Out of the director's hands; note it |
| 7 | Platform executional hygiene | Google ABCD: up to +30% short-term sales likelihood, +17% long-term brand contribution; CreativeX: +10% quality score ≈ −2% CPM, +2% recall on Meta | B/C | Hook, sound-on brand mention, captions, safe zones: necessary, small |
| 8 | Targeting precision and recency | 9–11% and 5% of sales lift (NCS) | A | Don't trade creative effort for more targeting variants |

## 3. Overrated, context-dependent, and AI-specific

**Overrated** (less than commonly assumed):
- Precise targeting and recency (5–11% each).
- Shock or surprise for its own sake; disgust and anger actively cost effect.
- Borrowed celebrities and licensed music versus owned assets (Ipsos "branded attention": owned characters and sonic cues outperform borrowed cultural assets; directional, no effect sizes) **(vendor)**. Super Bowl LX (2026): 61% of ads used celebrities, 7 of System1's top 10 had none ("Star power is a shortcut, not a strategy") **(vendor)**.
- Branding only at the end.
- Short-term ROI as the only metric: more than half of profit is long-term.

**Context-dependent:**
- Brand/activation split (category, purchase type, life stage).
- Channel ROI (sector spreads of 2–3×: UK automotive £4.65 vs financial services £1.95).
- Creative vs media share (higher for digital).
- Localisation: no quantified uplift found. Treat it as a moderator of emotion and fluency, and test locally on the same measures **(synthesis)**. Cultural-value adaptation is "effective, but not dependable" (see `geography.md`).

**Humour:** Kantar data cited by DMEXCO: funny ads score up to 46 percentile points higher on future brand demand, yet humour use has fallen ~20% in 20 years **(vendor)**. Confusing ads kill effectiveness (Kantar via Marketing Week). Humour most likely works as a route to happiness, the strongest positive coefficient **(synthesis)**.

**AI ads:** AI-messaging Super Bowl LX ads averaged 2.1 stars vs 2.7 overall (System1) **(vendor)**. Kantar: seamless GenAI ads can reach the top tier for branded cut-through; distracting or unnatural visuals do worse; branding is weaker when AI use is obvious **(vendor)**. Detail and audience data: `pulse.md`, `ai-realism.md`.

**No reliable effect sizes found** for ad length, faces, story structure, humour as a separate variable or sound-on. Don't quote numbers for them.

## 4. Director's priority order

Spend effort in this order on every ad. When time or budget runs short, protect the top of the list and cut from the bottom. This order is **(synthesis)** of the evidence above, not a validated model.

1. **One positive feeling that peaks and resolves.** Warmth, joy, relief or laughter that ends in happiness. No disgust, no anger, no twist in the last 3 s without room to land. *(Largest single creative weight.)*
2. **Brand early, through an owned asset.** A distinctive asset by 1.5–2 s, the name spoken mid-ad, the brand inside the peak. *(Second-largest weight; end-only branding doesn't count.)*
3. **The product is the hinge.** Delete the brand and the turn collapses (swap test). This ties the emotion to the brand instead of to the story.
4. **A device that can run for years.** A character, ritual or scenario the client owns, so each ad compounds fluency. Prefer it to a borrowed celebrity; if a star is used, they serve or subvert the device.
5. **Specific, local truth.** The right region, register, hour and cue (`geography.md`, `markets.md`): it moderates how strongly the emotion and branding land.
6. **A reason to send.** Who would forward it, to whom, with what message (`pulse.md`).
7. **Platform hygiene.** Hook, captions, safe zones, sound-on brand cue (`reels-attention.md`). Necessary, small.
8. **Variants last.** Extra hooks, targeting cuts and language versions only after 1–7 hold.

**Always tell the client** what the ad cannot fix: share of voice, price, distribution and product. Creative multiplies media weight; it does not replace it.
