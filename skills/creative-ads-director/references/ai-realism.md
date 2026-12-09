# AI realism: what fails, what to script around, how to finish

Load at: step 13 (realism pass), steps 18–20 (kit and prompts), step 21 (dailies QC), step 24 (finish), teardown of AI ads.

Snapshot as of Dec 2026. Models change every few months (Veo 3 → 3.1, Sora → Sora 2, Kling 2.x → 3.0, Seedance 1 → 2.x); most sources are vendor or creator blogs, not benchmarks. Re-test the riskiest shot on the model you will actually use before locking the script.

## Failure modes (highest risk first; ranking is synthesis)

| # | Failure | Evidence |
|---|---|---|
| 1 | Readable text, labels, logos generated in frame | Text is rendered as texture: "you will eventually ship something misspelled" (Genyad); "similarly unreliable" (TheTechTrends, Sep 2026). One Aug 2026 view says signage is "largely solved" on flagships (search summary only) |
| 2 | Exact product shape and packaging | The model renders "the idea of your product", not your product (Genyad) |
| 3 | Liquids, pouring, splashes, condensation forming | "Anything involving real contact between objects, liquids, cloth, or bodies is prone to visible errors" (TheTechTrends) |
| 4 | Hand–object contact (opening, gripping, peeling, typing) | "Hands remain a well-known weak point across nearly every model"; Kling's own limitations list hands (TheTechTrends). Disputed for held static shots |
| 5 | Temporal drift: face, wardrobe, product over a clip or between clips | "Single biggest technical bottleneck" (TheTechTrends); identity "holds for two or three seconds and then drifts"; 2–3 s is "the reliable zone" (Genyad). Emami DermiCool 2025: main character changed every shot |
| 6 | Multi-person physical contact (hugs, handshakes) | Contact category above |
| 7 | Lip sync and micro-expressions | "Improved but micro-expressions still feel slightly off"; native audio drifts once trimmed (TheTechTrends) |
| 8 | Weight and physics | Coca-Cola 2025 trucks "glided without weight" (LBBOnline); physics is "the loudest tell" |
| 9 | Real landmarks and places | Sprite 2026 India city film reportedly put Sydney Harbour Bridge in a Kolkata frame (First December Films) |
| 10 | Background crowds with visible faces; fast action and sport | Synthesis from the contact and drift findings |

Google's Veo guide: some advanced camera angles and lenses are "not officially supported"; keep evolutions "subtle for short clips". Longer viewing raises detection of fakes 58% → 75% (Berkeley/Farid lab, CVPRW 2026), so shorter shots hide more.

## Safe vs risky shots

| Safe — write freely | Risky — write around |
|---|---|
| Establishing, landscape, aerial | Close-up hands manipulating product |
| Atmosphere: weather, light through windows, slow steam | Pouring, drinking, eating close-ups |
| Slow push-in on a static product hero (image-to-video from the real packshot) | Label or on-screen text reveals; product rotating 180°+ |
| Medium/wide people doing one slow action (walk, look, turn, smile) | Two people touching, hugging, shaking hands |
| Reaction shots without speech; silhouettes; backlit figures | Long dialogue takes; on-camera Indian-language speech |
| Fantasy and the impossible (talking animals, scale shifts, surreal transitions) | Recognisable landmarks; crowds at mid-distance |
| Slow motion on simple subjects | Sports and fast action; recreating real people or brand history |

India evidence (First December Films, a production house; self-reported): generated animals, multiplied people and de-ageing were praised; replacing actors, food, history or landmarks drew criticism. Agoda "What A Save" (2026) shot live with dummy props so generated animals took real light; Steadfast "Don't Look Up" (TBWA\Lintas) composited generated rats into live action and won Cannes Bronze with no review mentioning AI.

## Scripting-around rules

