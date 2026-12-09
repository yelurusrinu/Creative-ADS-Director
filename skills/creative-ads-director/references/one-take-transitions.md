# One-take method and transition library

Load at: step 17 (seam plan), step 20 (motion prompts), step 24 (finish).

A one-take is an option, not the house default: use it only when the idea lives in continuous time and a continuity anchor can hold across every seam; otherwise use locked tableau vignettes (`house-style.md` H2).

A one-take is continuous **to the viewer**, not literally uncut. Even the famous oners hid joins: Honda "Cog" was two takes stitched (no studio was long enough); Epic Split digitally removed its safety rig; Old Spice was one real take after ~36–37 attempts over three days. An AI one-take is a **keyframe ladder**: 3–6 segments of 5–8 s, joined where motion blur, an occluder or a flash hides the seam.

## Why oners work in ads

| Reason | Detail |
|---|---|
| Authenticity proof | "No tricks" becomes a product claim (Cog's engineering, Volvo's steering) |
| Suspense | Viewers keep watching to see whether the chain breaks |
| Brand through-line | The product never leaves the frame → fixes misattribution |
| Lived time | Matches Wood's right-brain evidence |
| Weakness to design out | A slow, beautiful opening wastes the 1.5 s that decide a Reel → start in motion at the most arresting point, product in frame |

