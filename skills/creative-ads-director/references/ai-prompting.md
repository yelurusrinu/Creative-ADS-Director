# AI prompting: consistency kit, keyframes, motion

Load at: steps 18–20. Art-director prompt skeleton and style references: `art-direction.md`. Realism recipe, safe shots and post pipeline: `ai-realism.md`; continuity bible: `production-design.md`.

## Wording rules (from tool guides)

| Rule | Source |
|---|---|
| Components: subject, action, scene, camera, lens, style, temporal effects, audio, negatives | Veo guide |
| Write negatives as a plain list, without "no" or "don't" | Veo guide |
| Advanced lens/angle terms give variable results — keep them simple | Veo guide |
| Speed vocabulary: "ultra-slow motion", "slow and deliberate", "moderate pace", "quick snap" | Kling guide |
| Compound moves ("pan right while tilting up") are harder; change one variable per test | Kling guide |
| Too fast warps; too slow doesn't read as motion; orbits need a centre and an arc ("90° clockwise") | Luma |
| Order: subject → action → camera → style → constraints | Seedance guides (via Luma) |
| Name the move; never "cinematic camera" or "dynamic" | Seedance guides |
| Describe every shot "as if the model has no context" — but in a one-take, continuity travels through the frames, not the words | Kalshi (NPR) |
| One action and one camera move per segment | Directing checklist |
| Never ask the generator for on-screen text, logos or supers — add them in edit | Genyad; convention |
| Never generate the hero packshot; composite the real pack | `ai-realism.md` |
| Dialogue in a separate labelled block (speaker + line), sized to the clip; Indian-language lines recorded as real VO instead | Veo guide; `ai-realism.md` |
| Skip adjective piles ("beautiful, stunning, amazing") — they dilute the prompt | Convention |

Helpful words: realism — "shot on cinema camera", "natural skin texture", "subtle film grain", "practical lighting"; polish — "studio product lighting", "rim light", "specular highlights", "condensation droplets"; continuity — "single continuous shot", "constant speed", "motion continues from first frame".

## Consistency kit (step 18) — build before any shot prompt

### Product lock (paste into every keyframe)

```
PRODUCT LOCK: [brand] [product name/SKU], [shape and size], [material/finish],
[cap/lid], [label layout: logo position, colours, text colour], [exact colours, hex if known].
Must match the attached packshot exactly. Label facing camera when hero.
Reference images: packshot front, 3/4, close label detail, in-hand scale.
```

### Character sheet (one per human role)

```
Character reference sheet, same person in four views: front, three-quarter, profile, full body.
[age range], [build], [face features], [hair exact], [wardrobe exact with colours],
[one behaviour/texture note], neutral grey studio background, even soft lighting,
photorealistic, natural skin texture, consistent identity across all views.
```
Consent flag: synthetic person (no real likeness) / licensed real person (consent on file).

### Look block (paste into every keyframe)

```
LOOK: [location], [time of day], [key light source + direction], [fill/rim],
[lens family, e.g. 35mm and 85mm, spherical], [depth of field], [palette with hex],
[grade], [texture: subtle film grain | crisp commercial], vertical 9:16.
```

### Kit checklist

| Item | Done when |
|---|---|
| Packshot references (close, mid, wide, label detail) | Attached to every generation |
| Character sheets approved | Faces stable across 3 test stills |
| Look block | Same text in every keyframe prompt |
| Screen direction note | e.g. "bottle travels left → right" |
| Sector AI risk list | Converted into each prompt's Avoid line |

## Keyframe (image) prompt — formula

```
K0n — [beat name], [time]
[shot size] + [angle] of [subject doing one action], in [setting restated in full],
[lens / depth of field], [named lighting setup], [grade / palette],
[product lock], [characters by sheet name], photorealistic, vertical 9:16,
subject centred in safe band, clear space top and bottom for the platform UI.
Reference images: [packshot], [character sheets], [previous keyframe for continuity].
Avoid: warped label, extra fingers, text artifacts, [sector-specific risk].
```

Rules: same lens, light and grade on both sides of a join; compose the occluder or blur state into both keyframes at a seam; re-anchor every 2–3 segments.

## Motion (video) prompt — per-shot formula

```
C0n — [start K0n] → [end K0m] — [length] s — [model/mode]
[shot size] + [angle] of [subject doing one action], in [setting restated in full],
[ONE camera move + speed word + direction + target],
[lens / depth of field], [named lighting setup], [grade / palette],
[slow motion only for product physics], vertical 9:16, subject centred in safe band.
Keep unchanged: lighting, colours, product shape and label, character faces and outfits.
Audio: [hero SFX], [ambience], [line of dialogue if any].
Avoid: warped label, extra fingers, text artifacts, scene change, new objects, [sector risk].
```

| Field | Rule |
|---|---|
| Start/end frames | Name them; confirm the platform accepts an end frame (see `one-take-transitions.md`) |
| Camera move | Exactly one, with a speed word, direction and target |
| Product motion | Low; animate the world around it |
| Audio line | Only if the model generates audio (e.g. Veo); otherwise note for post |
| Takes | Plan several per segment; draft resolution first |

## Model/mode column values

| Value | Meaning |
|---|---|
| I2V-FL | Image-to-video, first + last frame |
| I2V-F | Image-to-video, first frame only |
| EXT | Extend from previous clip's final second |
| REF | Reference-to-video (character/product references, or motion-reference video) |

## Per-sector Avoid lines (examples)

| Sector | Avoid |
|---|---|
| Beverages | warped label, misspelled logo, liquid defying gravity, wrong bottle shape |
| Food | oversized portions, extra inclusions, plastic sheen |
| Auto | unbelted occupants, motion blur implying speed, wrong-side driving |
| Fintech/apps | readable balances, return figures, fake regulator marks |
| Beauty | poreless skin, altered skin tone, visible "after" result |
| Any human | extra fingers, face morphing, real-person likeness |