| # | Rule | Source |
|---|---|---|
| 1 | **One action per shot, 2–5 s.** Overloaded clips rush or drop elements | Prompt Architects; Genyad |
| 2 | **Cut before contact.** Cup reaches lips → cut to the reaction | Synthesis from contact failures |
| 3 | **Show results, not processes.** Glass already full, condensation already there, bottle already open | Synthesis |
| 4 | **Real packshot composite.** Product via image-to-video from a real photo, small camera move (an orbit forces the model to invent the back); hero packshot and end card composited from real assets | Genyad |
| 5 | **All text in the edit.** Copy, prices, legal, logo, supers; never in the prompt; avoid moves that bring pack copy into focus | Genyad |
| 6 | **Faces medium.** Keep faces medium or distant unless the shot is the hero and the budget allows many takes; no peak-emotion close-ups (crying, laughing hard) | Genyad; synthesis |
| 7 | **Speech VO-led.** None of the cited native lip-sync language lists include Hindi, Tamil or Telugu → record real VO; keep speakers off-camera, back-to-camera, mouths hidden or in wide shots | TheTechTrends; 3DAI Studio (secondary) |
| 8 | **Cut, don't extend.** Plan more, shorter coverage so the editor can drop failures | Genyad; Accetturo ("cut around the messy sections and keep the gold") |
| 9 | **Real hands for hero handling.** Film hand–product inserts live, or keep hands small | Genyad |
| 10 | **Cast real children (live action) or keep them off-screen; never AI-generated children.** Child-centred insights stay usable that way. No emotionally manipulative scenarios | Toys"R"Us ("ghoulish"); Ole Miss (faked emotion feels deceptive) |
| 11 | **Verify every place and detail** that claims to be real | First December Films |
| 12 | **Motivate the AI.** Use it for the impossible, scale or fantasy, or make it invisible craft; never to replace something real the brand depends on | Ole Miss (Choi & Magee 2026); First December Films |

**One-take adaptation:** a oner here is a chain of 3–5 s single-beat segments. Put contact moments inside a seam (occluder, whip, cutaway at the moment of contact) and start the next segment on the *result state*. Product stays static in frame and is tracked/composited in post.

## Realism prompt recipe

Unspecified detail defaults to the most probable, average option; "cinematic" steers nothing (Prompt Architects).

```
[lens, e.g. 35mm / 85mm portrait] + [ONE camera move or locked, documentary framing]
[subject: casting string from the continuity bible] doing [ONE action], [its physical consequence]
[idle beats: blinks, breath, weight shift, glance]
[setting: class register + 3 named signs of wear]
[ONE physical light source + direction + colour temp, same wording every shot]
[palette: 3–5 named colours, muted, natural]
[stock/texture: e.g. Kodak Vision3 500T feel, fine grain, natural skin texture with pores, fabric weave]
[imperfection: slightly off-centre framing, natural clutter]
vertical 9:16. Negative field: [list, no "no"/"don't"]
```

| Rule | Source |
|---|---|
| Name one concrete reference (stock, lens, documentary tradition) and keep it for the project | Prompt Architects |
| Name 3–5 palette colours to keep the palette stable | Attributed to OpenAI's Sora 2 guide (via Prompt Architects) |
| Vivid colours signal "AI-made" | TUM/Columbia/HBS |
| Describe each action's consequence (liquid sloshing, fabric settling late) | Prompt Architects |
| Default with no camera instruction is a centred near-static medium shot | Prompt Architects |
| Negatives as a list in the negative field, not "no walls" | Google Veo guide |
| Dialogue as a separate labelled block, speaker + line, sized to the clip | Veo guide; Sora 2 cookbook (second-hand) |
| Restate setting, characters and tone in every prompt; batch ~5 prompts | Accetturo (Kalshi) |
| Render batches of four; change one or two settings at a time | Prompt Architects |
| Acting: small physical behaviour, not emotion labels ("half-smile, glances down, exhales through nose", not "overjoyed") | Synthesis |
| Consistency tooling: Kling 3.0 multi-shot "Elements"; Seedance 2.0 multi-reference (secondary blogs, verify) | 3DAI Studio; Unifically |

Anti-gloss line to append: `natural muted palette, motivated practical light, natural skin texture with visible pores, no beauty retouch, no skin lightening, fine film grain, slight handheld drift`.

## Post pipeline