Every oner has **one continuity anchor** that never leaves the screen: a person (Old Spice), a camera path (FPV "Right Up Our Alley", 87 s), an object (Masterpiece's bottle) or a causal chain (Cog). No verified Indian one-take or FPV-oner ad surfaced in the research — an open lane.

## The 11-step oner method

| Step | Action | Check |
|---|---|---|
| 1 | Pick the continuity anchor: camera travel, character, product relay or chain reaction | Never leaves the screen |
| 2 | Write the one-line journey: "we travel from X to Y, and the product is why we get there" | Ends on the product hero frame |
| 3 | Sketch the path (floor plan or world map); mark 3–5 zones and each join K1…Kn | Every join has a library device |
| 4 | AV script: timecode, action, camera verb, speed, sound bridge per segment | Segments 5–8 s; turn at 65–75% |
| 5 | Reference pack: character sheet; product at close, mid, wide + label detail; style frame (palette, light direction, lens) | One reference set for all segments |
| 6 | Generate keyframes K0…Kn as stills, same lens, light and grade; compose the occluder or blur state into both sides of each join | Each adjacent pair reachable by one plausible move |
| 7 | Generate segments with first/last frame (or a motion-reference video for FPV); restate setting, subject and move in every prompt; keep product motion low | One camera move per segment |
| 8 | Draft-resolution tests, several takes each | Budget ~20–25 generations per keeper (Kalshi: 300–400 gens → ~15 clips) |
| 9 | Join inside blur/occluder frames; speed-ramp across joins; one continuous sound bed with a hit at each seam | — |
| 10 | Fix label warps, match grade across segments, upscale | Product matches the real SKU |
| 11 | Watch at 1× on a phone with sound | Any background jump without blur or occlusion is a visible cut → regenerate or move the join |

Drift accumulates along chains: **re-anchor every 2–3 segments** with a fresh reference-conditioned keyframe instead of re-using a frame extracted from a generated clip (each extraction compounds artifacts). Use **extend** for organic travel with no fixed destination; use **first/last frame** where the clip must land on a designed hero frame; hybrids often work best.

## Transition library (14 devices)

Every hidden cut exploits a moment the eye can't register a frame change: motion blur, a full-frame occluder, or continuity of shape, action or colour. Match direction, speed, exposure, colour and texture on both sides, plus a sound bridge. Prompt patterns are constructed from tool guidance — **test per model**.

| # | Seam | How it hides the join | Best use / sectors | Segment-end prompt → next segment-start prompt |
|---|---|---|---|---|
| 1 | Whip pan | Motion blur, same direction and speed both sides | Jumping vignettes; before/after (apps, QSR, D2C) | "camera whip-pans fast right, heavy motion blur" → start frame is a blurred streak; "settles from a fast whip pan right into [scene]" |
| 2 | Object wipe / occlusion | Foreground object fills the frame | Time or place change; product passing the lens | "a [bus/person/bottle] crosses close to the lens, filling the frame" → same occluder clearing to reveal [new scene] |
| 3 | Match cut (shape/action/colour) | Same shape, same frame position | Product as motif: lid → moon → clock (food, beverage, jewellery) | "camera holds centred on circular [A], same size and position" → "centred circular [B]" |
| 4 | Morph | Continuous transformation | Ingredient → product; evolution (fragrance, food, auto design) | First = A, last = B at identical framing; "A smoothly morphs into B, slow push in, same lighting" |
| 5 | Zoom-through / portal | A texture fills the frame and becomes the next world | Into a screen, window, label, bubble (tech, beverages, travel, apps) | "camera pushes forward through the [window/screen/bubble] into [world], continuous forward motion"; last frame = new world wide |
| 6 | Push into eye / lens | The pupil goes black as an occluder | Character imagines a world (education, travel) | "extreme push-in into the pupil until black" → "emerging from darkness into [world]" |
| 7 | Light flash / flare | Overexposure as occluder | Energy, reveals (drinks, tech, festive) | "a bright flash blooms to white" → start from near-white |
| 8 | Barrel roll | Rotational blur | FPV energy, flipping worlds (sport, youth) | "camera barrel-rolls 360° clockwise while flying forward"; match roll direction next segment |
| 9 | Relay hand-off | Tracked object stays continuous while the world changes | Product passed between people or worlds (beverages, payments, gifting) | "the [product] is passed hand to hand, camera tracks it closely as the background becomes [B]" |
| 10 | Scale shift | Macro → world or world → macro | Ingredient → kitchen → family (food, beauty, home) | "macro of [droplet/grain], camera pulls back continuously to reveal [kitchen/city]" |
| 11 | In-camera set change | The set moves while the camera tracks a character | Presenter one-take with dialogue (insurance, fintech, D2C founder) | "continuous tracking shot, the set behind him slides away revealing [B]; he keeps walking and talking" |
| 12 | FPV thread-the-gap | Passing a doorway or gap is natural occlusion | Real estate, hospitality, retail, showrooms | Seedance motion reference of an FPV path, or "FPV drone flies fast through the open door, low over [floor], rises over [counter]" |
| 13 | Pull-back reveal | No join: one move reveals scale | Capability proof, endings (auto, insurance, B2B) | "starts tight on [face/detail], camera slowly pulls back and rises to reveal [scale]" |
| 14 | Parallel match frame | Twin keyframes, identical composition, two states | Day/night, before/after, with/without (apps, cleaning, home) | Generate twin keyframes in the same composition; cut on a sound beat |

Precedents: Honda "The Other Side" (two films framed shot-for-shot, switchable with continuous sound) = the start/end-frame principle; Guinness "noitulovE" (continuous CG regression, storyboarded by graphic-novel artists) = AI morphs.

## Seam plan table (step 17 output)

```
Seam | Out of (last frame)          | Into (first frame)          | Device (#) | Camera move across seam   | Sound on seam
S1   | K1: ...                      | K1 (same still)             | 13 pull-back | dolly out, constant speed | pour fizz continues
```

## Continuity rules

| Rule | Detail |
|---|---|
| Direction and speed | Camera direction and speed match across every seam |
| Light | Direction and colour temperature match at every seam |
| Screen direction | Product travelling left→right keeps doing so |
| References | Product reference on every generation; character sheet on every generation with a person |
| Sound | One continuous bed; SFX land on seams to sell them |
| Trim | Remove 3–8 frames either side of a seam to cut model "settling" motion (synthesis) |
| Grade | Grade the whole timeline at once at the end |

## Tool capability notes (check before every job — versions change monthly)

| Capability | Tools | Source / tag |
|---|---|---|
| Accept first **and** last frame (API test, Sep 2026) | Veo 3.1; Seedance 1.5 Pro, 2.0, 2.5; Kling 3.0 and O1; Hailuo 3; Wan 2.7 and 2.2 KF2V; FLUX 3 video; LTX 2.5; Luma Ray | Mervin Praison test |
| First frame only on those endpoints | Runway Gen-4.5, Kling 2.6, Hailuo 2.3, Wan 3 — but Artlist lists Kling 2.6 Pro with start+end, so support differs by platform (verify per platform) | Mervin Praison; Artlist |
| **Trap** | Passing two frames to a first-frame-only endpoint silently ignored both images and still billed the clip | Mervin Praison |
| Keyframe trade-off | First/last frame keeps composition stable but reduces motion; LTX drifted far more than others | Mervin Praison |
| Lens-switch risk | First and last frames that differ too much cause an actual cut | Kling docs |
| Pairing advice | Keep paired frames close in colour, style, light; ~5 s for dynamic transitions; same image as first and last = loop | Higgsfield (vendor) |
| Loop flag | Only Luma Ray has a native loop flag, not combinable with an end frame | Mervin Praison |
| Extension | Veo 3.1 scene extension grows a clip from its final second to a minute+, only for Veo-generated clips; labelled experimental | Google |
| Multi-reference | Seedance 2.0 accepts up to 3 video, 9 image, 3 audio references and can copy a reference video's camera path (FPV) | Scenario |
| Exotic moves | Snorricam, bullet time, crash zoom, dolly zoom more reliable as Higgsfield presets or reference clips than text | Higgsfield |
| Clip length | Most models ~4–15 s (Veo 3: 8 s); claims of 15–30 s single takes unverified | NPR; Dreamina (verify) |

## Starter tool stack (Dec 2026, verify versions)

| Job | Options | Note |
|---|---|---|
| Keyframes | Nano Banana (Gemini), GPT Image, Seedream, Midjourney, Flux, Krea | Pick whichever keeps the product most faithful with a reference image |
| Video, chained segments | Kling 3.x, Seedance 2.x, Veo 3.1, Hailuo, Runway, Higgsfield | Confirm first/last-frame support per platform |
| Realism + native audio | Veo 3.x | ~8 s clips |
| Upscale | Topaz, Magnific, Krea enhance | Deliver ≥1080×1920 |
| Voice, SFX | ElevenLabs or similar | Commercial licence; never clone a real voice without consent |
| Music | Commissioned original or Meta Sound Collection; licensed sync + master only if budgeted | General Instagram music library is not for brand use (Zee v. Nykaa 2026); see `sound.md` |
| Edit, captions, grade | CapCut, Premiere Pro, DaVinci Resolve | Grade whole timeline at once |

Starter kit: one image tool + one video tool + one editor + one music source. Master that before adding tools.

## Failures and fixes

| Failure | Fix |
|---|---|
| Product label melts or warps | Start from one sharp, evenly lit, front-facing pack image; limit rotation to ~15°; lower motion intensity; generate several takes (DomoAI, vendor) |
| Dense or foil label | Animate the world around the product, not the product; re-project the label in post (Segmind "Fine Structure") |
| Exact label text wrong | Text can't encode a label → image-to-video from a multi-distance reference pack is mandatory (Magic Hour); fix in post |
| Artifacts from references | Conflicting references cause artifacts → remove one (invideo) |
| Camera stops then restarts at a seam | "constant speed, motion continues from first frame"; speed-ramp across the join in edit |
| Colour jump at a seam | Match the grade of the end frame before using it as the next start; re-anchor with a fresh keyframe |
| Scene teleports mid-clip | Shorten the clip; keep first and last frames closer; one move only |
| Faces drift between segments | Character sheet on every generation; faces mid-frame and medium-wide; avoid fast head turns; re-anchor every 2–3 segments |
| Uncanny lip-sync | One short line in a medium shot; mouth partly occluded; brand name in VO |
| Motion too fast warps / too slow doesn't read | Use speed words ("slow and deliberate", "moderate pace"); test one variable at a time (Kling) |
| Orbit wobbles | Define centre and arc: "90° clockwise orbit around [product]" (Luma) |
| Visible cut on phone | Move the join into a blur or occluder frame, or regenerate |

Truth rule from food styling (Campbell's marbles-in-soup case, 1968): styling may enhance but may not misrepresent the product.
