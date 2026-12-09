# Art direction: the one image, the system, text on video, and AI imagery

Load at: step 9 (the one-glance image for each idea), step 15–16 (vision and art direction in the treatment), step 18–19 (look block, keyframe prompts), step 21 (dailies: review like an art director), step 24 (finish: supers and safe zones), teardown mode. Sets, casting, wardrobe and skin-tone grade: `production-design.md`; prompt formulas: `ai-prompting.md`, `ai-realism.md`; pixel safe zones: `reels-attention.md`.

Source: `research_notes/Creative director craft/art_direction_social.md`. Legacy tags: **[PRIMARY]** brand, agency, tool docs or awards body · **(vendor)** · **[UNVERIFIED]** · **(synthesis)**; convert with the legend in `SKILL.md`.

## 1. One image, one glance

The canonical cases share one mechanism: a single image or device carries the whole idea, and the brand is coded so strongly into colour, shape or product that the logo becomes optional.

| Case | The image does what the copy can't |
|---|---|
| VW "Think Small" (DDB, 1959–60; AD Helmut Krone) | A tiny car on an empty page: the negative space *is* the argument |
| The Economist (AMV / David Abbott, from 1988) | Full red field, logo in the corner, one line of white type; "unbelievably well branded" (Dave Dye) |
| Heinz "Pass the Heinz" (David Miami, 2017; D&AD Graphite) | Fries and burgers with no ketchup: the absence creates the craving |
| McDonald's "Iconic Stacks" (Leo Burnett London, 2020) | Ingredient lists stacked in brand colours and Helvetica, no logo: the type is the product |

**Tests (synthesis):**
- **Visual idea test.** Delete the headline: does the image still say something? Delete the image: does the line still work alone? A strong piece answers yes, then no.
- **One-glance test.** At thumbnail size, in under a second, can you tell what it is, whose it is, and what's odd about it? Apply it to the Reel's first frame, the 4:5 still, the cover frame and carousel card 1.
- **Logo-optional is earned.** Only brands with famous colour, shape or product can drop the logo. Everyone else keeps a distinctive asset visible by 1.5–2 s (`what-matters-most.md`).

For the idea step, write each idea's **one-glance image** in one line: the frame that carries the idea with no sound and no text.

## 2. Visual metaphor

A metaphor works because it is incomplete and the viewer fills the gap (Phillips & McQuarrie typology: juxtaposition → fusion → replacement). Visual figures lift recall and liking without needing directed attention (McQuarrie & Mick 2003), which suits a scroll feed. Two cautions: the benefit fades for viewers who lack the cultural reference, so check metaphors per region and language; and the house style's strange rule should ideally be a **literalised metaphor** for the benefit (`house-style.md`, H1 and H7), never spectacle for its own sake (`creative-devices.md`).

## 3. A system without sameness: fix 2–3, vary 1

Long-running systems fix two or three variables and let one change every time **(synthesis from the cases)**:

| System | Fixed | Varies |
|---|---|---|
| Amul topicals (daCunha, since 1966; girl designed by Eustace Fernandes) [PRIMARY: Amul] | The girl (polka-dot frock, ribbon), "Utterly Butterly Delicious", the pun format | The news topic, several times a week |
| The Economist | Red field, logo placement, white type | The line |
| McDonald's no-logo OOH | Brand colours, Helvetica, the product as type or crop | The product and the joke |
| CRED | A named design language (NeoPOP, then Charcoal) as the guardrail; "spark joy" (Head of Design) [PRIMARY: CRED Design] | The execution inside the language |
| Fevicol (~30 years) | The "bond that won't break" grammar, held by one creative custodian | The situation |

Rule for a campaign of Reels: fix the palette (HEX), one framing or character, and the type treatment; vary the situation. In motion, colour grading is the fixed palette: the same LUT, contrast curve and skin rendering across every Reel in the campaign (inference; no study found).

## 4. Text on video