| Order | Step | Notes |
|---|---|---|
| 1 | Select | Overshoot 10–25×: Kalshi ~300–400 generations for 15 clips (~4–5% yield); Coca-Cola 2025 used thousands of segments for 90 s |
| 2 | Clean | Remove warps; trim settling frames |
| 3 | Upscale | Before grain and grade; grading first bakes in AI sharpness (Invideo, vendor). Topaz (Astra/Starlight) commonly used; dual-pass: clean at 100%, export ProRes 422 HQ, upscale separately (Kiran AI Studio) |
| 4 | Soften | Take off AI over-sharpness |
| 5 | Grain | 35mm-style overlay 20–40% opacity; Topaz grain ~40 often better than default 50; grain dithers residual temporal artefacts (vendor) |
| 6 | Grade | Whole timeline at once; protect skin (see `production-design.md`) |
| 7 | Composite | Real product, logo, text, price, legal — AI footage never carries brand-critical pixels |
| 8 | Sound | Room-tone bed; anchor every sound to a visible action (see `sound.md`) |
| — | Interpolation | No 2026 source; can introduce warping — use sparingly |

## Per-shot realism QC (adapted from First December Films' twelve-point check for Air India)

Hands · eyes · weight · background people · skin and fabric texture · light direction match · morphing/drift · text artefacts · product and label match · landmark/place accuracy · continuity state (liquid level, wardrobe, props) · lip sync (if any). Air India 2026: ~100 shots in 102 s mixed with licensed stock; 7.5M views in three weeks, none of the top 50 comments mentioning AI (producer's claim).

## Audience detection and disclosure

| Finding | Source |
|---|---|
| People detect AI video at about chance: 52.4% (Maastricht, n=109); 50.7% video-only (CACM 2024, n=1,276) | Academic |
| Syracuse/Ipsos (May 2026, 10 paired ads, 3,000 US): only 13% confident an AI ad was AI (same 13% for human ads); human ads +11 on sales-validated effectiveness, AI ads −5 | Syracuse Newhouse |
| AI did best on straightforward product briefs, worst on storytelling, emotion and point of view | Syracuse/Ipsos |
| AI ads match or beat human ads only when they don't look AI-made; AI ads perceived as human had higher CTR than both; ~59% of AI ads perceived as possibly human (16bn+ impressions) | TUM/Columbia/HBS |
| Even high-quality AI ads produced weaker memory activation (EEG); AI ads called "annoying", "boring", "confusing" | NIQ (Dec 2024) |
| Disclosure: mostly lowers perceived authenticity and trust, strongest for high-involvement products; one sensory-product study found no label effect; one found a positive effect; labels raise intent via novelty and lower it via authenticity | 2025–26 papers (abstracts; effect sizes unverified) |
| Disclosing AI models in body-positivity ads lowered attitudes and intent | SMU |
| AI works when there is an "AI-ad theme match" and a clear reason for AI | Ole Miss (2026) |
| Harris Poll (Cannes, June 2026): 73% less likely to trust an ad they suspect is AI | Via First December (secondary) |

Reading: aim for "doesn't read as AI", not "undetectable". The penalty attaches to perceived AI-ness, emotional thinness and AI replacing something real.

## India comment evidence (First December Films; production house, self-reported)

| Finding | Detail |
|---|---|
| Volume | 111 Indian films made fully or partly with gen-AI, Jan 2024–12 Oct 2026 |
| Real person central vs not | Top comments mention AI 2.3% of the time when a real person is central vs 14.8% when not |
| Tata Gluco+ (2025, all frames AI incl. actors) | 26 of 50 most-liked comments mention AI, 22 negatively |
| Criticised | Hyundai India (AI recreated 30 years of brand history); Tata Simply Better (AI food for a purity claim); Bajaj (AI Gandhi "endorsement"); CRED AI film called "grotesque" (afaqs) |
| Praised | Agoda (live plates), Air India (hybrid with stock), Ageas Federal (de-aged Sachin), Swiggy Instamart (AI as the joke) |
| Cost | AI TVC ~₹4–12 lakh vs ~₹25 lakh live action (vendor) |

Highest Indian backlash risk: AI replacing real people, real food or real brand heritage. Hybrids with real talent attract little AI comment.
