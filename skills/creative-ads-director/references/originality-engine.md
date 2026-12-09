# Originality engine: how step 9 generates ideas that are new, not just new to us

Load at: step 9, before any territory or raw thought. Read `been-done-bank.md` and `idea-ledger.md` first (stage E0). Tests, scoring and the output block stay in `creative-director.md` §3.6–3.8 and §5; the gate is O1–O8 in `checklists.md`.

Source: `research_notes/Original AI ad concepts and style/originality_methods.md`. Every method below is backed there; nothing here comes from elsewhere. Tags are the five output tags (`SKILL.md`): **(source)** a study or primary record · **(verify)** preprint, secondary summary or single source not read in full · **(synthesis)** practitioner opinion or our inference. No study tests these methods on advertising concepts; all the evidence is from product ideas, stories or research ideas, so treat the transfer itself as **(synthesis)**.

## Why the engine exists

| Finding | What it means for step 9 | Tag |
|---|---|---|
| GPT-4 story ideas made each story better but made the stories more similar to each other (Doshi & Hauser, *Science Advances* 2024) | Each idea can look good while the portfolio converges. The engine targets the pool, not the single idea | (source) |
| Unprompted GPT-4 idea pools were more similar than human pools (cosine 0.255–0.432 vs ≈0.243); "think like Steve Jobs" barely helped (Meincke, Mollick & Terwiesch 2024) | "Be creative" and genius framing don't work; structure does | (source); GPT-4-specific, cosine not human-validated |
| LLMs converge two ways: across runs (poor partitioning: they start from the same place) and within a run (fixation: early ideas pull later ones). Personas fix the first, chain-of-thought the second, together best (Deng, Brucks & Toubia 2026) | Run both: personas (E3) and a bolder-and-different pass (E5) | (verify): preprint, one domain, simulated participants |
| Temperature 1.5 moved unique combinations only 89→97; 2.0 garbled output (Deng et al.) | Don't rely on temperature | (verify) |
| Of 4,000 generated ideas per topic, ~200 were non-duplicates and new unique ideas plateaued (Si, Yang & Hashimoto 2024) | Volume alone saturates; filter by mechanism (E7) | (verify) |
| Generating one idea per independent session sharply cut diversity (independent product-ideation study) | Generate lists in one context, never one idea per call | (verify): search summary |
| A survey argues CoT's popularity itself homogenises model outputs (arXiv 2508.01491) | The bolder pass is a tool, not a guarantee; the been-done search (E9) is the check | (verify) |

## E0 Read before generating

1. `been-done-bank.md`: the brand's category section, Cross-category structures, Reels formats and AI-ad tropes.
2. `idea-ledger.md`: every row. Write down (a) every mechanic and world already used, (b) the device families and settings of the last 3 rows.
3. From the dossier: the brand's last 3 ads and competitors' recent ads. From `case-library.md` and `success-patterns.md`: this skill's own cases in the same category.

Everything collected here goes onto the negative list in E2.

## E1 Seeds: 5–8 real moments

Write 5–8 one-line **moments** drawn from the person file, the dossier, the geography lock and the pulse note: what actually happens in homes, streets and offices, with a person, a place, an hour, a behaviour and a phrase people actually say. "A Lucknow auto driver keeps his phone in a plastic sleeve tied to the mirror." Not a theme, not a benefit, not a mechanism. Then ask of each: **what is the brand's role in this moment?** Pick the feeling first (`feeling-engine.md` §1).

**Freshness comes from a moment nobody has shown, or a true detail nobody noticed, not from a magical device.** An impossible rule, object or world is a rare option (`house-style.md` H1), never the default way to be new.

- Most good ideas come from real life, not from category ads (Piyush Pandey) **(synthesis)**.
- Human-led direction protects the diversity of the pool (inference from Doshi & Hauser) **(synthesis)**.
- Concrete markers stop the drift into generic metaphor (carried over from the previous anti-sameness rules) **(synthesis)**.
- Prepare properly first: in the incubation meta-analysis, a longer preparation period gave a bigger benefit (Sio & Ormerod 2009, 117 studies, mean d ≈ 0.29) **(source)**.

