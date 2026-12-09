# Simulated Audience Panels (Synthetic Respondents) for Ad Pre-Testing

Scope: how far LLM-simulated audiences can be trusted to pre-test ad concepts, hooks and scripts, and how to design a 6–8 persona panel honestly, with attention to Indian audiences. Research date: Dec 2026. Vendor claims are marked **[VENDOR CLAIM]**. Several academic items are preprints (arXiv); this is noted where relevant. Some figures below come from search-result excerpts, not full-text reads; these are marked *(excerpt)*.

---

## 1. Evidence: what 2023–2026 research shows about LLM simulation of survey and consumer responses

### Takeaway
LLMs reproduce **aggregate, directional patterns** of human answers reasonably well, especially for mainstream (US/WEIRD) populations and familiar product categories. They are much weaker at **individual-level prediction, variance, subgroups and point estimates**. The best "accuracy" results come from systems either grounded in rich data about real people (interviews, past surveys) or trained on millions of real human responses. None of these is a plain LLM role-playing a persona. Independent evidence specific to ads is thin; most ad-testing accuracy numbers are vendor-reported.

### Cited Findings

**Foundational academic work**
- Argyle et al., "Out of One, Many: Using Language Models to Simulate Human Samples" (Political Analysis 31(3), 2023, pp. 337–351). The paper introduces "silicon sampling": GPT-3 is conditioned on thousands of real sociodemographic backstories from US surveys. It defines "algorithmic fidelity" as how well a model reproduces the relationships between ideas, attitudes and sociocultural contexts within human groups. The authors argue that the model's bias is "fine-grained and demographically correlated", which they say makes it usable for simulating subgroups. Important limit: the test population was US respondents only. — [Cambridge / Political Analysis](https://www.cambridge.org/core/product/035D7C8A55B237942FB6DBAD7CAA4E49); [arXiv 2209.06899](https://arxiv.org/abs/2209.06899)
- Brand, Israeli & Ngwe, "Using LLMs/GPT for Market Research" (HBS Working Paper 23-062; first posted Mar 2023, revised Apr 2026):
  - GPT's responses follow economic theory: it is price-sensitive, and higher income goes with higher price tolerance.
  - Its willingness-to-pay (WTP) estimates are "sometimes comparable to estimates from human studies, but are often inaccurate and in some cases wrong-signed."
  - Example: fluoride in toothpaste was valued at $3.27 by humans, and one GPT estimate was $3.40.
  - Fine-tuning on prior survey data from a similar context improved results most reliably.
  - The authors conclude that LLMs supplement human research rather than replace it.
  - The original methods used GPT-3.5 Turbo. — [HBS Working Knowledge](https://hbswk.hbs.edu/item/can-ai-predict-whether-shoppers-would-pick-crest-over-colgate); [SSRN 4395751](https://papers.ssrn.com/abstract=4395751); [Microsoft Research slides](https://www.microsoft.com/en-us/research/wp-content/uploads/2024/05/AIsraeli_GPT_May2024_AICE_final.pdf)
- Park et al., "Generative Agent Simulations of 1,000 People" (Stanford, arXiv Nov 2024, preprint). Agents were built from 2-hour qualitative interviews with 1,052 real people. The agents matched participants' General Social Survey answers at **85% of the rate at which people matched their own answers two weeks later**. This is a normalized figure, not raw accuracy. The agents also performed comparably on personality traits and experimental outcomes, and showed less demographic bias than demographic-only agents. — [arXiv 2411.10109](https://arxiv.org/abs/2411.10109); [Stanford HAI](https://hai.stanford.edu/news/ai-agents-simulate-1052-individuals-personalities-impressive-accuracy)
- Maier et al. (PyMC Labs + Colgate-Palmolive), "LLMs Reproduce Human Purchase Intent via Semantic Similarity Elicitation of Likert Ratings" (arXiv 2510.08338, Oct 2025):
  - Asking LLMs directly for numeric Likert ratings gives unrealistic distributions.
  - Their method has the model write a free-text reaction, then maps it to a 5-point scale by embedding similarity to reference statements (SSR).
  - Across 57 personal-care concept surveys (9,300 human responses), SSR reached about **90% of human test-retest reliability**, with KS distribution similarity above 0.85, and recovered the **relative ranking** of concepts.
  - Press coverage notes the results are sensitive to the wording of the reference statements, and the paper does not claim to predict individual choices. — [arXiv 2510.08338](https://arxiv.org/html/2510.08338v2); [VentureBeat](https://venturebeat.com/ai/this-new-ai-technique-creates-digital-twin-consumers-and-it-could-kill-the)

**Validation studies (mostly 2025–26 preprints)**
- Boelaert et al. (2025) describe a "machine bias": strong directional bias plus low within-topic variance, where the direction of the bias **varies unpredictably across topics**. *(excerpt, cited in)* — [arXiv 2509.09871](https://arxiv.org/html/2509.09871v1)
- In a megastudy of digital twins, **individual-level correlations averaged about 0.2**, and the twins showed reduced variance compared with humans. *(excerpt)* — [arXiv 2611.27449 "Answering the persona, not the person"](https://arxiv.org/pdf/2611.27449)
- Typical validation compares aggregate per-item marginal distributions. That finds strong correspondence, which is then cited to support stronger claims than it justifies. The paper proposes use-dependent, multi-dimensional validation instead. *(excerpt)* — [arXiv 2611.00256](https://arxiv.org/pdf/2611.00256)
- A Chilean public-opinion proof of concept (GPT-4o, Llama 4) approximated a probability sample in aggregate, but with **substantial item-level heterogeneity**. — [arXiv 2509.09871](https://arxiv.org/pdf/2509.09871)
- A psychometric audit titled "Plausible but Not Valid" argues that synthetic responses can look realistic without being valid measurements. — [arXiv 2608.14606](https://arxiv.org/pdf/2608.14606)
- A cybersecurity "surrogate experts" study found reduced variance, central-tendency bias and homogenised opinions. *(excerpt)* — [arXiv 2608.16893](https://arxiv.org/pdf/2608.16893)
- A small amount of real human data can be used to "rectify" synthetic estimates. Under a fixed budget, putting most responses into rectification gave the best bias–variance trade-off (ACL 2026). *(excerpt)* — [ACL 2026 long.498](https://aclanthology.org/2026.acl-long.498.pdf); see also [arXiv 2510.11408](https://arxiv.org/html/2510.11408v2)

**Industry tests and vendor claims**
- **[VENDOR CLAIM] System1 "Test Your Ad Screen"** is an AI tool that System1 says is trained on about 18M human emotional responses and is meant to complement human testing, not replace it.
  - In a System1 employee's test of 10 ads that already had human scores, it matched the human Fluency rating in 10/10 and the Star Rating in 9/10. It declined to rate the 10th.
  - It was weaker on mid-table ads and on ads involving new technology.
  - This is the company's own evaluation. — [The Drum (Tindall, System1)](https://www.thedrum.com/opinion/andrew-tindall-humans-can-t-spot-ai-ads-can-ai-spot-good-human-ones); [LBB Online](https://lbbonline.com/news/System1-Test-Your-Ad-Screen?edition=canada)
- **[VENDOR CLAIM] Kantar LINK AI** is an ML ensemble trained on more than 300k LINK tests and 40M+ human interactions; it is not an LLM persona panel.
  - It was validated on 10,000+ hold-out ads.
  - More than 7 in 10 digital video and TV ads get ratings comparable to the human survey, and about 3 in 4 TV ads matched in the US, Brazil and Germany.
  - In one FMCG MMM study, the top-third ads drove 37% more incremental platform sales than the bottom third.
  - Kantar warns that validating on "a handful of ads" is "invariably a mistake".
  - It also says AI and human results can both be partly wrong, since surveys have error too. — [Kantar: Can AI really decode creative effectiveness?](https://www.kantar.com/north-america/inspiration/agile-market-research/can-ai-really-decode-creative-effectiveness)
- Kantar on synthetic data generally: relying on an off-the-shelf LLM alone is "often a poor strategy". Synthetic generation should be trained on high-quality, domain-specific panel data. Kantar lists accuracy, bias and robustness as unresolved. — [Kantar: Synthetic Data – The Real Deal?](https://www.kantar.com/Inspiration/AI/Synthetic-Data-The-Real-Deal)
- **[VENDOR CLAIM] Ipsos India** added synthetic data to product testing (2025). Ipsos claims tests run up to 50% faster, with "100% richer subgroup insights" and 20–60% cost savings. Ipsos frames synthetic data as a supplement, used to find the *minimum* number of human respondents needed. Ipsos also runs PersonaBot (conversational personas) and Creative|Spark AI (ad reaction prediction, launched in India). — [Ipsos India](https://www.ipsos.com/en-in/ipsos-augments-product-testing-synthetic-data-adds-ai-faster-product-launches-richer-insights); [Campaign India](https://campaignindia.in/article/ipsos-launches-creativespark-ai-in-india/501278)
- **Ipsos meta-analysis of 1,734 ad tests** ("AI Ads Are Good Enough — And That's the Problem", 2026): AI-made creative is credible and efficient, but **underperforms on emotional engagement and business outcomes**. This is about AI-*made* ads, not AI-*tested* ads. — [Ipsos](https://www.ipsos.com/en-us/ai-ads-are-good-enough-and-thats-problem)
- **[VENDOR CLAIM] Evidenza** says Synthetic Users is the same company, rebranded in late 2025, according to a competitor source, so verify this.
  - It reports an **88% average accuracy across 100+ internal head-to-head validations** but has not published its full methodology.
  - Earlier founder claims of being "95% identical" circulated in 2024.
  - Reported "EY 95% alignment" looks like a client testimonial, not an independent audit.
  - As of mid-2026 there was no peer-reviewed validation. All of this comes from competitor comparison blogs with a commercial interest. — [neuroflash vs Evidenza](https://neuroflash.com/blog/digital-twin-comparison/neuroflash-vs-evidenza/); [FishDog on validation](https://fishdog-web.pages.dev/news/ai-research-validation-self-reported-vs-audit)
- **[VENDOR CLAIM via EY]** EY recreated its 2025 Global Wealth Research Report (53 questions, 3,600 respondents) in one day and reported a 90% *median* correlation. But single questions can miss by 10–20 points. On the heir-retention question, the simulation and the survey diverged sharply (82% vs 43%), and industry data put the real figure at 20–30%. — [EY](https://www.ey.com/en_it/insights/wealth-asset-management/how-ai-simulation-accelerates-growth-in-wealth-and-asset-management); [Contrary Research](https://research.contrary.com/deep-dive/ai-polling-how-synthetic-surveys-could-predict-real-behavior)
- **[VENDOR CLAIM] Aaru** (simulated-agent polling) has a mixed record:
  - It predicted the June 2024 NY-16 primary within about 371 votes.
  - It gave Harris a 50.5% win probability shortly before she lost.
  - Nate Silver argues the main point of a poll is gathering *new* data about what people think, not prediction. — [Contrary Research](https://research.contrary.com/deep-dive/ai-polling-how-synthetic-surveys-could-predict-real-behavior); [Nate Silver](https://www.natesilver.net/p/ai-polls-are-fake-polls); [Fortune](https://fortune.com/2026/06/17/aaru-cofounder-ned-koh-ai-startup-sales-pitch-do-not-trust-us/)
- **Mark Ritson (Marketing Week)** is strongly pro synthetic data. His columns include "Synthetic data is suddenly making very real ripples" and "Synthetic data is as good as real – next comes synthetic strategy", which cites a reported ~95% match.
  - **Conflict of interest:** Ritson is an adviser to, and minor shareholder in, Evidenza.
  - A later Marketing Week piece pushed back: "Synthetic data has its uses – but real insight needs real people". — [Marketing Week (Ritson)](https://marketingweek.com/ritson-synthetic-data-strategy); [Marketing Week rebuttal](https://www.marketingweek.com/synthetic-data-real-insight-people/); [The Drum](https://www.thedrum.com/opinion/mark-ritson-even-10-000-synthetic-ritsons-can-t-tell-anthropic-the-whole-story)
- **Nielsen Norman Group** says synthetic users are useful for desk research, hypothesis generation and piloting interview guides, but are "not a substitute" for real research. Treat their outputs as hypotheses, and never present them as user research. — [NN/g](https://www.nngroup.com/articles/synthetic-users/)

### Inferences
- The tools with the strongest accuracy claims (System1, Kantar LINK AI) are **supervised models trained on millions of real human ad responses**. An LLM role-playing 6–8 personas has none of that calibration, so their accuracy numbers **cannot be borrowed** to justify a persona panel.
- What does transfer: LLMs are decent at **relative ranking** of concepts (PyMC/Colgate, HBS directional results), and poor at absolute scores and at predicting individuals. A panel should therefore output **rankings and reasons**, not scores dressed up as forecasts.
- Grounding matters most. Interview-grounded agents (Park) and fine-tuning or prior-survey data (Brand/Israeli/Ngwe) beat demographic-label personas.

### Gaps
- I found no independent, peer-reviewed study of LLM *persona panels* predicting real ad outcomes (sales, brand lift, shares). All ad-specific accuracy figures are vendor-reported.
- Ritson's "95%" figure could not be traced to a published methodology.
- The Synthetic Users = Evidenza rebrand is reported only by competitor blogs; it needs confirmation from Evidenza's own site.

---

## 2. Failure modes

### Takeaway
The documented failure modes are consistent across studies:
- over-positivity and sycophancy
- compressed variance and central tendency
- caricature or stereotyping of personas
- WEIRD/US-centric defaults that get worse the further a culture is from the US
- weak subgroup fidelity, especially for marginalised and low-resource-language groups
- near-chance agreement with humans on humour
- sensitivity to prompt wording

For Indian audiences there is **no published validation at all**. Treat any India panel as un-calibrated.

### Cited Findings

**Over-positivity and sycophancy**
- NN/g found synthetic users "overly favorable":
  - A synthetic learner claimed to have finished all the courses it mentioned; a real learner finished 3 of 7.
  - Synthetic users rated discussion forums as important, while most real learners avoided them.
  - A drone-delivery concept was rated "very useful" even after the synthetic user listed its cons.
  - Synthetic users listed 7 engagement factors and cared about all of them, so their answers give no basis for prioritising. — [NN/g](https://www.nngroup.com/articles/synthetic-users/)
- A secondary write-up says 93% of NN/g's synthetic respondents used UX jargon against 44% of real product managers. It also cites a B2B study in which 98% of synthetic respondents picked the same, positive answer. *(secondary; not verified on NN/g's page)* — [UX Collective](https://uxdesign.cc/are-synthetic-users-really-the-future-of-ux-research-fd76fcb479ec)
- MeasuringU (Sauro) found ChatGPT "vastly outperformed" real users at tree testing, so it is not a valid stand-in for real users' confusion. — cited in [NN/g](https://www.nngroup.com/articles/synthetic-users/)
- In the EY recreation, the simulation said 82% of heirs would keep their parents' adviser against 43% in the survey, and industry data put the real figure at 20–30%. This is an example of a stated-intention, best-case bias. — [Contrary Research](https://research.contrary.com/deep-dive/ai-polling-how-synthetic-surveys-could-predict-real-behavior)

**Low variance and homogenisation**
- "Machine bias": strong directional bias plus low within-topic variance. *(excerpt)* — [arXiv 2509.09871](https://arxiv.org/html/2509.09871v1)
- An ANES-based study found "homogenization": minority opinions *within* simulated subgroups are under-represented. *(excerpt)* — [arXiv 2409.02601 / related](https://arxiv.org/html/2409.02601v3)
- GPT's answers are more deterministic than humans', and synthetic responses are sensitive to prompt wording and timing (Bisbee et al. 2024). *(excerpt)* — [arXiv 2509.09871](https://arxiv.org/pdf/2509.09871v1)
- Direct numeric Likert elicitation produces unrealistic distributions. — [arXiv 2510.08338](https://arxiv.org/html/2510.08338v2)

**Stereotyping and caricature**
- CoMPosT (Cheng, Piccardi & Yang, EMNLP 2023): GPT-4 simulations of political and **marginalized groups**, and of general or uncontroversial topics, are "highly susceptible to caricature". The persona exaggerates its defining traits instead of behaving like an individual. — [ACL Anthology](https://aclanthology.org/2023.emnlp-main.669)
- Lutz et al. (EMNLP Findings 2025), across 15 intersectional groups and 5 models:
  - **How a persona is prompted** changes how stereotyped its answers are.
  - Interview-style role prompts and **name-based priming** gave less stereotyped answers and better opinion alignment than explicit demographic labels.
  - A smaller model (OLMo-2-7B) beat Llama-3.3-70B. — [arXiv 2507.16076](https://arxiv.org/html/2507.16076v2)
- Persona construction itself, not just the demographic labels, drives polarization in multi-agent simulations. — [arXiv 2610.16498](https://arxiv.org/pdf/2610.16498)

**WEIRD bias and non-Western / Indian subgroups**
- Atari, Xue, Park, Blasi & Henrich, "Which Humans?" (2023): on psychological measures, LLM responses most resemble **WEIRD** populations, and similarity falls as cultural distance from the US grows (r = −.70). — [Harvard CID](https://www.hks.harvard.edu/centers/cid/publications/which-humans); [PDF](https://coevolution.fas.harvard.edu/sites/projects.iq.harvard.edu/files/culture_cognition_coevol_lab/files/which_humans_09222023.pdf)
- LLM survey simulators do better for Western or high-resource contexts and can flatten marginalised groups (FairSynth, EMNLP Findings 2026). — [ACL 2026 findings-emnlp.714](https://aclanthology.org/2026.findings-emnlp.714.pdf)
- Under persona conditioning, under-represented subgroups suffer disproportionate distortions. *(excerpt)* — [arXiv 2602.18462](https://www.arxiv.org/pdf/2602.18462)
- Bangladesh study: all models performed poorly on culturally specific questions, well behind human responses. This is a close analogue for India's multilingual, low-resource-language contexts. *(excerpt)* — [arXiv 2512.02058](https://arxiv.org/html/2512.02058)
- Singapore silicon-sampling study: it compared subgroup accuracy, including "Indian Muslims". This is the nearest India-adjacent subgroup test I found. *(excerpt)* — [arXiv 2507.02919](https://web3.arxiv.org/pdf/2507.02919)
- IndiPersona (synthetic Indian personas with caste, community and religion) is an **audit tool for model bias, not a validated survey instrument**. — [arXiv 2611.26538](https://arxiv.org/pdf/2611.26538)
- A secondary summary of a 2024 PNAS Nexus study says that telling the model to answer "as a typical person from country X" improved cultural alignment for roughly 71–81% of countries. *(secondary, not verified)* — cited via [Which Humans commentary](https://www.hks.harvard.edu/centers/cid/publications/which-humans)
- A US-based value-persona paper notes it is open whether value-conditioning generalises to culturally under-represented contexts. — [arXiv 2602.18462](https://arxiv.org/html/2602.18462v1)

**Humour, emotion and virality**
- Oogiri humour study (arXiv 2511.09133): the best LLM–human agreement on funniness was Spearman ρ ≈ 0.27 (Claude Sonnet 4), against GPT-4.1 at 0.22 and Gemini 2.5 Pro at 0.17.
  - The models weighted **novelty**; humans weighted **empathy**.
  - The models gave fairly high scores to irrelevant answers that humans found unfunny. — [arXiv 2511.09133](https://arxiv.org/html/2511.09133v1)
- "Cards Against LLMs": across 9,894 rounds, frontier models reached only modest accuracy in matching human humour picks, partly driven by **position bias**. — [arXiv 2604.08757](https://arxiv.org/pdf/2604.08757)
- In real Meta delivery, LLM-personalised ads did not significantly lift engagement. **Survey preferences and field results diverged**: people said they preferred one variant, and it did not win in the field (ICWSM). — [ICWSM](https://ojs.aaai.org/index.php/ICWSM/article/view/42663)
- Off-the-shelf LLM annotations of video ad creative carry biases that can lead to wrong conclusions and wasted spend. Sheer emotion or positivity in an ad did not strongly predict success. — [SMU Cox](https://www.smu.edu/cox/academics/research-papers/2026-01-26-ai-models-ad-performance); [SSRN 5494548](https://papers.ssrn.com/ab_id=5494548)
- Even System1's trained model was weaker on mid-table ads and novel-technology ads. **[VENDOR]** — [The Drum](https://www.thedrum.com/opinion/andrew-tindall-humans-can-t-spot-ai-ads-can-ai-spot-good-human-ones)

**Anchoring on the prompt**
- Results shift with small wording changes, both in SSR reference statements and in persona phrasing. — [VentureBeat on SSR](https://venturebeat.com/ai/this-new-ai-technique-creates-digital-twin-consumers-and-it-could-kill-the); [arXiv 2507.16076](https://arxiv.org/html/2507.16076v2)
- Personas "answer the persona, not the person": they over-determine responses from the persona description. — [arXiv 2611.27449](https://arxiv.org/pdf/2611.27449)

### Inferences
- For an ad skill, the most damaging failure is **sycophancy toward the creator's own script**, which is also the most likely. The same model that wrote the script will tend to like it. Mitigations: separate context, blind framing (present the ad as "an ad you saw", not "our ad"), and comparison against alternatives.
- Humour and virality prediction is close to the noise floor (ρ ≈ 0.2–0.3). The panel should **flag humour risks** ("this joke depends on knowing X", "this could read as mocking Y"), not predict laughs or shares.
- For India, the panel is *least* reliable exactly where it matters most: regional, vernacular, Tier-2/3, older, rural, religious-minority and caste-sensitive readings. Treat those personas as **risk detectors** (things that could offend or confuse), not as audience simulators.

### Gaps
- I found no study that validates LLM persona responses against Indian consumer or survey microdata with caste, region or language splits.
- I found no peer-reviewed study of LLM prediction of short-form video virality (Reels/Shorts).
- The "persona effect" variance-decomposition literature (how much variance persona variables explain) was not located in this pass.

---

## 3. Best practices for panel design

### Takeaway
The evidence supports the following:
- ground personas in real voice data, not demographic labels
- prompt via names and interview-style backstories
- sample each persona independently
- elicit free text, then map it to scales
- ask comparative and behavioural questions
- include a sceptic
- calibrate against ads with known results
- keep real-human checks for anything consequential

Several of these are inferred from adjacent evidence rather than tested on ads specifically.

### Cited Findings
- **Ground in real people's data.** Interview-grounded agents reached 85% of test-retest consistency and were less demographically biased than label-only agents. — [arXiv 2411.10109](https://arxiv.org/abs/2411.10109)
- **Use prior data from the same context.** Fine-tuning or conditioning on prior survey data from a similar category and population was the most reliable improvement. — [HBS WK](https://hbswk.hbs.edu/item/can-ai-predict-whether-shoppers-would-pick-crest-over-colgate)
- **Domain data over an off-the-shelf LLM.** — [Kantar](https://www.kantar.com/Inspiration/AI/Synthetic-Data-The-Real-Deal)
- **Prompt style.** Interview-style prompts and name-based priming reduce stereotyping compared with "You are a 34-year-old female…" labels. — [arXiv 2507.16076](https://arxiv.org/html/2507.16076v2)
- **Elicitation.** Ask for free-text reactions first, then map them to a scale (SSR). Direct numeric ratings give unrealistic distributions. — [arXiv 2510.08338](https://arxiv.org/html/2510.08338v2)
- **Rank, don't score.** The SSR work and HBS's directional results support relative ranking of concepts more than absolute values. — [arXiv 2510.08338](https://arxiv.org/html/2510.08338v2); [SSRN](https://papers.ssrn.com/abstract=4395751)
- **Calibrate with a small amount of real data.** Rectifying synthetic estimates with real human responses gives the best bias–variance trade-off. *(excerpt)* — [ACL 2026](https://aclanthology.org/2026.acl-long.498.pdf)
- **Validate on many ads, not a handful.** Account for survey error, and don't fixate on mismatches. — [Kantar](https://www.kantar.com/north-america/inspiration/agile-market-research/can-ai-really-decode-creative-effectiveness)
- **Use synthetic output for hypotheses and desk research.** Never present it as user research, and avoid it for niche populations. — [NN/g](https://www.nngroup.com/articles/synthetic-users/)
- **Validate per use case and across several dimensions**, not just by matching aggregate marginals. — [arXiv 2611.00256](https://arxiv.org/pdf/2611.00256)
- **Stated preference is not field behaviour** (the ICWSM survey-vs-delivery divergence), so prefer behavioural framings. — [ICWSM](https://ojs.aaai.org/index.php/ICWSM/article/view/42663)

### Inferences (proposed design for a 6–8 persona panel)
These are design recommendations synthesised from the evidence above, not tested results.
1. **Persona cards grounded in real voice.** For each persona, paste 10–30 real verbatims (app-store reviews, YouTube and Instagram comments on the brand's and competitors' ads, Reddit/Quora, review sites) in the persona's own language mix, e.g. Hinglish or Tamil-English. Give each persona a name, city tier, language, household, media diet (which apps, when, on what phone and data plan), category habits, price sensitivity and one specific recent memory. Avoid writing persona cards as a list of demographic labels.
2. **Composition for India, 6–8 seats.** Spread personas across metro and Tier-2/3, the language mix, age (Gen-Z to 50+), gender, income, and a category non-user or rejecter. Add:
   - **one harsh critic / devil's advocate**, a "scroll-past-everything" viewer who is paid to find the reason not to watch
   - **one cultural and sensitivity reviewer**, covering religion, caste, regional pride, gender portrayal, and ASCI/legal claims
   
   Mark the regional and vernacular personas as low-confidence.
3. **Independent sampling.** Run each persona in a separate call with no visibility of the other personas' answers or the creator's rationale. Run 3–5 samples per persona at non-zero temperature and report the spread. Debate or discussion comes only *after* independent answers.
4. **Blind, comparative stimulus.** Show the concept or hook as one of 3–4 options, including a real competitor ad or a "category-typical" control. Randomise the order to counter the position bias seen in the humour studies. Never say "this is our ad".
5. **Behavioural questions, in this order:**
   - "In the first 2 seconds, would you keep watching or swipe? Why?"
   - "What do you think this is an ad for?" — a brand-attribution check without prompting
   - "Tomorrow, what would you remember?"
   - "Would you send this to anyone? Who, and what would you type?"
   - "Anything confusing, cringe or offensive?"
   - forced ranking across the options
   
   Collect free text first, then map it to scales.
6. **Report rankings, objections and reasons, with confidence flags.** Never report "predicted CTR", "virality score" or a Star-Rating-like number.
7. **Calibration set.** Keep a library of 20–50 ads with known outcomes (System1/Kantar public rankings, Effie or Cannes Lions winners against known flops, the brand's own past performance data). Periodically run them blind through the panel and track rank correlation. If the panel cannot separate known winners from known losers, downgrade its weight.
8. **Anti-sycophancy guards.** Run the panel in a fresh context, separate from the creative-writing context. Instruct each persona that "most ads are ignored; the base rate of swiping is high". Require each persona to name at least one weakness. Treat unanimous praise as a red flag, not a win.

### Gaps
- No study tested devil's-advocate personas or behavioural (rather than attitudinal) question framing specifically for ad testing. These recommendations rest on adjacent evidence: sycophancy findings and the survey-vs-field divergence.
- No published calibration benchmark of LLM panels against System1 or Kantar scores was found.

---

## 4. Ad pre-testing: what established methods measure, and what a synthetic panel can approximate

### Takeaway
Established pre-tests measure:
- **emotional response** (System1 Star Rating, Kantar expressiveness and enjoyment)
- **brand linkage and recall** (Fluency, branding)
- **attention and engagement**
- **persuasion and short-term sales**
- **long-term brand equity** (Kantar Power contribution)

Commercial AI predictors of these metrics are trained on millions of real human responses. An LLM persona panel can usefully approximate **diagnostics**: comprehension, brand attribution, clarity of the hook, distinctive-asset presence, cultural risk, and *relative* ranking of options. It cannot credibly approximate calibrated emotional intensity, attention, or sales and brand-lift forecasts.

### Cited Findings
- **System1:**
  - The **Star Rating** (1–5) is based on real people's emotional responses and is used to predict long-term brand-building potential.
  - **Fluency** measures how quickly and how well viewers recognise the brand.
  - In System1/Jellyfish research, AI-assisted ads averaged 3.4 stars against 2.3 across 123,000 ads in its database. **[VENDOR]**
  - Detail of the Spike metric (short-term) was not verified in this pass. — [System1 methodology](https://system1group.com/methodology); [Marketing Week](https://www.marketingweek.com/dismiss-ai-ads-winning-creative-effectiveness/); [The Drum](https://www.thedrum.com/opinion/andrew-tindall-humans-can-t-spot-ai-ads-can-ai-spot-good-human-ones)
- **Kantar LINK+** has four core components:
  - Engagement
  - Associations
  - Short-Term Sales Impact
  - Long-Term Brand Equity Contribution
  
  Optional diagnostics cover branding, executional response and persuasion. Optional neuroscience features are facial coding (an "Expressiveness" metric) and intuitive associations. Benchmarks exist for diagnostics such as humour, celebrity recognition and brand cues. The **Power contribution** metric is validated against long-term brand-equity shifts. **[VENDOR]** — [Kantar LINK+ launch](https://www.kantar.com/north-america/company-news/kantar-introduces-link-the-next-generation-of-ad-testing); [Kantar: Can ad testing predict sales?](https://www.kantar.com/Inspiration/Advertising-Media/Can-ad-testing-really-predict-sales-impact)
- **Kantar LINK AI** predicts branding, long-term brand impact, an "Impact" metric, attention, skip rates and in-market engagement. It also tags creative features such as brand presence and pace, and can estimate performance in other markets before translation. **[VENDOR]** — [Kantar](https://www.kantar.com/north-america/inspiration/agile-market-research/can-ai-really-decode-creative-effectiveness)
- Research is using multimodal LLMs to analyse the "hooking period", the first 3 seconds of video ads, against impressions, conversions and engagement. This is feature analysis linked to real outcome data, not persona simulation. — [arXiv 2602.22299](https://arxiv.org/html/2602.22299v1)

### Inferences — what maps to what
| Established metric | Can a persona panel approximate it? | How |
|---|---|---|
| Brand linkage / Fluency / branding | **Partly.** It can check whether the brand is identifiable and when it appears; it cannot measure real recognition speed | "What is this an ad for?" without prompting; the second at which the brand appears; presence of distinctive assets |
| Comprehension / message takeout | **Yes, reasonably** | Free-text "what is it saying?" compared with the intended takeout |
| Hook / attention / skip | **Weakly, directionally only.** There is no calibration to real skip rates | Forced choice of "keep watching or swipe" across options, plus reasons |
| Emotional response (Star Rating, Expressiveness) | **No calibrated measure.** It can describe the intended emotion and spot flat or confusing moments | Free-text "how did that make you feel", with low-confidence flags |
| Humour | **Poorly** (ρ ≈ 0.2–0.3) | Flag jokes that need missing context and jokes that risk offence; do not predict laughs |
| Persuasion / sales / long-term equity | **No** | Leave to real testing or a trained vendor tool |
| Cultural and regulatory risk | **Useful as a checklist-driven critic**, not a simulator | Cultural reviewer persona + ASCI checklist |
| Sharing / virality | **No credible predictive evidence** | Ask "would you send it, to whom, with what message" only as a qualitative signal |

### Gaps
- Kantar and System1 do not publish full public definitions of how each metric is scored.
- I found no published comparison of LLM-persona panels against Star Rating or LINK scores.

---

## 5. Expert panels: agency crits and creative councils, and LLM role-played expert crits

### Takeaway
Agencies run regular, structured peer reviews:
- Leo Burnett's Global Product Committee uses a 10-point HumanKind scale.
- FCB uses a 4-5-6 scale.
- Pixar's Braintrust is the archetype of a candid crit.

These reviews use a **shared scoring scale**, **candour without prescribing solutions**, and **leave decision authority with the creator**. LLM-as-judge evidence shows **moderate** agreement with human experts on creative work, and no study tests role-played expert personas directly. An LLM "council" is plausible as a structured critique checklist, not as a substitute for expert judgement.

### Cited Findings
- **Leo Burnett Global Product Committee (GPC):**
  - Creative leads spend several days reviewing and scoring work on the 10-point HumanKind scale, which rates a campaign's ability to transform human behaviour.
  - Above 7/10 is considered award-worthy.
  - Sources disagree on frequency (quarterly or twice a year).
  - Michael Conrad earlier created a "7plus" 10-point scale. — [Campaign Asia](https://campaignasia.com/article/behind-the-scenes-at-leo-burnetts-global-creative-review/372526); [Strategy](https://strategyonline.ca/2014/08/25/chasing-the-eight-ball); [Leo Burnett](https://leoburnett.com/news/take-a-seat-at-leos-table-were-serving-up-top-rated-work)
- **FCB 4-5-6 scale:** a network-wide creative quality scale used to push provocative work. — [AdPulp](https://www.adpulp.com/fcbs-456-scale-helps-global-agency-with-8600-people-do-provocative-work)
- **Benchmarking creative quality across agencies** — [The Drum](https://www.thedrum.com/news/2024/11/14/how-can-agencies-benchmark-the-quality-all-their-creative-and-strategic-work)
- **Pixar Braintrust:**
  - Peers meet every few months.
  - The rules are candour and **no prescriptive solutions**; notes attack the problem, not the person.
  - The Braintrust has no authority: the director decides what to do with the notes. — [Time / Catmull excerpt](https://time.com/63556/this-is-the-secret-to-pixars-monster-success); [Stanford STVP transcript](https://stvp.stanford.edu/wp-content/uploads/sites/3/2024/09/inside-the-braintrust-transcript.pdf); [Atlassian](https://www.atlassian.com/blog/innovation/braintrusts-build-a-candid-think-tank-culture-at-work)
- **LLM-as-judge on creative work:**
  - Chakrabarty et al. ("Art or Artifice?") found LLM judges fail to correlate with expert humans on the Torrance Test of Creative Writing. Expert-to-expert agreement was itself moderate (Fleiss κ 0.41).
  - In LitBench, the best zero-shot judge (Claude 3.7 Sonnet) reached 73% agreement with human preferences, and trained reward models reached 78%.
  - A brand-constrained creativity study concluded that automated judges cannot substitute for human evaluation. — [arXiv 2309.14556](https://arxiv.org/html/2309.14556v2); [arXiv 2507.00769](https://arxiv.org/pdf/2507.00769v1); [AACL 2026](https://aclanthology.org/2026.aacl-long.203.pdf)
- **Blind peer review between LLM agents** has been proposed to improve creative writing ("LLM Review"). — [arXiv 2601.08003](https://arxiv.org/html/2601.08003)

### Inferences
- A useful LLM crit should copy the **structure** of real councils:
  - one shared scale, either a 1–10 HumanKind-style or 4-5-6-style scale, or the skill's own scale
  - separate role lenses:
    - **ECD**: idea, craft, freshness against the been-done bank
    - **CMO**: strategy, brand linkage, business problem, risk
    - **Cultural reviewer**: authenticity, offence, regional nuance, ASCI
    - **Media/platform lead**: the first 2 seconds, sound-off, 9:16 framing
  - Braintrust rules: diagnose, don't prescribe; the creator decides
- Expect the critic to share the generator's blind spots: same model, same training distribution. Use a different model or a fresh context for critique, and ask for *specific* failure points. Calibrate the critic against award winners and known flops (see section 3).
- Role-played "expert" verdicts should be treated as **structured checklists with a voice**, useful for catching obvious problems, not as evidence that experts would approve.

### Gaps
- Public descriptions of Ogilvy, McCann (GCC) and Droga5 crit processes and scoring criteria were not found in this pass.
- No study directly measures whether role-playing named expert personas (ECD, CMO) improves LLM critique quality against real expert panels.