| Rule | Detail |
|---|---|
| Overlay length | ≤6 words per overlay; anything longer goes in the caption field (rule of thumb [UNVERIFIED]) |
| Image text | Meta dropped the 20% text penalty in Sept 2020 but is still quoted saying images with <20% text perform better; text-based logos count as text (secondary quote) |
| Safe zones | Keep text, logo and product inside the Reels safe zones and off the lower-right rail (`reels-attention.md`, canonical) |
| Placement | Headlines and captions in the central band (~14–65% of height) **(synthesis)** |
| Legibility | High contrast: type on a solid shape, or stroke + shadow; hold each line long enough to read twice; one brand type family, at most two weights |
| Kinetic type | Only when the words themselves are the joke or claim; otherwise it competes with the picture |
| Generated text | Never: all text, supers, logos and legal are added in the edit (R11) |

Meta's Reels pattern as relayed by Adobe **(vendor)**: 9:16, sound on, inside safe zones, plus at least one extra element (people, text overlay, VO, lo-fi, early hook).

## 5. Art-directing AI imagery

### Prompt skeleton (synthesis from the Google Nano Banana guide [PRIMARY] + AD craft)

Write it as prose, in this order: **subject → action → setting → composition → style**, then the specs.

| # | Part | Write |
|---|---|---|
| 1 | Idea | The single-minded visual, one line |
| 2 | Subject + action | Who or what, doing one thing |
| 3 | Setting | The named place and hour from the geography lock |
| 4 | Composition | Where the subject sits and where the copy space is for 9:16 or 4:5 ("cup in the left third, clean space top-right for the super") |
| 5 | Camera | Shot size, angle, lens in photographic terms ("85mm portrait from a distance", "macro", "low angle"), never "cinematic" |
| 6 | Light | Each source named, with direction and colour temperature ("hard afternoon daylight through ochre cotton curtains from camera-left, ~4500K") |
| 7 | Palette | Exact HEX values for brand and set colours, not adjectives |
| 8 | Texture | Grain, film stock, real fabric, pores |
| 9 | Text | "No text" (all text goes in the edit) |
| 10 | Avoid | "airbrushed skin, HDR, CGI sheen, stock-photo posing" (Google's list) + the project's Avoid lines |
| 11 | References | Each labelled by number and role, with what **not** to copy |

Edits: one change per turn, ending with a keep clause ("keep everything else unchanged").

### Locking a look

| Tool route | What it does | Tag |
|---|---|---|
| Midjourney `--sref` | Captures a reference's visual vibe; codes are reusable; multiple srefs can combine | [PRIMARY] docs |
| Krea style training | ≥3 same-style images → reusable style; branding agent keeps logos and colours, but outputs can alter text or proportions, so check against originals | (vendor) |
| Adobe Firefly Custom Models | Trained on 10–30 brand-approved images per style or character; enterprise-gated per one help page | (vendor) |
| Brand kits in connected tools | Assets, rules, fonts, validation | (vendor) [UNVERIFIED] |

### Avoiding the generic AI look

The generic AI look is itself a brand risk: Coca-Cola's AI "Holidays Are Coming" (2024) and its 2025 follow-up were called "soulless" and drew boycott calls, though System1 reportedly scored the 2025 ads highly and no business harm is evidenced. Audiences punish visible AI artifice most in emotional and nostalgic categories (inference). So: start from a visual idea, not a pretty render; specify imperfection and texture; use real optics and a real-world light logic; lock a style reference; keep faces and proof real (`house-style.md` H5 and the soulless check, `ai-realism.md`).

## 6. Reviewing outputs like an art director (dailies, step 21)

| Check | Pass if |
|---|---|
| One-glance | At thumbnail size the idea and the brand read in under a second |
| Brand assets | Logo, type, colour exact against the originals (tools drift); packshot is the real composite |
| Composition | Subject and product inside the safe band; copy space survives the platform UI |
| Light logic | One motivated source; no phantom lights or mismatched shadows |
| Anatomy and physics | Hands, faces, contact, liquids, text: no artefacts (`ai-realism.md` per-shot QC) |
| Palette and grade | Matches the HEX palette and LUT of the look block |
| AI gloss | No CGI sheen, airbrushed skin or stock posing; grain and texture present |
| Series | Fixed elements identical to the rest of the campaign; only the planned variable changed |