## Three passes, then cross-pollinate (step 9)

Generate in **three independent passes**, each with its own seeds and its own levers from `ambition-engine.md`, so the pool doesn't start from one place:

| Pass | Seeds | Levers to favour |
|---|---|---|
| 1 Real moments | E1 moments from the person file and pulse | Perspective, time, structure and format |
| 2 Reframes of the category truth | The category's bad thing, cliché or complaint (been-done bank, 2–3 star reviews) | Reframe, exaggeration, bold act |
| 3 Rival-map white space | The unowned CEP and the rivals' blind spots (`positioning.md` §6a) | Scale, collision, bold act |

Run E2–E6 inside each pass. Then **cross-pollinate**: take the top 3 from each pass and combine (pass 1's moment told through pass 2's reframe or pass 3's scale). The raw pool is **at least 60 titles** across the passes. Then the ambition engine's braver pass and A1, then E7 onwards.

## E2 Write the obvious first, then ban it (serial order)

Before any real generation, write the **10 ideas every agency would write for this brief**, plus every stock situation, line and visual from the `been-done-bank.md` sections read in E0, plus the E0 ledger and brand list. This is the **negative list**. No later idea may match an item on it by mechanism.

- Later ideas are reliably more original than early ones, because people suppress the obvious, high-frequency answers (Beaty & Silvia 2012, the serial order effect) **(source)**. It is robust at group level but unstable for individuals, and one study found more ideas meant lower originality per idea **(verify)**.
- "Kill your first ten" has no named originator; the serial order effect is its closest evidence **(synthesis)**.
- No study tests "list the obvious, then exclude it" as a standalone prompt; its support is indirect (serial order plus Verbalized Sampling) **(synthesis)**.

Keep going after the list is written. The first good-looking idea is usually still on the obvious side of the curve.

## E3 Personas: 6–10 ordinary Indians, sampled at random

Sample 6–10 **ordinary** personas, each as occupation + city + age. Make the choice random, not curated: list 10 occupations, 10 cities (the locked geography plus others at different tiers) and 10 ages, then pair them by a fixed rule (e.g. row n with row n+3 and n+7), so you don't hand-pick "interesting" people. Include the target buyer's world and at least two people outside it.

Examples of the register: a 52-year-old electrician in Jalandhar · a 19-year-old ITI student in Nashik · a 34-year-old night-shift nurse in Kochi · a 61-year-old retired bank clerk in Patna · a 27-year-old pharmacy counter clerk in Guwahati. Never "a Cannes-winning CD", "a genius copywriter" or "a visionary founder".

Each persona, seeded with a different E1 moment, writes **3–5 short idea titles** (≤10 words: real moment + true detail + what the brand does). Rotate a different device family from `creative-devices.md` per persona so the batches don't share a lens. Target at least 60 titles across the three passes, in one context.

- Ordinary personas sampled from a large persona bank matched humans on unique category combinations (208 vs 208); creative-entrepreneur personas reached 164 and the default LLM 89 (Deng, Brucks & Toubia) **(verify)**.
- Ordinary personas plus chain-of-thought reached 240 vs a human baseline of 196 in the second study; a third-party summary gives a different figure, so the exact gain is uncertain **(verify)**.
- Personas raise first-idea diversity but *increase* fixation within a run, which is why E5 follows **(verify)**.

## E4 Keep going past the obvious

Scan the 30–60 titles against the negative list. Delete every match. Then run a **second round** per persona: "three more, none like anything above". The serial order effect says originality rises in later responses (E2) **(source)**; don't stop at the first round.

## E5 The bolder-and-more-different pass

Take the surviving titles and rewrite each one: **"make this bolder, and more different from every other title on the list."** Bolder means **truer and more specific** (a moment nobody has shown, a detail nobody noticed, a feeling sharper), not stranger or more magical. Keep titles short; expand only after this pass. Chain-of-thought of this kind (many short ideas, then bold and different) produced the most diverse pool of 35 prompts tested on GPT-4 (Meincke, Mollick & Terwiesch 2024) **(source)**; an independent study found a large gain on GPT-4 and a smaller one on GPT-4o **(verify)**.

## E6 Verbalized sampling: ask for the likelihood, keep the unlikely

For each territory or persona batch, ask for **5 candidates, each with its estimated likelihood** ("how likely is it that another agency or AI would write this for this brief, 0–100%"). Keep the low-likelihood candidates in the pool, drop the high ones unless they survive E9 with a changed mechanism. Cut-offs are judgement **(synthesis)**: keep under ~10%, look hard at 10–30%, drop above 30%.

Verbalized Sampling attributes mode collapse to typicality bias in human preference data and reports 1.6–2.1× diversity in creative writing with quality broadly kept (Zhang et al., ICML 2026; the authors' own results) **(source)**.

## E7 De-duplicate by mechanism, not wording

Reduce every surviving title to one mechanism line: **"[who] does [what], revealing [truth]"**, plus a tag `device family × insight × world`. Two titles with the same tag are one idea, whatever their words; keep the stranger. Then check each tag against the ledger and the negative list again.

Embedding similarity above ~0.8 was the duplicate threshold in Si et al.; Deng et al. used categorical tags **(verify)**. Expect saturation: if new titles keep collapsing into old tags, change the seed or persona, don't just generate more **(synthesis)**.

## E8 Moderate constraints: the inverted U

Hold a **small fixed set of hard constraints** while generating: the format (9:16; length chosen by the idea), one device per idea, the negative list, the ledger rule, and the house-style method (`house-style.md`). Don't add a dozen more mid-run, and don't drop to none. Too few or too many constraints both hurt creativity (Acar, Tarakci & van Knippenberg 2019, an integrative review proposing an inverted U) **(source)**. The exact number is not given by the research **(synthesis)**.

## E9 The "been done?" search (every finalist)

Shortlist 5–8 titles as "shallow holes" (headlines, not yet developed), and promote one idea that would normally sit at the back of the deck (Rethink; Mischief) **(synthesis)**. Then, for each finalist:

1. Write its mechanism line (E7).
2. Search 3–5 paraphrases of the **mechanism**, not the headline, in **English and the local language** (Hindi or Hinglish, or the region's language in its own script and in romanised form). Search the web, YouTube, Instagram and ad archives (Ads of the World, afaqs, Campaign India, exchange4media). Example: "ad guests say kuch nahi chahiye cold drink" / "मेहमान कुछ नहीं चाहिए विज्ञापन".
3. Also search, by mechanism: **the brand's own past ads** (dossier), **the rival map's ads** (`brand-research.md` §1a) and **famous category ads** (`case-library.md`, `been-done-bank.md`, award lists). Any remake, homage, sequel, parody of a specific ad, or "our version of X" fails O1. Borrowing a general device family (exaggeration, reversal) is allowed; borrowing a specific ad's situation, mechanic or world is not.
3a. Run the same search against `idea-ledger.md` at the mechanic level ("[who] does [what], revealing [truth]"); a reskin of any row fails O2 (self-similarity: agencies reusing their own concepts is a documented failure, Joe La Pompe's self-plagiarism catalogue) **(source)**.
4. Apply the **match test** (Joe La Pompe, who has catalogued lookalike ads for ~25 years) **(synthesis)**:

| What matches | Reading | Action |
|---|---|---|
| Device only (e.g. both use reversal) | Coincidence, "similar thinking" | Keep; change the execution so it doesn't echo the other ad |
| Idea + situation | Twin concept | Change the situation or the mechanism, then search again |
| Idea + situation + framing + dialogue | Copy | Kill it |
| Matches a stock item in `been-done-bank.md` | Been done | Kill it, or rebuild on a different mechanism |
| Another brand's logo fits the end frame | Been done (bank test) | Rebuild until only this brand fits |

La Pompe thinks about 80% of the lookalikes on his site are coincidence, and argues agencies should search before launch; a small "inspired by" credit protects nothing **(synthesis)**. No public source documents an industry-standard prior-art check, so this step is our own gate **(synthesis)**.

5. Write the **`Freshness:` line** for the idea (format below). A finalist without one is not shown.

## E10 Ledger check

Before anything is shown: no mechanic or world from any ledger row; no device family and no setting from the last 3 rows. If the best idea breaks this, it goes back to E5 with that ban added. After GATE A, append (`idea-ledger.md`).

## E11 Originality only counts when it is also right

An original idea that is off-brief or undeveloped doesn't count. A meta-analysis of ad creativity found robust positive effects, with **both originality and appropriateness** mattering (Rosengren et al. 2020) **(source)**. Across 437 campaigns, originality was in the most effective combinations only together with elaboration and synthesis (Reinartz & Saffert, HBR 2013, read second-hand) **(verify)**. So the recommended idea must also pass T1 (truth), T3 (only this brand) and be developed: one-glance image, retell sentence, platform (`creative-director.md` §3.6–3.8).

**Cleverness penalty.** If an idea needs a rule explained (in the concept line, by a VO or super, or before the viewer can feel anything), score it down (`creative-director.md` §3.8). Models weight novelty and people weight empathy (`audience-panel.md` §1) **(source)**, so our own taste drifts to clever; correct for it.

Step back before choosing: once the shortlist exists, work on something else (the dossier gaps, the script header), then re-read the shortlist cold and combine. Incubation with a low-demand break helps divergent tasks most (Sio & Ormerod 2009) **(source)**; doing this as an AI pass is our adaptation **(synthesis)**.

## Rules that stay from the previous anti-sameness list

| Rule | Where it now lives |
|---|---|
| Ban the Indian ad-film stock situations (guests, relatives, mom's cooking, homecoming, wedding chaos, society neighbours, office standoffs, street cricket, monsoon chai, the brand's famous voice repeated) | `been-done-bank.md`; checked by O3 |
| Make one fresh leap: a real moment no category ad has shown, a true detail nobody noticed, or a new mechanic inside real life. An impossible rule is optional and rare (H1), never required. A stock moment shot well is craft, not an idea | Here; checked by O4 |
| "Been done?" search in English and the local language, with a `Freshness:` line | E9; checked by O1 |
| Sniff test: "Would 10 agencies write this?" / "Is this AI?" | E6 likelihood; O7 |
| Combine two devices when one feels familiar (torture test + mascot; absence + topical) | E5 |

## The `Freshness:` line

Shown under every idea in the step 9 block, one line:

```
Freshness: searched "[mechanism paraphrase]" · "[..]" (en), "[..]" (hi/regional) — nearest: [ad, year | none] → [coincidence, changed X | clear] · ledger: clear (last 3 banned: [families] / [settings]) · bank: no stock situation · pool: [n] titles → [n] mechanisms → [n] shortlisted
```

## The `Novelty:` line

Shown under every idea, alternates included; missing or vague = the idea is not shown (hard gate):

```
Novelty: nearest existing ad: [brand, title, year | none found] · nearest ledger idea: [brand, title] · different because: [who] does [what], revealing [truth] vs theirs [who] does [what], revealing [truth]
```

## Failure signs

| Sign | Fix |
|---|---|
| Most titles share one world (all homes, all offices) | Re-sample personas; add the world to the negative list |
| The bolder pass only adds spectacle or magic | Bold means a truer, more specific moment, not a stranger mechanism or bigger VFX; check H1 and H7 (`house-style.md`) |
| Most titles are magic devices (rules, objects, worlds that can't exist) | Re-seed from E1 moments; check the ledger magic cap (`idea-ledger.md` rule 3a) |
| You'd explain the idea, not retell it | Cleverness penalty; F2 felt test (`feeling-engine.md`) |
| The best idea scores high on likelihood | It's the obvious answer in disguise; push it through E5 again |
| The search found nothing because it searched the headline | Search the mechanism, in both languages |
| An original idea that no one would retell | Fails E11; develop or drop |
