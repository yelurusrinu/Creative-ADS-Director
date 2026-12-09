# Making AI-Generated Video Ads Look and Feel Real (state as of Dec 2026)

Note on currency: model capabilities change every few months (Veo 3 -> 3.1, Sora -> Sora 2, Kling 2.x -> 3.0, Seedance 1 -> 2.0/2.5). Treat any "solved/unsolved" claim below as a snapshot; most sources are vendor or creator blogs, not benchmarks. Re-test the riskiest shot types on whatever model you actually use before locking a script.

## 1. What current AI video models still get wrong (2025-2026)

### Takeaway
Physics/contact (liquids, collisions, weight), temporal drift (faces, wardrobe, product shape changing over a clip or between clips), readable text/labels, and product fidelity remain the persistent failure modes. Hands and lip sync are much improved on flagship models but still need QC. Sources disagree on whether hands and signage are "largely solved".

### Cited Findings
- A Sept 2026 overview says no failure mode is fully solved: "Hands remain a well-known weak point across nearly every model"; on-screen text, signage and readable labels are "similarly unreliable"; "anything involving real contact between objects, liquids, cloth, or bodies is prone to visible errors" (less frequent than two years earlier but still regular); water that doesn't splash correctly is a common failure — [TheTechTrends, "AI Video Generation in 2027"](https://thetechtrends.tech/ai-video-generation-in-2027/)
- Same source calls temporal consistency/drift the "single biggest technical bottleneck" (clothing pattern shifts, a face morphing slightly over a longer clip); lip sync "has improved but micro-expressions still feel slightly off"; talking-heads rated medium reliability; native-audio models can drift out of sync once footage is trimmed/re-edited. It says Kling's own documented limitations still list hand rendering — [TheTechTrends](https://thetechtrends.tech/ai-video-generation-in-2027/)
- Model notes from same source: Sora described as most photorealistic/temporally coherent; Veo a strong all-rounder for prompt adherence, camera movement and native audio but with conservative content filters; Kling strong on human motion with a multi-shot storyboard mode, but hands/physics still weak; Runway favoured for control/editing ecosystem but photorealism can lag on complex scenes — [TheTechTrends](https://thetechtrends.tech/ai-video-generation-in-2027/)
- Contrasting (more optimistic) view surfaced in search: an Aug 2026 analysis reportedly says six-fingered hands in a held shot and garbled signage are "largely solved" on current flagships, while physics is still "the loudest tell" and drift inside a long clip is unsolved (search-summary only, not fetched) — via search results incl. [Prompt Architects](https://prompt-architects.com/blog/30-why-ai-videos-look-generic) / [Digital Applied](https://www.digitalapplied.com/blog/ai-video-product-swap-ads-ecommerce-local-redraw-2026)
- A June 2026 ecommerce guide says lighting drift, hand collisions and hallucinated text recur across 2026 tooling and no current model is broadcast-ready without a human QC pass (search summary) — [Digital Applied](https://www.digitalapplied.com/blog/ai-video-product-swap-ads-ecommerce-local-redraw-2026)
- Product accuracy: the model "will render the idea of your product", not your product; printed packaging stacks shape and text failures; text is generated as visual texture so "you will eventually ship something misspelled"; "Two to three seconds is the reliable zone" before morphing and physics errors become common; identity "holds for two or three seconds and then drifts"; each generation is "an independent sample with no persistent scene state" — [Genyad, prompt-to-video limitations](https://www.genyad.com/post/prompt-to-video-limitations)
- Coca-Cola 2025 AI holiday ad was criticised for trucks that glided without weight and geometry that morphed between frames (agency commentary) — [LBBOnline / A+C](https://lbbonline.com/news/Stop-Motion-vs-AI-Video-Brand-Trust-That-Holds-Up)
- Character drift is a real-world ad failure: in Emami DermiCool's 2025 AI ad a commenter noted the main character changed in each shot; a Sprite 2026 India city film reportedly showed Sydney Harbour Bridge in the Kolkata frame instead of Howrah Bridge (factual/location hallucination) — [First December Films review of Indian AI ads](https://1stdecember.com/blog/best-ai-ads-india)
- Google itself says "Some advanced camera angles are not officially supported" and "Some advanced camera lenses are not officially supported"; advises keeping clip length in mind for events that unfold over time and keeping evolutions "subtle for short clips" — [Google Vertex AI Veo prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)
- Kalshi ad (Veo 3, 2025): scenes are short because Veo 3 still struggles with continuity; 300-400 generations for 15 usable clips (~4-5% yield) — [NPR](https://www.npr.org/2025/06/23/nx-s1-5432712/ai-video-ad-kalshi-advertising-nba-finals); [Business Insider NL](https://www.businessinsider.nl/the-chaotic-kalshi-ad-during-the-nba-finals-was-made-with-ai-for-2000-the-guy-behind-the-clip-shared-how-he-made-it/)
- Detection research: in a Berkeley preprint (Veo 3.1, Sora 2, Seedance Pro 1), longer viewing helped spot fakes (58% -> 75%); Seedance most detectable, Sora least; physical-motion violations are among the main cues — [Farid lab, CVPRW 2026](https://farid.berkeley.edu/downloads/publications/cvprw26a.pdf)

### Inferences
- For a scriptwriter, the ranked "danger list" (highest risk first): readable text/labels/logos generated in-frame; exact product shape/packaging; liquids, pouring, splashes, condensation forming/dripping; hand-object contact (opening, peeling, gripping, typing); multi-person physical contact; long continuous takes (>4-5 s) with a consistent face/product; same character across many shots; fast motion/sport; crowds with visible faces in background; specific real landmarks.
- Longer holds increase detectability (Berkeley data), which supports writing shorter shots and cutting more.
- Hands and signage seem improved on flagship models in 2026, but disagreement between sources means scripts should still avoid making them hero elements.

### Gaps
- No independent, quantitative 2026 benchmark comparing failure rates per category (hands, liquids, text) across Veo 3.1 / Sora 2 / Kling 3 / Seedance 2 / Runway Gen-4.5 / Hailuo / Luma Ray was found. Hailuo and Luma Ray specifically had no reliable 2026 failure-mode sources in my searches.
- No specific source found on glass/condensation or food rendering beyond general "liquids/contact" claims.

## 2. Safe vs risky shot types, and scripting around weaknesses

### Takeaway
Write AI for the impossible, atmospheric or short-and-simple; get real product, real text and (where possible) real hands/faces from real footage, image-to-video from real photos, or compositing. One beat per clip, 2-5 second shots, cut rather than extend.

### Cited Findings
- "Use AI for the impossible, not the real": generated animals, multiplied people and de-aging were praised in Indian ads; replacing actors, food, history or landmarks drew criticism — [First December Films](https://1stdecember.com/blog/best-ai-ads-india)
- Hybrid examples that worked: Agoda "What A Save" (2026, 22feet/SUPRVLLN) shot live action with dummy props then replaced them with generated animals so elements took real light; Steadfast "Don't Look Up" (TBWA\Lintas) composited generated rats/attic into live action and won Cannes Bronze with no review mentioning AI — [First December Films](https://1stdecember.com/blog/best-ai-ads-india)
- Image-to-video from a real product photo "conditions the generation on a real first frame" so label, proportions and colour carry over; keep camera move small because a 180-degree orbit forces the model to invent the back of the product; avoid camera moves that bring packaging copy into focus; add all copy, prices and legal text in the edit; "Cut, do not extend"; film hands yourself or keep faces small/distant; generation is "a gap-filler alongside assembly from your own library, not the main event" — [Genyad](https://www.genyad.com/post/prompt-to-video-limitations)
- One beat per clip; overloaded clips cause rushing or disappearing elements; stitch single-beat clips in an editor — [Prompt Architects](https://prompt-architects.com/blog/30-why-ai-videos-look-generic)
- Accetturo (Kalshi): "Always generate a few takes... If a clip looks rough in parts, cut around the messy sections and keep the gold"; he leans into surreal/absurd concepts because AI still struggles with photo-real consistency, turning quirks into features (search-summary of his thread/coverage) — [PJ Ace on X](https://x.com/PJaccetturo/status/1932893260399456513); [The CBO](https://www.thecbo.world/post/from-prompt-to-primetime-pj-ace-s-ai-breakout)
- Air India 2026 (First December Films/McCann): ~100 shots in 102 seconds (about 1 s average), mixing generated shots with licensed stock; each generated shot passed a twelve-point realism check (hands, eyes, weight, background people, texture, light, morphing); 7.5M views in three weeks with none of the top 50 comments mentioning AI (producer's own claim) — [First December Films](https://1stdecember.com/blog/best-ai-ads-india)
- Syracuse/Ipsos: AI performed best on straightforward, product-driven briefs and struggled with briefs requiring storytelling, emotion or point of view — [Syracuse News](https://news.syr.edu/2026/05/18/newhouse-research-finds-ai-ads-fall-short-on-sales-impact/)

### Inferences
- SAFE (write freely): establishing/landscape/aerial; atmospheric B-roll (weather, light through windows, steam rising slowly); slow push-ins on static product hero (via image-to-video from a real packshot); medium/wide shots of people doing simple, slow, single actions (walking, looking, turning, smiling); fantasy/impossible elements (talking animals, scale shifts, surreal transitions); reaction shots without speech; silhouettes/backlit figures; slow motion.
- RISKY (write around): close-up hands manipulating product; pouring/drinking/eating close-ups; label or on-screen text reveals; product rotating 180+ degrees; two people touching/hugging/handshakes; sports/fast action; long dialogue takes; recognisable landmarks; crowds at mid-distance; recreating real people or the brand's own history.
- Scripting tactics: cut away before contact (cup reaches lips -> cut to reaction); show results not processes (poured glass already full, condensation already present); put all text, price, logo and legal in a composited end-card/packshot; keep faces at medium distance unless the shot is the hero and budget allows many takes; describe one action per shot; plan coverage (more, shorter shots) so the editor can drop failures; use real product photography or live-action inserts for any hand/product interaction shot.

### Gaps
- No controlled study found quantifying which shot types viewers flag as AI most often (beyond physics-motion cues).

## 3. Realism prompting: camera/lens/film language, lighting, texture, negatives, references

### Takeaway
Specificity beats adjectives: name a lens, camera move, a physical light source with direction, a 3-5 colour palette, a film stock or documentary tradition, and material texture (pores, fabric weave, wear). Describe consequences of actions and idle micro-motion. Use reference images / character and product "elements" for consistency, and reuse verbatim character/lighting blocks across shots.

### Cited Findings
- Unspecified details default to the most probable, average option: "anything you leave unspecified gets filled with the highest-probability option"; vague "cinematic" doesn't steer; name one concrete reference (stock, lens, camera body, documentary tradition) and keep it for the whole project — [Prompt Architects](https://prompt-architects.com/blog/30-why-ai-videos-look-generic)
- Same source: describe each action's physical consequence (liquid sloshing, fabric settling late); name a physical light source and its direction and reuse that wording in every shot; name 3-5 palette colours (it attributes "Naming three to five colors helps keep the palette stable across shots" to OpenAI's Sora 2 guide); default without camera instructions is a centred near-static medium shot; describe skin pores, fabric weave, set wear as material properties; "Grain does a lot of work here on its own"; add 2-3 idle beats (blinks, breath, weight shifts) as a separate line; render batches of four and change one or two settings at a time; reuse a verbatim character block or reference images to fight identity drift — [Prompt Architects](https://prompt-architects.com/blog/30-why-ai-videos-look-generic)
- Google Veo official guidance: camera vocabulary (dolly vs zoom, crane, aerial, handheld, whip pan, arc), lens/optics (telephoto, shallow depth of field/bokeh, rack focus), lighting examples ("rembrandt lighting", "low-key lighting", "golden hour glow"), style references like "shot on 35mm film", "film grain". Negative prompts: don't write "no walls"/"don't show walls"; instead list unwanted elements ("wall, frame") in the negative prompt field — [Google Vertex AI Veo prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)
- Veo 3.1 builds on Veo 3 with stronger prompt adherence and better audiovisual quality in image-to-video (Google Cloud blog, via search summary) — [Google Cloud, Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Third-party Veo formulas: start with camera move and lens (Invideo 7-layer: camera & lens, subject, action & physics, environment, lighting, style & texture, audio); state focal length early (35mm, 85mm portrait) — [Invideo](https://invideo.io/blog/google-veo-prompt-guide/); [Atlas Cloud](https://www.atlascloud.ai/blog/guides/veo-3.1-prompt-guide); film-look with natural grain — [LTX Studio](https://ltx.studio/blog/veo-prompt-guide); documentary phrasing for natural looks — [VEED](https://www.veed.io/learn/veo-3-1-prompts)
- OpenAI Sora 2 cookbook (summarised second-hand): treat each prompt as a storyboard panel briefing a cinematographer; cover style, format/look, camera, lens, lighting, palette, grading, wardrobe, timed action beats, sound; put dialogue in a separate labelled block, short lines sized to clip duration — [fal.ai guide](https://fal.ai/learn/devs/how-to-write-prompts-sora-2); [Wavespeed](https://wavespeed.ai/blog/posts/sora-2-prompting-tips-better-videos-2026). Primary: cookbook.openai.com/examples/sora/sora2_prompting_guide (not fetched)
- TUM/Columbia/HBS study: vivid colours signal "AI-made" to consumers — [TUM, "AI in disguise"](https://www.msl.mgt.tum.de/en/dm/news/article/new-working-paper-ai-in-disguise)
- Consistency tooling (secondary comparison blogs, unverified): Kling 3.0 multi-shot renders 2-6 connected shots (3-15 s total) with shared audio and an "Elements" identity-binding system; Seedance 2.0 accepts multiple references (reportedly up to 9 images, 3 video, 3 audio clips) for subject control — [3DAI Studio](https://www.3daistudio.com/blog/best-ai-video-generator-2026); [Unifically](https://unifically.com/blogs/seedance-2.0-vs-kling-3.0)
- Accetturo prompt habits: Gemini converts each shot into a detailed Veo prompt, max ~5 per batch because "any more than that and the quality starts to slip"; every prompt restates setting, characters and tone because each must stand alone — [Business Insider NL](https://www.businessinsider.nl/the-chaotic-kalshi-ad-during-the-nba-finals-was-made-with-ai-for-2000-the-guy-behind-the-clip-shared-how-he-made-it/)

### Inferences
- Anti-"AI gloss" recipe: muted/natural palette (avoid oversaturation, per TUM), motivated practical light with direction, a named stock (e.g. Kodak Vision3 500T / 16mm) and lens, handheld or locked-off documentary framing, explicit texture (pores, flyaway hair, fabric lint, scuffed surfaces), idle micro-motion, and real-world imperfection (slightly off-centre framing, natural clutter).
- Product: always image-to-video (or first/last frame) from a real packshot; never rely on text-to-video for the SKU. Brand LoRA/fine-tuning claims were not verified in this research.

### Gaps
- Could not retrieve Runway Gen-4/4.5, Kling, Hailuo or Luma official prompt guides directly; no verified sources on brand LoRA/custom-model training for video ads in 2026.
- Did not fetch OpenAI's Sora 2 cookbook directly; details are second-hand.

## 4. Realistic human performance and speaking characters

### Takeaway
Micro-expressions and lip sync remain the softest spot for human performance; short, understated lines, idle beats and medium framing reduce uncanniness. Native audio (Veo 3.x, Sora 2, Kling 3, Seedance 2) is convenient but can drift on re-edit; dialogue should be short and sized to the clip.

### Cited Findings
- "Lip sync has improved but micro-expressions still feel slightly off"; talking heads medium reliability; native audio can drift once trimmed — [TheTechTrends](https://thetechtrends.tech/ai-video-generation-in-2027/)
- Keep dialogue short enough to fit the clip; anchor each sound to a visible action; add idle beats (blinks, breath, weight shifts) — [Prompt Architects](https://prompt-architects.com/blog/30-why-ai-videos-look-generic)
- Veo: specify audio explicitly, separate sentences for audio; dialogue written as speaker + line, e.g. 'The seasoned detective says: Your story has holes.' — [Google Vertex AI Veo prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)
- Accetturo's performance direction for Veo 3: for yelling, add "screaming at the top of their lungs" or write dialogue in all caps (works for heightened comedy, the opposite of naturalism) — [search summary of his X thread](https://x.com/PJaccetturo/status/1932893260399456513)
- Kling 3.0 reportedly strongest on dialogue lip-sync with voice consistency across multi-shot sequences (languages: English, Chinese, Japanese, Korean, Spanish); other reviewers favour Seedance 2.0 (8+ languages) — conflicting secondary sources — [3DAI Studio](https://www.3daistudio.com/blog/best-ai-video-generator-2026); [NoviAI review](https://www.noviai.ai/video-tips/seedance-2-reivew/)
- Uncanny valley: unease arises when something "is almost human, but not quite"; faked emotion (e.g. AI-generated hungry child) makes consumers feel tricked — [Ole Miss / Journal of Interactive Advertising](https://olemiss.edu/news/2026/08/ole-miss-study-explores-why-some-ai-ads-fail-while-others-succeed/index.html)
- Toys "R" Us Sora film (2024, Native Foreign): AI child character called "ghoulish"; no real children playing with toys was a criticism — [Creative Bloq](https://www.creativebloq.com/ai/ghoulish-toys-r-us-ai-ad-feels-like-the-death-of-creativity); [NBC News](https://www.nbcnews.com/tech/internet/toys-r-us-ai-video-ad-controversy-explained-commercial-rcna159030)
- Indian AI ads: Himalaya BabyCare used talking babies in eight languages (Gold, though critics said it leaned on cuteness); Bajaj 2026 mapped actors' performances onto recreated historical figures — [First December Films](https://1stdecember.com/blog/best-ai-ads-india)

### Inferences
- Acting directions that work: describe small physical behaviour, not emotion labels ("half-smile, glances down, exhales through nose" rather than "overjoyed"); avoid peak-emotion close-ups (crying, laughing hard); avoid children and emotionally manipulative scenarios as hero AI talent.
- For Indian-language dialogue, native-audio lip sync language coverage is limited (none of the cited lists include Hindi/Telugu/Tamil); plan voiceover-led scripts or separate TTS/real VO + lip-sync tools, or keep speakers off-camera / in wide shots.
- Voiceover over picture (no on-camera lip sync) is the safest speaking format.

### Gaps
- No rigorous comparison found of native audio vs separate TTS + lip-sync tools for realism; no verified data on Indian-language lip-sync quality for any model.

## 5. Post-production for realism

### Takeaway
Common practitioner pipeline: edit/select -> clean -> upscale (e.g. Topaz) -> soften AI over-sharpness -> add grain -> grade -> composite real product/text/logo -> sound design. Sources are mostly vendor blogs; treat settings as starting points.

### Cited Findings
- Order: upscale first, then blur, grain and grade; grading before upscaling bakes in AI sharpness (vendor FAQ); a "dual-pass" approach cleans at 100% scale, exports ProRes 422 HQ, then upscales to 4K separately — [Invideo AI post-production](https://invideo.io/blog/ai-video-post-production/); [Kiran AI Studio Topaz workflow](https://kiranaistudio.com/topaz-video-ai-workflow-upscaling-ai-generations-to-4k-broadcast-standard/)
- Topaz Video AI described as the benchmark for AI footage; Astra (Starlight) recommended for Runway/Kling/Veo footage; grain setting ~40 often better than default 50; 35mm-style grain overlay at 20-40% opacity; grain acts as dither hiding residual temporal artefacts — [Invideo Topaz FAQ](https://invideo.io/faq/which-topaz-video-ai-model-works-best-for-upscaling-ai/); [Invideo realism FAQ](https://invideo.io/faq/how-do-you-make-ai-generated-video-look-more-realistic/); [Kiran AI Studio](https://kiranaistudio.com/topaz-video-ai-workflow-upscaling-ai-generations-to-4k-broadcast-standard/)
- Room-tone audio bed recommended; claim that sound is ~half of perceived realism is an unsourced vendor rule of thumb — [Invideo plasticky-video FAQ](https://invideo.io/faq/why-does-ai-generated-video-look-plasticky-or-fake-and/)
- Anchor sounds to visible actions — [Prompt Architects](https://prompt-architects.com/blog/30-why-ai-videos-look-generic)
- Text/price/legal added in edit; real footage for product — [Genyad](https://www.genyad.com/post/prompt-to-video-limitations)
- Accetturo: assembled and finished in conventional editing software after generation — [NPR](https://www.npr.org/2025/06/23/nx-s1-5432712/ai-video-ad-kalshi-advertising-nba-finals)
- Coca-Cola 2025: Silverside reported 10,000 frames and 5,000 video segments using Runway, Kling and Luma; other reports cite 70,000 clips from Secret Level's BTS; Secret Level: ~1 month, team of 20 for a 90 s spot; Silverside: two months — [Tom's Guide](https://tomsguide.com/ai/ai-image-video/coca-cola-turns-to-ai-for-its-christmas-ad-in-2025-sparking-mixed-reactions); [Hollywood Reporter](https://www.hollywoodreporter.com/business/digital/coke-new-ai-holiday-ad-video-1236416491/)

### Inferences
- Realism is a selection-and-finishing problem: budgets should assume 10-25x overshoot on generations (Kalshi ~25x; Coke thousands of segments for 90 s).
- Final product, logo, price and supers should always be composited from real brand assets; AI footage should never carry the legal/brand-critical pixels.
- Frame interpolation: no specific 2026 source found; generally it can introduce warping, so use sparingly for slow motion.

### Gaps
- No primary source (vendor doc or controlled test) on frame interpolation for AI footage, colour-grade specifics, or packshot compositing workflows; Topaz settings from third-party blogs.

## 6. Audience detection and reaction; disclosure effects; Indian data

### Takeaway
Viewers detect current AI video at roughly chance rates in lab tests, but AI ads that look AI underperform: the penalty attaches to perceived AI-ness, emotional thinness and "AI replacing something real", not to AI use per se. Disclosure effects are mixed (mostly negative for authenticity/trust, especially for high-involvement products).

### Cited Findings
- NIQ (Dec 2024): 2,000+ participants, ~150 with EEG; AI ads often spotted and described as "annoying," "boring," "confusing"; even high-quality AI ads produced weaker memory activation than traditional ads; possible negative brand halo; low-quality visuals add cognitive load — [NIQ](https://nielseniq.com/global/en/news-center/2024/niq-research-uncovers-hidden-consumer-attitudes-toward-ai-generated-ads/)
- Syracuse Newhouse + Ipsos (May 2026): 10 paired ads (10 brands incl. Cheerios, Visa, H&M), 3,000 US respondents; only 13% who saw an AI ad were at least somewhat confident it was AI, same 13% suspected human ads; 40% uncertain; human ads over-indexed +11 on sales-validated effectiveness, AI ads -5 — [Syracuse News](https://news.syr.edu/2026/05/18/newhouse-research-finds-ai-ads-fall-short-on-sales-impact/); see also [Ipsos, "AI Ads Are Good Enough — And That's the Problem"](https://www.ipsos.com/en-us/ai-ads-are-good-enough-and-thats-problem)
- TUM/Columbia/HBS: 16bn+ impressions, ~7,000 advertisers; AI ads match/exceed human ads only when they don't look AI-made; AI ads perceived as human had significantly higher CTR than both human ads and AI-looking ads; ~59% of AI ads perceived as potentially human-made; vivid colours signal AI — [TUM](https://www.msl.mgt.tum.de/en/dm/news/article/new-working-paper-ai-in-disguise); [Columbia PDF](https://www.columbia.edu/~on2110/Papers/AI_in_disguise.pdf)
- Detection: Maastricht convenience study (109 respondents, Veo and Sora 2025 clips) 52.4% accuracy, i.e. chance — [Maastricht](https://excellence-edlab.maastrichtuniversity.nl/sites/excellenceedlab/files/2026-05/2025-2026%2C%20Media-Steffen%20Kuenn.pdf); Berkeley preprint: fake detection rises 58% -> 75% with longer clips, real-clip accuracy ~60% — [Farid lab](https://farid.berkeley.edu/downloads/publications/cvprw26a.pdf); 2024 study (1,276 participants) video-only accuracy 50.7% — [CACM](https://cacm.acm.org/research/as-good-as-a-coin-toss-human-detection-of-ai-generated-content)
- Disclosure: several 2025-26 papers find AI disclosure lowers perceived authenticity -> lower purchase intent/trust, strongest for high-involvement products; human ads mislabelled as AI also lose trust; a 2026 experiment on a sensory product found no significant label effect; a 2026 Frontiers study found a positive direct label effect on purchase intention; Shi & Jiang (2026): labels raise intent via novelty but lower it via authenticity — [ResearchGate, AI vs human ads](https://www.researchgate.net/publication/399748854_AI-generated_versus_human-created_advertising_Effects_on_consumer_trust_and_purchase_intent); [ResearchGate, sensory product](https://www.researchgate.net/publication/415127004_AI_Disclosure_in_Applied_Marketing_Practice_Effects_of_an_AI_Label_on_Advertising_Credibility_Brand_Authenticity_and_Purchase_Intention_for_a_Sensory_Experience_Product); [Frontiers 2026](https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2026.1860932/full); [Shi & Jiang, SAGE Open 2026](https://journals.sagepub.com/doi/10.1177/21582440261417793). (Mostly abstracts/preprints; effect sizes not verified.)
- SMU (Journal of Advertising): disclosing AI-generated models in body-positivity ads lowered women's brand attitudes and purchase intent — [SMU](https://www.smu.edu/news/research/ai-models-in-body-positivity-ads-and-disclosure)
- Ole Miss (Choi & Magee, J. Interactive Advertising, 2026): AI works when there is "AI-ad theme match" and a clear reason for AI; unnecessary AI (e.g. Coke 2025 animation) can unnerve; faked emotion feels deceptive — [Ole Miss](https://olemiss.edu/news/2026/08/ole-miss-study-explores-why-some-ai-ads-fail-while-others-succeed/index.html)
- Coca-Cola 2025: Truescope survey found 83% neutral sentiment, while online comments skewed negative — [Tom's Guide](https://tomsguide.com/ai/ai-image-video/coca-cola-turns-to-ai-for-its-christmas-ad-in-2025-sparking-mixed-reactions)
- India: a production house counted 111 Indian films made fully/partly with gen-AI from Jan 2024 to 12 Oct 2026 (55 in 2025, 36 in 2026). Tata Gluco+ (2025, VML/RAIDS, all frames AI incl. actors): 26 of 50 most-liked comments mention AI, 22 negatively. Hyundai India (June 2026, AI recreated 30 years of brand history) and Tata Simply Better (AI food) drew criticism. Across reviewed films, top comments mention AI 2.3% of the time when a real person is central vs 14.8% when not; anger targets AI replacing something real; reported AI TVC cost ~₹4-12 lakh vs ~₹25 lakh live action (vendor figures; this source sells AI production) — [First December Films](https://1stdecember.com/blog/best-ai-ads-india); [cost page](https://1stdecember.com/blog/ai-ad-film-cost-india)
- Business Standard (June 2026) on Indian AI ads and "slop" risk for SMEs/regional brands, Disney planning an AI TV ad tool beta (search summary only; page blocked) — [Business Standard](https://www.business-standard.com/industry/news/ai-generated-ads-disney-tool-india-smes-regional-brands-ai-slop-126062000270_1.html)

### Inferences
- The goal is not "undetectable" per se but "doesn't read as AI": avoid oversaturated, glossy, perfect-face aesthetics; keep real humans/real product central; use AI where its use is motivated (impossible, scale, fantasy).
- In India, replacing real people, real food or real brand heritage with AI is the highest backlash risk; hybrids with real talent attract little AI comment.

### Gaps
- Could not locate a Baylor University study on AI ads (searched; none found). No independent (non-vendor) Indian consumer survey on AI-ad trust found; ASCI disclosure guidance not researched here.

## 7. What top AI ad creators/studios say about their realism workflow

### Takeaway
Leading creators treat AI as high-volume shooting followed by ruthless selection: script -> LLM-generated shot prompts -> many takes per shot -> edit around flaws. They lean into absurd/stylised concepts where photorealism is shaky, and use hybrids (live action + generated elements) when realism is required.

### Cited Findings
- PJ Accetturo (Genre.ai), Kalshi NBA Finals ad (June 2025): script from brand themes -> Gemini shot list + Veo 3 prompts (5 at a time) -> 300-400 generations -> 15 usable clips -> edit; ~2 days; AI generation cost under $2,000 — [NPR](https://www.npr.org/2025/06/23/nx-s1-5432712/ai-video-ad-kalshi-advertising-nba-finals); [Business Insider NL](https://www.businessinsider.nl/the-chaotic-kalshi-ad-during-the-nba-finals-was-made-with-ai-for-2000-the-guy-behind-the-clip-shared-how-he-made-it/). Follow-up Kalshi ad made in one week with a director (July 2025) — [PJ Ace on X](https://x.com/PJaccetturo/status/1943347391815651736)
- Accetturo on economics of AI-native production — [Wrapbook podcast](https://www.wrapbook.com/on-production-podcast/the-real-economics-of-ai-native-production-featuring-pj-accetturo)
- Coca-Cola 2025 "Holidays Are Coming" (Silverside AI: trucks; Secret Level: animals): Runway, Kling, Luma; thousands of segments; BTS criticised for overstating human craft; Coke also made a traditionally shot version for some Latin markets and a non-AI film — [Tom's Guide](https://tomsguide.com/ai/ai-image-video/coca-cola-turns-to-ai-for-its-christmas-ad-in-2025-sparking-mixed-reactions); [Coca-Cola Company](https://www.coca-colacompany.com/media-center/coca-cola-refreshes-givers-of-the-season-embraces-ai-powered-storytelling-in-global-holiday-campaign.html)
- Toys "R" Us / Native Foreign (Sora, June 2024): brand called it a successful "test"; creative community called it "bloody awful" (Joe Russo) — [NBC News](https://www.nbcnews.com/tech/internet/toys-r-us-ai-video-ad-controversy-explained-commercial-rcna159030); [eMarketer](https://www.emarketer.com/content/toys-r-us-unveils-sora-ai-ad-criticism-cmo)
- First December Films (Air India, 2026): twelve-point per-shot realism checklist (hands, eyes, weight, background people, texture, light, morphing...); shoot live action first so generated elements take real light (Agoda); verify places and details — [First December Films](https://1stdecember.com/blog/best-ai-ads-india)

### Inferences
- Copyable workflow for the ADS-Director pipeline: write in single-beat 2-5 s shots; for each, specify lens/move/light/palette/texture/idle beats; restate full context per prompt; plan 4+ takes per shot; run a per-shot realism checklist; composite real product/text; finish with upscale/grain/grade/sound.

### Gaps
- No reliable sources retrieved on Puma's or Heinz's AI campaigns (Heinz "A.I. Ketchup", 2022, was a still-image DALL-E campaign, not video; not verified in this session). No first-hand Accetturo statements on grain/handheld prompting were found.
