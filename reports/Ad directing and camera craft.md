# Direct AI Reels by engineering feelings first

Great ads are directed backwards from a feeling: the director first engineers a situation built on an observed human truth, makes the product the cause of the turn, and only then picks the camera, light, sound and cut that make that feeling land. Camera craft is a vocabulary of emotions with a small evidence base and a large body of convention. A low angle makes people look **stronger and more active** ([Kraft 1987 via Baranowski & Hecht](https://experimental.psychologie.uni-mainz.de/files/2024/06/2018BaranowskiHecht_Camera_Angle.pdf)). Faces shot from about 2 ft are judged **less trustworthy, competent and attractive** than the same faces from about 7 ft ([Bryan, Perona & Adolphs 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3448657)). Slow motion makes actions look **more deliberate** ([Caruso et al. 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4995977)). Everything else (push-in means "this matters", handheld means "real", backlight means "fresh") is practitioner consensus. The acclaimed canon, from Old Spice and Epic Split to Cadbury "Cricket" and CRED's Dravid spot, pairs one camera engine (oner, locked frame, match cut, pull-back) with one story engine (fake-out, persona flip, escalation). Its shot lengths sit at two extremes: single takes, or montage at about 2 seconds a shot. Even the purist "one-take" ads hid joins: Cog was two takes stitched together ([Snopes](https://www.snopes.com/fact-check/cog/)), and Epic Split digitally removed its safety rig ([Wikipedia](https://en.wikipedia.org/wiki/The_Epic_Split)). That is exactly how an AI one-take should be built: a ladder of 3–6 keyframed segments of 5–8 seconds each, joined where motion blur, an occluder or a flash hides the seam. This report turns that craft into rules, cheat sheets, templates and a transition library for a sector-aware Claude skill. It builds on the earlier scripting report (*AI ad scripting by sector*), which covered ad psychology, Reels attention and sector red lines; those findings are referenced here, not repeated.

## Great ads start from an observed truth, and the camera comes last

### Situation engineering: observe, exaggerate sincerely, let the product turn it

The most consistent lesson from top directors is that the situation matters more than the shot. Prasoon Pandey, director of Fevicol and Fevikwik, says his ideas come from the fact that "we simply observe well". He frames everyday Indian life in the "language of the land" and insists craft stay "backstage", embedded in the idea rather than shining above it ([Shots](https://shots.net/news/view/prasoon-pandeys-crusade-for-concealed-craft)). Fevicol "Bus" riffs on the familiar sight of overloaded village buses and won a Cannes Silver Lion in 2002 ([Storyboard18](https://www.storyboard18.com/advertising/when-fevicol-bus-ad-stuck-its-way-to-a-silver-lion-at-cannes-2002-71860.htm)). Fevicol "Sofa" tells 60 years of social change through one dowry sofa, moving from monochrome to colour ([afaqs](https://www.afaqs.com/news/advertising/prasoon-pandeys-stories-of-shooting-family-and-fevicols-sofa-films)). Ram Madhvani's Happydent "Palace" takes one exaggerated premise (smiles bright enough to light a palace), staged with mallakhamb-trained performers, and the Gunn Report later named it one of the 20 ads of the century ([Business Standard](https://www.business-standard.com/article/companies/happydent-palace-on-gunn-report-s-20-ads-of-century-115120300054_1.html)). Madhvani's performance rule underpins all such comedy: **the more sincere the actors, the funnier the film** ([LBB](https://lbbonline.com/news/ram-madhavis-interview-for-mxmindiacom)).

Three structural devices recur. **Misdirection then reveal**: Dougal Wilson's John Lewis "Monty the Penguin" lets the audience believe the penguin is real, then reveals it is a toy given as a gift, which recasts every earlier shot ([LBB](https://lbbonline.com/news/how-mpc-brought-john-lewis-adorable-monty-the-penguin-to-life)). **The surprise cast**: Fevikwik cast Pushpa Joshi as an elderly scrap dealer over client hesitation ([Business Insider India](https://www.businessinsider.in/advertising/brands/article/when-piyush-pandey-paid-tribute-to-irrfan-khan-pushpa-joshi-atmaram-and-asha-bhende-stalwarts-we-lost-in-the-last-few-years/articleshow/75535888.cms)), and CRED flipped Rahul Dravid's "wall" persona into a road-rager smashing a mirror ([afaqs](https://afaqs.com/news/advertising/when-rahul-dravid-lost-his-cool-courtesy-of-cred)). **Stripped production as truth**: Pandey's Times of India films dropped music entirely and kept only human voices to make the satire rawer ([Shots](https://shots.net/news/view/prasoon-pandeys-crusade-for-concealed-craft)).

The beat map below is synthesised convention, not a published standard. No director interview in the research formally defines "the button". It is nevertheless the default skeleton the skill should fill.

| Seconds (30 s / 15 s) | Beat | Director's job |
|---|---|---|
| 0–2 / 0–1.5 | Hook | An image or line that poses a question; open in motion |
| 2–8 / 1.5–4 | Setup | Who, where, what they want, plus **one truth detail** (steel tiffin, overloaded bus) |
| 8–18 / 4–9 | Complication / escalation | The familiar problem, exaggerated with total sincerity |
| 18–25 / 9–12 | Turn | The product or brand behaviour causes the change; slow the cutting here |
| 25–30 / 12–15 | Payoff + button | A small after-beat (reaction, callback, deadpan line) on or just before the pack shot |

The swap test from the earlier report applies directly: if the product can be removed and the story still works, the situation is wrong.

### Casting and performance are the biggest single choice

Kim Gehrig calls casting "a critical part of her job". She cast real women, not models, for Sport England's "This Girl Can" ([DGA Quarterly](https://www.dga.org/craft/dgaq/issues/1903-summer-2019/kim-gehrig); [Fast Company](https://www.fastcompany.com/3043965/kim-gehrig)). Vinil Mathew, with about 300 Indian ads behind him, says that "90 per cent of the time we've worked with new faces", scouted across six cities ([afaqs](https://www.afaqs.com/interviews/589_clients-are-sometimes-disappointed-if-i-dont-suggest-changes-to-the-storyboard-vinil-mathew-ad-filmmaker)). Madhvani ran theatre workshops so viewers would believe the characters existed before "Action" and after "Cut" ([LBB](https://www.lbbonline.com/news/5-minutes-with-ram-madhvani)). For the 2021 Cadbury #GoodLuckGirls remake, the man's dance was deliberately left **unrehearsed** so it looked spontaneous, on Piyush Pandey's advice ([afaqs](https://www.afaqs.com/news/advertising/following-piyush-pandeys-advice-the-boys-dance-moves-were-kept-unrehearsed-to-look-spontaneous-ogilvys-creative-team-behind-new-cadbury-ad)). Old Spice's defining voice was invented by Isaiah Mustafa in the callback room minutes before his audition ([Muse by Clios](https://musebyclios.com/?p=46382)).

For AI ads this translates into four directing rules. Describe each character by behaviour and texture ("a tired auto driver who taps his meter twice before speaking"), not by "attractive 30-year-old". Prompt actions, not emotions ("looks for her keys under the cushion", not "anxious"). Plan one held reaction close-up of 1–2 seconds at the emotional or comic peak, because the reaction is the money shot. Brief background life with specific micro-actions (a chaiwala pouring from height, a school-bus horn), never "people walking". These four are convention, consistent with the sources above. Keep the earlier report's realism rule as well: AI faces should stay medium-wide and brief, and real people need consent.

### The treatment: add to the script, then split into two boards

A director's treatment is a visual pitch that proves the director can solve the brief. It is organised in chapters (casting, camera, editing, music, sound, locations, art direction, production challenges), each pairing text with images ([Robin Piree](https://robinpiree.com/blog/how-to-write-a-directors-treatment-for-a-tv-commercial)). Clients expect the director to improve the script, not transcribe it; Mathew says they are "sometimes disappointed if I don't suggest changes to the storyboard" ([afaqs](https://www.afaqs.com/interviews/589_clients-are-sometimes-disappointed-if-i-dont-suggest-changes-to-the-storyboard-vinil-mathew-ad-filmmaker)). Gehrig builds a project "bible" plus **two storyboards**, a conceptual one to sell the idea and a shooting one for the crew ([DGA Quarterly](https://www.dga.org/craft/dgaq/issues/1903-summer-2019/kim-gehrig)). The skill should mirror that: a one-page treatment the client approves, then a shot list with prompts that the generator executes.

```
TREATMENT (15–30 s Reel, 9:16)
1  LOGLINE (one sentence)
2  THE TRUTH (observed behaviour it rests on)
3  DIRECTOR'S NOTE (the feeling we leave them with, 2–3 lines)
4  TONE: 3 words + 1 "NOT" word            e.g. warm, deadpan, specific — NOT slapstick
5  BEAT MAP  hook | setup | escalation | turn (product causes it) | payoff + button | end card (hold s)
6  CASTING (per role: behaviour, look, texture; consent status for any real likeness)
7  PERFORMANCE (actions to give; the one held reaction shot)
8  WORLD (location + 1–2 exact cultural details + background micro-actions)
9  LOOK & CAMERA (camera engine; lens feel; key moves; light; grade; 2–3 references)
10 EDIT RHYTHM (average shot length; where we hold; J/L cuts; seam plan if one-take)
11 SOUND (music or none; hero product SFX; silence beat; VO vs dialogue; sonic logo)
12 ON-SCREEN TEXT (works muted? safe zone)
13 IMPROVEMENT TO THE BRIEF (at least one)
14 RISKS & FIXES (product fidelity, label warp, likeness, sector red lines)
```

## Every camera choice is a named feeling

### Four findings have evidence; the rest is convention

Only a handful of camera effects are backed by research, and the skill should treat them differently from convention. Vertical angle reliably shifts perceived power: people shot from below are rated stronger and more active ([Kraft 1987 via Baranowski & Hecht](https://experimental.psychologie.uni-mainz.de/files/2024/06/2018BaranowskiHecht_Camera_Angle.pdf)). The effect on trust is contested. Baranowski and Hecht (2018) found that **both** high and low angles reduce perceived trustworthiness, which makes eye level the safe default for testimonials and claims (same source). Products shot from a low angle were rated more favourably in Meyers-Levy and Peracchio's 1992 study, but replications are mixed: one Twente thesis failed to reproduce it and another found it ([Twente](https://essay.utwente.nl/58759); [Twente](https://purl.utwente.nl/essays/59130)). Camera distance changes how faces are judged, not only how they look ([Bryan et al. 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3448657)). Slow-motion replay made mock jurors **4.35 times more likely** to return a unanimous first-degree murder verdict, because the action looked premeditated ([Caruso, Burns & Converse 2016](https://www.chicagobooth.edu/media-relations-and-communications/press-releases/viewing-video-slow-motion-makes-action-appear-more-intentional-new-study-finds)). For ads, that means slow motion makes product physics feel deliberate and premium, but it can make a human gesture look staged. Bruce Block's principle in *The Visual Story* supplies the arc logic: more visual contrast (in tone, colour, shot size, movement) raises intensity, and affinity lowers it ([Routledge](https://www.routledge.com/The-Visual-Story/Block/p/book/9781138014152)). Shoot the problem beat in affinity, jump to contrast at the reveal, then settle on a stable end card.

No study in this research links a specific camera choice to Reels performance metrics such as hook rate or ROAS. Every "feel" below without an asterisk is craft consensus.

### Shot grammar cheat sheet

The prompt phrasing column uses vocabulary that Google's Veo guide and Kling's camera guide both document ([Veo prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide); [Kling](https://kling.ai/blog/ai-camera-control-movement-prompts-guide)). An asterisk marks an evidence-backed feel.

| Choice | Viewer feels | Best ad use | Prompt phrasing |
|---|---|---|---|
| Extreme close-up | Sensory intensity, craving | Fizz, drip, texture, stitching, an eye | "extreme close-up of [detail], macro lens, shallow depth of field" |
| Close-up | Intimacy, emotion | Hero product, reaction face | "close-up of [subject], 85mm lens, soft bokeh" |
| Medium close-up | Personal, conversational | UGC, founder, testimonial | "medium close-up, eye-level, speaking to camera" |
| Medium shot | Context plus emotion | Hands demonstrating product | "medium shot, waist up, [person] using [product]" |
| Wide / establishing | Context, scale, aspiration | Lifestyle world, location, reveal | "wide establishing shot of [place], golden hour" |
| Eye level | Neutral, trustworthy* | Testimonials, claims, explainers | "eye-level shot" |
| Low angle | Power, heroism* | Hero pack, athlete, confident founder | "low-angle shot looking up at [subject]" |
| High angle | Smallness, vulnerability | The "before" or problem beat only | "high-angle shot looking down at [person]" |
| Top-down | Order, clarity, control | Food prep, flat-lay, unboxing | "top-down overhead shot of [table]" |
| POV / over-the-shoulder | "This is you" / shared view | App and screen demos | "POV shot as [action]" / "over-the-shoulder shot of [person] looking at phone" |
| Dolly in (push) | "This matters", rising emotion | Realisation, product reveal | "slow dolly in toward [target]" |
| Dolly out (pull) | Context reveal or isolation | Scale reveal, end beat | "slow dolly out from [subject], revealing [context]" |
| Truck | Travel, line-up, flow | Range shot, walking demo | "truck right alongside [subject]" |
| Crane / pedestal up | Uplift, aspiration | Closing hero, venue reveal | "crane shot rising to reveal [scene]" |
| Orbit / arc | Showcase, centre of attention | 360° product hero, fashion | "slow 90-degree clockwise orbit around [product]" |
| Handheld | Real, urgent, documentary | UGC, events, comedy | "handheld camera, subtle natural shake" |
| Gimbal / steadicam follow | Smooth immersion, premium | Lifestyle follow, walkthroughs | "smooth steadicam tracking shot following [subject]" |
| FPV drone | Thrill, flythrough | Real estate, venues, auto (parked), sport | "FPV drone flies fast through [doorway], low over [floor]" |
| Rack focus | Attention shift | Problem → product, person → pack | "rack focus from [foreground] to [background]" |
| Speed ramp | Hype on the impact | Sport, energy, QSR | "real-time action ramping into slow motion at [moment]" |
| High-fps slow motion | Luxury, deliberateness* | Pours, splashes, hair, fabric | "ultra slow motion, [liquid] splash" |
| Wide lens 14–24mm | Dynamic, immersive, distorting | Spaces, kinetic UGC (never beauty) | "wide-angle lens" |
| Portrait lens 85mm+, from a distance | Flattering, trusted faces* | Talent, beauty, testimonials | "85mm portrait lens, shot from a distance, shallow depth of field" |
| Telephoto | Compression, observed | Street, sport, stacked backgrounds | "telephoto lens, compressed background" |
| Macro | Tactile craving | Cosmetics, food, mechanisms | "macro shot, extreme texture detail" |
| Anamorphic look | Cinematic, premium | Brand films, auto, fragrance | "anamorphic lens, horizontal flares, oval bokeh" |

### Light and grade by category

Lighting follows category conventions documented by product photographers, not research. Beverages are **backlit** so the liquid glows, with a white board bouncing fill onto the otherwise dark label. Condensation is faked with a 50/50 glycerin-water mist that beads without running ([Photofocus](https://photofocus.com/photography/creating-condensation-on-glasses-bottles-and-cans/); [Fstoppers](https://fstoppers.com/commercial/how-light-and-photograph-beer-bottle-advertisement-41443)). Beauty uses **butterfly** light (key high and in front, within about 3 ft) or **clamshell** light (butterfly plus a reflector below, so shadows cancel) ([Adorama](https://www.adorama.com/alc/what-is-butterfly-lighting-photography-examples-and-setups); [PetaPixel](https://petapixel.com/clamshell-lighting/)). Teal-orange grading makes skin pop against cool backgrounds but can oversaturate deeper skin tones, a real concern for Indian casts ([PetaPixel](https://petapixel.com/2017/02/23/orange-teal-look-popular-hollywood/)). Veo documents named setups the skill can use verbatim: "high-key lighting", "low-key lighting", "rembrandt lighting", "volumetric lighting", "backlighting to create a silhouette", "golden hour glow", "harsh fluorescent office lighting" and "pulsating neon signs" ([Veo prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)).

| Mood / category | Light | Grade | Prompt phrasing |
|---|---|---|---|
| Fresh, refreshing (beverages, glass, oils) | Backlight plus strip rim light; label fill | Cool or brand-complement background | "backlit glass bottle, glowing liquid, condensation droplets, rim light" |
| Flawless skin (beauty) | Butterfly or clamshell | Neutral, true skin tone | "clamshell beauty lighting, soft even light, no harsh shadows" |
| Appetite (food, snacks) | Large soft source from behind or side (10 or 2 o'clock) for texture and steam | Warm (~3200K feel) | "soft side backlight, visible steam, warm color grade" |
| Clean, safe, healthy (pharma, dairy, tech, cleaning) | High-key | Cool, bright | "bright high-key lighting, soft shadows" |
| Luxury, mystery (spirits-adjacent, fragrance, jewellery, auto) | Low-key, single hard key | Deep blacks | "low-key lighting, deep shadows, single hard key light" |
| Creator / UGC | Ring light or window light | Natural | "ring light catchlight in eyes, creator style" |
| Nostalgia, family, travel | Golden hour backlight | Warm | "golden hour sunlight, warm backlight" |
| Real place, nightlife | Practicals and neon in frame | Mixed colour | "lit by practical lamps and neon signs" |

One composition note completes the frame. Third-party consensus places the Reels safe area at about 270 px top, 670 px bottom and 65 px sides on 1080×1920, with the bottom 40% kept clear when a disclaimer runs ([Socialync](https://www.socialync.io/tools/safe-zones/instagram-reels)). No official Meta spec was retrieved. In practice this means centre-weighted framing with the eyes near the upper-third line, look room in the direction of travel, and a consistent screen direction across every segment (the 180° rule). In a one-take, a product that travels left to right must keep doing so after each seam.

### Pacing and sound do the emotional editing

Commercial shots averaged under 2 seconds by 1991, half the early-1980s length ([WARC](https://www.warc.com/Content/421e1376-baa5-472f-aa9d-adc58bea5146)), and a typical 1992 commercial had 13.2 shots ([Cambridge, *Consuming Images*](https://www.cambridge.org/core/books/consuming-images/editing/D2A219C5B11F15012734FA8B123CE0EC)). A 2026 arXiv snippet puts social ads near 1.2 seconds per shot, but the figure could not be verified against the paper body ([arXiv](https://arxiv.org/pdf/2608.24329)). No current, measured Reels shot-length benchmark exists. The canon's real lesson is to vary rhythm: cut fast through the build, then slow down at the turn. Epic Split holds the split, Dove holds the side-by-side sketches and Gorilla holds through to the drum fill.

Sound is where the feeling is finished. A J-cut brings audio in before the picture to build anticipation, and an L-cut carries audio over the next picture to hold an emotion; commercial editors favour the L-cut ([Vimeo](https://vimeo.com/blog/post/j-cuts-l-cuts)). Consumers read a loud crunch as freshness and a weak one as staleness ([FoodNavigator](https://www.foodnavigator.com/Article/2024/06/18/the-science-of-sound-what-is-it-about-the-crunch-that-keeps-snackers-dipping-in-for-more/)), and Wasa built its sonic identity on its crunch ([Epidemic Sound](https://www.epidemicsound.com/blog/how-wasa-found-its-sound/)). ASMR can backfire: a Korean Ritz spot was criticised as too intimate ([Campaign Asia](https://www.campaignasia.com/video/ritz-crackers-ad-gets-entirely-too-intimate/432198)). The skill should therefore specify one hero product sound, recorded close and slightly exaggerated. It should drop music for half a second before a reveal or punchline, cut to a comic reaction 6–12 frames late rather than early, and use an L-cut to carry a laugh or line over the pack shot. These timings are convention. The earlier report covers captions, sonic logos and Reels audio licensing.

## The acclaimed ads pair one camera engine with one story engine

### Decoded: how the canon is built

Production facts below are sourced. The beat structure is reconstructed from the films, and timings are approximate (±1–2 s). No source provides a frame-accurate shot list, so verify against the film before quoting a timecode.

| Ad (year, director) | Camera engine | Story engine | Product enters | Steal this |
|---|---|---|---|---|
| Old Spice "The Man Your Man Could Smell Like" (2010, Tom Kuntz) | One take, locked eye contact, practical set changes; 30+ takes over three days ([Muse by Clios](https://musebyclios.com/?p=46382)) | Escalation through impossible locations, deadpan button ("I'm on a horse") | In hand within seconds | Single-take escalation; biggest beat at 70–85% of runtime, then a deadpan button |
| Volvo Trucks "The Epic Split" (2013, Andreas Nilsson) | One take at sunrise after three days' rehearsal ([Wikipedia](https://en.wikipedia.org/wiki/The_Epic_Split)) | Calm face hides the danger; slow pull-back reveals it | Trucks readable about halfway | Macro calm → pull-back reveal; the demo *is* the spectacle (Dynamic Steering, [Fast Company](https://www.fastcompany.com/3031654/how-volvo-trucks-pulled-off-an-epic-split-and-a-game-changing-campaign)) |
| Cadbury "Gorilla" (2007, Juan Cabral) | Near-continuous slow tracking ([Wikipedia](https://en.wikipedia.org/wiki/Gorilla_(advertisement))) | Pure anticipation of a known music cue | End card only, carried by Cadbury purple | Hold anticipation; the music cue is the payoff; brand by colour field |
| Nike "You Can't Stop Us" (2020, Oscar Hudson) | 36 split-screen pairs from 72 clips matched by eye ([LBB](https://www.lbbonline.com/news/nikes-exhilarating-split-screen-epic-shows-why-you-cant-stop-sport)) | Argument by visual rhyme in chapters | Worn throughout; swoosh at end | Match on action, direction and frame position; 3–4 chapters; accelerate into the finale |
| Burger King "Moldy Whopper" (2020) | Locked-off time-lapse over ~34–35 days with a day counter ([Adweek](https://www.adweek.com/agencies/burger-kings-moldy-whopper-adds-grand-prix-wins-at-epica-awards-to-its-banner-year/)) | Beauty-shot cliché inverted by decay | Frame 1 | Lock the frame and let time edit; a visible counter creates tension |
| Cadbury "Cricket" (1993) / #GoodLuckGirls (2021, Shashanka Chaturvedi) | Broadcast-style coverage; handheld follow at payoff | Anxious viewer eats during tension, releases into joy; 2021 swaps genders scene by scene ([exchange4media](https://www.exchange4media.com/advertising-news/cadbury-ogilvy-reimagine-iconic-1993-ad-with-a-gender-role-reversal-115730.html)) | Early, in the anxious viewer's hand | Product consumed inside the tension; remakes spend existing memories; unrehearsed payoff |
| CRED "Indiranagar ka Gunda" (2021) | Calm static opening, then handheld punch-ins at the turn | Celebrity persona inversion ([afaqs](https://afaqs.com/news/advertising/when-rahul-dravid-lost-his-cool-courtesy-of-cred)) | Barely; logo and super | Contradict the audience's mental image of the star; escalate with handheld |
| Fevicol "Bus" / "Egg" (Prasoon Pandey) | Static, observational | Absurd literal demo of the bond under escalating load ([Shots](https://shots.net/news/view/prasoon-pandeys-crusade-for-concealed-craft)) | Implied throughout; jingle and logo | Escalating failed attempts in a vernacular setting |
| Maybelline Sky High FOOH (2023, Ian Padgham) | Phone-style handheld on real London plates plus a CGI wand ([Creative Bloq](https://www.creativebloq.com/news/maybelline-tube-train-campaign)) | Impossible but plausible; the object performs the demo | Frame 1 | Real plate, phone shake, one impossible object; self-reported +118% sales ([Cannes Lions](https://lovethework.com/work-awards/campaigns/maybellines-viral-cgi-mascara-video-1617937)) |
| John Lewis "The Long Wait" (2011, Dougal Wilson) | Static symmetrical frames, follow at the turn | Fake-out of motive: impatient to *give* | End super | Withhold brand until after the emotional reversal |
| Apple HomePod "Welcome Home" (2018, Spike Jonze) | Long takes; practical hydraulic expanding set ([Core77](https://www.core77.com/posts/75644/That-Crazy-Extruded-Apartment-in-the-Spike-Jonze-HomePod-Video-Was-Created-Using-Practical-Effects)) | Product triggers a world transformation | As the trigger, early | Product causes the world change, so it never feels inserted |
| Coca-Cola "Masterpiece" (2023, Henry Scholfield) | Lateral relay tracks; live action + CG + AI transitions ([D&AD](https://www.dandad.org/work/annual-2023/behind-the-work/how-to-stop-worrying-and-learn-to-love-ai-according-to-the-team-behind-coca-colas-masterpiece)) | Bottle as baton through artworks | Early, as the baton | Keep the product's screen position matched across each style change |
| Kalshi NBA Finals (2025, PJ Accetturo, Veo 3) | Cascade of ~15 standalone clips from 300–400 generations ([NPR](https://www.npr.org/2025/06/23/nx-s1-5432712/ai-video-ad-kalshi-advertising-nba-finals)) | A new absurd character every ~2 s | Spoken in dialogue, end card | No recurring character, so AI inconsistency doesn't matter |
| Claude Super Bowl LX (2026, Jeff Low, Mother London; Cannes Film GP) | Not verified at beat level | Ad intrudes on a chatbot conversation; tonal hijack ([Adweek](https://www.adweek.com/?p=1950749)) | End | Interrupted-expectation comedy |

The pattern is **bimodal**. Oners and long takes (Old Spice, Epic Split, Gorilla, Moldy Whopper, Maybelline, HomePod) earn attention through continuity and the "is this real?" question. Montages (Nike, Kalshi, Masterpiece) earn it through density. The muddy middle, 3–5 second shots with no single-take logic, barely appears in the canon. Brand entry is also bimodal: emotional films hold the brand to the end card and lean on a distinctive asset, while social and demo work puts the product in frame 1. The Reels evidence in the earlier report favours frame 1.

### Shot-rhythm templates for non-oner Reels

These templates are synthesis, not measured norms. Use them when the skill picks a montage or cascade engine rather than a one-take; the one-take templates appear in the earlier report and in the worked example below.

| Format | Shots | Average shot length | Notes |
|---|---|---|---|
| 6 s bumper | 2–4 | 1.5–3 s | One idea; brand visible throughout |
| 15 s Reel | 6–12 | 1–2 s | First cut ≤1.5 s; captions carry the copy |
| 30 s Reel | 12–22 | 1.2–2 s | Pattern interrupt every 3–5 s; turn at 65–70% gets 2–3 s to breathe |
| FOOH / CGI stunt | 1–3 | Near-oner | Fewer cuts read as more real |
| AI cascade | 8–15 | ~2 s | Each clip a standalone hook; budget ~20–25 generations per keeper |

**15 s montage, "hook → escalate → flip → brand-in-frame":** 0–1.2 s ECU or impossible wide with product visible and a caption hook; 1.2–3 s reaction medium shot; 3–4.5 s macro product detail on a slow push; 4.5–8 s two or three escalating cuts of ~1.2 s, joined by whips or match cuts; 8–10.5 s pull-back or speed-ramp reveal (the flip); 10.5–12.5 s held reaction as the button; 12.5–15 s hero product in scene with logo, framed to loop back to shot 1.

## One-takes are designed joins, not unedited film

### What the live-action oners actually did

Advertising's famous one-takes were continuous *to the viewer*, not literally uncut. Honda "Cog" used parts from disassembled pre-production Accords and was shot as two continuous takes joined together, only because no studio was long enough. The famous "606 takes" figure is disputed: Snopes repeats it and Wikipedia calls it debunked ([Snopes](https://www.snopes.com/fact-check/cog/); [Wikipedia](https://www.wikipedia.com/wiki/Cog_(advert))). Old Spice was one real take, reached after "36 or 37" attempts over three days, with a rolling log, an underwater platform and combined sets that changed the location in camera ([Wikipedia](https://en.wikipedia.org/wiki/The_Man_Your_Man_Could_Smell_Like)). Accounts of its CGI differ: one says only the diamonds were composited, and Roger Ebert identified the product appearing plus an invisible erase of equipment ([RogerEbert.com](https://www.rogerebert.com/scanners/one-shot-the-old-spice-manmercial)). Epic Split needed three days of rehearsal for a sunrise take on a closed airfield, and its minimal safety equipment was removed digitally ([NPR](https://www.npr.org/blogs/thetwo-way/2013/11/16/245607276/howd-they-do-that-jean-claude-van-dammes-epic-split)). The FPV oner "Right Up Our Alley" flew 87 seconds from street to bowling lanes in one take. The team scouted the venue to plan the path, spent hours coordinating talent and scripted the ending crash ([Digital Trends](https://digitaltrends.com/news/makers-of-that-bowling-alley-drone-video-reveal-hardest-move)). Honda's "The Other Side" built two three-minute films, framed to match shot for shot, so viewers could switch between them with continuous sound ([Shots](https://shots.net/news/view/85564-honda-the-other-side)). That is the same principle as an AI start/end-frame pair. Guinness "noitulovE" strung creatures together as one continuous CG regression and was storyboarded by graphic-novel artists first, the closest classic precedent for AI morphs ([Wikipedia](https://en.wikipedia.org/wiki/NoitulovE)).

Three corrections matter for anyone quoting these. Sony Bravia "Balls" is a slow-motion montage of one continuous event, not a oner ([Shoot Online](https://shootonline.com/?p=16984)). No source confirmed that Heineken "The Entrance" was a true single take. And **no verified Indian one-take or FPV oner ad** surfaced in the research, which leaves an open lane for a newcomer.

Oners work in ads for two reasons. They prove authenticity ("no tricks"), which becomes a product claim for engineering precision (Cog) or steering precision (Volvo). And they create suspense, because viewers keep watching to see whether the chain breaks. Every oner also has one continuity anchor that never leaves the screen: a person (Old Spice), a camera path (FPV), an object (Masterpiece's bottle) or a causal chain (Cog).

### The AI one-take is a keyframe ladder

Current models generate clips of roughly 4–15 seconds (some endpoints claim up to 30), so a 15–30 second AI one-take is a chain. A September 2026 practitioner test of API endpoints found that Veo 3.1, Seedance 1.5 Pro, 2.0 and 2.5, Kling 3.0 and O1, Hailuo 3, Wan 2.7 and 2.2 KF2V, FLUX 3 video, LTX 2.5 and Luma Ray accept both first and last frames. Runway Gen-4.5, Kling 2.6, Hailuo 2.3 and Wan 3 took a first frame only. **Passing two frames to a first-frame-only endpoint silently ignored both images and still billed the clip** ([Mervin Praison](https://mer.vin/2026/09/which-ai-video-models-actually-take-a-first-and-last-frame/)). Support differs by platform: Artlist lists Kling 2.6 Pro with start and end frames ([Artlist](https://artlist.io/blog/ai-video-start-and-end-frame/)), so the skill must check per platform before each job. The same test found that keyframe models keep composition stable but **reduce motion**, and LTX drifted far more than the others. Kling warns that first and last frames that differ too much cause a "lens switch", meaning an actual cut ([Kling](https://kling.ai/quickstart/ai-video-start-end-frames)). Higgsfield advises keeping paired frames close in colour, style and lighting, using about 5 seconds for dynamic transitions, and making loops by using the same image as both first and last frame ([Higgsfield](https://higgsfield.ai/blog/Kling-Start-End-Frames)). Veo 3.1's scene extension grows a clip from its final second to a minute or more, but only for Veo-generated clips, and Google labels it experimental ([Google](https://blog.google/technology/ai/veo-updates-flow/)). Seedance 2.0 accepts up to 3 video, 9 image and 3 audio references and can copy a reference video's camera path, which suits FPV moves ([Scenario](https://help.scenario.com/articles/7140699840-seedance-2-0-the-complete-guide)).

Products are the weakest point. Vendor guidance, not independently verified, says to start from one sharp, evenly lit, front-facing pack image, keep rotation to about 15°, lower motion intensity and generate several takes ([DomoAI](https://domoai.app/blog/ai-product-videos-without-warping-the-product)). Text cannot encode an exact label, so image-to-video from a multi-distance reference pack is mandatory ([Magic Hour](https://magichour.ai/blog/how-to-keep-products-consistent-in-ai-videos)). For dense or foil labels, animate the world around the product rather than the product itself, or re-project the label in post ([Segmind](https://www.segmind.com/pixelflows/segmind-fine-structure)). Conflicting references cause artifacts, so remove one when output looks wrong ([invideo](https://invideo.io/faq/why-does-ai-video-look-wrong-when-i-use-a-reference/)). The truth rule from food styling carries over: styling may enhance but may not misrepresent the product, a principle traced to the 1968 Campbell's marbles-in-soup case ([Today I Found Out](https://www.todayifoundout.com/index.php/2019/07/that-time-campbells-put-marbles-in-their-soup/)).

The oner design method for the skill has eleven steps.

| Step | Action | Check |
|---|---|---|
| 1 | Pick the continuity anchor: camera travel, character, product relay or chain reaction | Never leaves the screen |
| 2 | Write the one-line journey: "we travel from X to Y, and the product is why we get there" | Ends on the product hero frame |
| 3 | Draw the path on a floor plan or world sketch; mark 3–5 zones and each join K1…Kn | Every join has a hiding device from the library |
| 4 | Beat sheet: timecode, action, camera verb, speed and sound bridge per segment | Segments 5–8 s; turn at 65–75% |
| 5 | Reference pack: character sheet; product at close, mid and wide plus label detail; style frame (palette, light direction, lens) | One set of references for all segments |
| 6 | Generate keyframes K0…Kn as stills with the same lens, light and grade; compose the occluder or blur state into both sides of each join | Each adjacent pair reachable by one plausible move |
| 7 | Generate segments with first/last frame (or a motion-reference video for FPV); restate setting, subject and move in every prompt; keep product motion low | One camera move per segment |
| 8 | Draft-resolution tests, several takes each | Budget ~20–25 generations per keeper (Kalshi's ratio) |
| 9 | Join inside the blur or occluder frames; speed-ramp across joins; continuous sound bed with a whoosh or hit at each seam | — |
| 10 | Fix label warps, match grade across segments, upscale | Product matches the real SKU |
| 11 | Watch at 1× on a phone with sound | Any background jump without blur or occlusion is a visible cut: regenerate or move the join |

Drift accumulates along chains. Re-anchor every 2–3 segments with a fresh reference-conditioned keyframe rather than re-using a frame extracted from a generated clip, because each extraction compounds artifacts. Use extend for organic travel with no fixed destination and first/last frame where the clip must land on a designed product hero; a hybrid often works best. Kalshi's tip to describe every shot "as if the model has no context" ([NPR](https://www.npr.org/2025/06/23/nx-s1-5432712/ai-video-ad-kalshi-advertising-nba-finals)) still applies to prose, but in a one-take, continuity must travel through the frames, not the words.

### Transition library

Every hidden cut exploits a moment when the eye cannot register a frame change: motion blur, a full-frame occluder, or perceptual continuity of shape, action or colour ([Videomaker](https://www.videomaker.com/mastering-the-invisible-edit/); [Adobe](https://www.adobe.com/creativecloud/video/hub/ideas/what-is-an-invisible-cut-in-film.html)). Invisibility comes from matching direction, speed, exposure, colour and texture on both sides, plus a sound bridge ([Insta360](https://www.insta360.com/blog/tips/how-to-create-film-transitions.html)). The prompt patterns below are constructed from tool guidance and classic definitions; test each one per model.

| Seam | How it hides the join | Best use / sector fit | Segment-end prompt → next segment-start prompt |
|---|---|---|---|
| Whip pan | Motion blur, same direction and speed both sides | Jumping vignettes; before/after (apps, QSR, D2C) | "camera whip-pans fast right, heavy motion blur" → start frame is a blurred streak; "settles from a fast whip pan right into [scene]" |
| Object wipe / occlusion | Foreground object fills the frame | Time or place change; the product passing the lens (any) | "a [bus/person/bottle] crosses close to the lens, filling the frame" → same occluder clearing to reveal [new scene] |
| Match cut (shape, action, colour) | Same shape in the same frame position | Product as motif: round lid → moon → clock (food, beverage, jewellery) | "camera holds centred on circular [A], same size and position" → "centred circular [B]" |
| Morph | Continuous transformation | Ingredient to product; evolution (fragrance, food, auto design) | First = A, last = B at identical framing; "A smoothly morphs into B, slow push in, same lighting" |
| Zoom-through / portal | A texture fills the frame and becomes the next world | Into a screen, window, label or bubble (tech, beverages, travel, apps) | "camera pushes forward through the [window/screen/bubble] into [world], continuous forward motion"; last frame = new world wide |
| Push into eye / lens | The pupil goes black as an occluder | Character imagines a world (education, travel) | "extreme push-in into the pupil until black" → "emerging from darkness into [world]" |
| Light flash / flare | Overexposure as occluder | Energy, reveals (drinks, tech, festive) | "a bright flash blooms to white" → start from near-white |
| Barrel roll | Rotational blur | FPV energy, flipping worlds (sport, youth) | "camera barrel-rolls 360° clockwise while flying forward"; match roll direction next segment |
| Relay hand-off | The tracked object stays continuous while the world changes | Product passed between people or worlds (beverages, payments, gifting) | "the [product] is passed hand to hand, camera tracks it closely as the background becomes [B]" |
| Scale shift | Macro → world, or world → macro | Ingredient → kitchen → family (food, beauty, home) | "macro of [droplet/grain], camera pulls back continuously to reveal [kitchen/city]" |
| In-camera set change | The set moves while the camera tracks a character | Presenter-led one-take with dialogue (insurance, fintech, D2C founder) | "continuous tracking shot, the set behind him slides away revealing [B]; he keeps walking and talking" |
| FPV thread-the-gap | Passing a doorway or gap is natural occlusion | Real estate, hospitality, retail, showrooms | Seedance motion reference of an FPV path, or "FPV drone flies fast through the open door, low over [floor], rises over [counter]" |
| Pull-back reveal | No join: one move reveals scale | Capability proof, endings (auto, insurance, B2B) | "starts tight on [face/detail], camera slowly pulls back and rises to reveal [scale]" |
| Parallel match frame | Twin keyframes with identical composition in two states | Day/night, before/after, with/without (apps, cleaning, home) | Generate twin keyframes in the same composition, then cut on a sound beat |

## The skill directs in five passes, sector first

### A sector camera profile sets the defaults

The earlier report's sector playbook defines emotion, product role and red lines for seventeen sectors. The profile below adds the directing defaults. It is craft synthesis built on the lighting conventions and evidence above, not tested per sector, and it should be loaded as a lookup record.

| Sector | Default camera engine | Shots and moves | Light / grade | Signature sound | Preferred seams | Directing red flag |
|---|---|---|---|---|---|---|
| Beverages | Relay or portal one-take | ECU fizz, slow-mo pour, low-angle hero, speed ramp | Backlit, rim, condensation; cool or brand-complement | Cap pop, fizz, first-sip "aah" | Zoom through bubble, flash, relay | Slow-motion splash with no story |
| Snacks & packaged food | Scale shift one-take | Macro texture, top-down prep, MS sharing | Soft side/back light, warm | Close-miked crunch | Scale shift, match cut | Oversized portions or inclusions |
| QSR & delivery | Montage or cascade | Handheld, whip pans, speed ramp, macro build | Warm, practicals | Sizzle, delivery "ding" | Whip, object wipe | Plastic-looking hero burger |
| Beauty & skincare | Locked or slow-push | 85mm from distance, macro swatch, slow slider | Clamshell, true skin | Soft texture sounds | Match cut, rack focus | Any AI "after" result |
| Fragrance | Dreamlike one-take | Slow orbit, anamorphic, surreal wides | Low-key, volumetric | Music-led, breath | Morph, portal | Warped bottle shape |
| Fashion & sportswear | Montage on action | MLS/full, low angle, gimbal follow, snorricam (preset) | Hard contrast, golden hour | Footfalls, breath | Match on action, barrel roll | Wrong anatomy or ball physics |
| Jewellery & luxury | Slow single take | Macro craft, rack focus, 90° orbit | Low-key, single key | Near-silence | Pull-back, match cut | Hallucinated stones; AI sheen |
| Automotive & EV | Pull-back reveal | Low-angle grille push-in, truck alongside, crane up | Golden hour, practicals | Door thunk, EV hum | Pull-back, parallel match | Any implied speed or unbelted occupants |
| Tech & electronics | Portal or proof-by-footage | OTS screen, macro detail, product hero orbit | High-key, cool | UI clicks | Portal into screen | AI "sample photos" passed off as real output |
| Apps, fintech, SaaS | Walk-and-talk set change or before/after | MCU eye-level, POV/OTS phone, handheld | High-key, cool; real-place practicals | Soundbox "ding", tap | Whip, parallel match, set change | AI screens showing returns or unshipped features |
| Insurance | Deadpan locked frame or set change | Eye-level, symmetrical wides, held reaction | Neutral, even | Silence before punchline | Set change, pull-back | Fabricated claim stories |
| Travel & hospitality | FPV or portal | Wides, crane up, window push-through | Golden hour | Ambience of place | Portal, FPV thread | Destinations or rooms that don't exist |
| Real estate | FPV thread-the-gap | 24mm interiors, crane reveal, morning light | Natural practicals | Birds, door, morning city | FPV thread, pull-back | Amenities outside the sanctioned plan; missing "artist's impression" super |
| Health & OTC | Locked frame, eye level | 50mm MCU, simple mechanism insert | High-key, clean | Calm VO | Match cut | AI doctors or AI results |
| Education | Push-in on the "aha" | Eye level, MS teacher and student | Warm daylight | Pen, bell, laugh | Push into eye, match cut | AI "toppers" |
| D2C & e-commerce | UGC montage | Handheld MCU, ring light, in-hand MS | Window or ring light | Unboxing, voice | Whip, jump cut | AI "customers" or before/afters |

### Prompt phrasing rules

AI tools follow a shared vocabulary reliably but behave badly with vague or compound instructions. Veo's guide lists the components as subject, action, scene, camera, lens, style, temporal effects, audio and negatives, and says to write negatives as a plain list without "no" or "don't". It also warns that advanced lens and angle terms give variable results ([Veo prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)). Kling's guide gives speed vocabulary ("ultra-slow motion", "slow and deliberate", "moderate pace", "quick snap"), treats compound moves such as "pan right while tilting up" as harder, and advises changing one variable per test ([Kling](https://kling.ai/blog/ai-camera-control-movement-prompts-guide)). Third-party guides report that moves that are too fast warp, moves that are too slow don't read as motion, and an orbit needs a defined centre and arc such as "90° clockwise" ([Luma](https://lumalabs.ai/news/ai-camera-movement-prompts)). Seedance guides recommend an order of subject → action → camera → style → constraints, and warn against "cinematic camera" or "dynamic" in place of a named move ([Luma on Seedance](https://lumalabs.ai/learning-center/articles/how-to-prompt-seedance-2.0)). Exotic moves (snorricam, bullet time, crash zoom, dolly zoom) are more reliable as Higgsfield presets or reference clips than as text ([Higgsfield](https://higgsfield.ai/camera-controls)).

The skill's per-shot formula:

```
[shot size] + [angle] of [subject doing one action], in [setting restated in full],
[ONE camera move + speed word + direction + target],
[lens / depth of field], [named lighting setup], [grade / palette],
[slow motion only for product physics], vertical 9:16, subject centred in safe band.
Audio: [hero SFX], [ambience], [line of dialogue if any].
Avoid: warped label, extra fingers, text artifacts, [sector-specific risk].
```

### Shot list template the skill outputs

The shot list extends the earlier report's audio-visual script with the director's columns. Each row carries a "feel" tag, and every camera choice must serve it.

```
| # | Time | Beat | FEEL | Size | Angle | Lens/DOF | Move (one) + speed | Light/grade | Action (verbs, not emotions) | Audio (SFX / dialogue / music) | Product visibility | On-screen text | Seam OUT (library) | Keyframe image prompt | Motion prompt | Model / mode |
```

### Worked example: 15-second snack one-take

This example is illustrative, for a hypothetical masala chips brand built on a monsoon-evening category entry point. It uses the scale-shift and relay seams, four segments and a loop.

| # | Time | Feel | Picture | Seam out | Sound |
|---|---|---|---|---|---|
| K0→K1 | 0–4 s | Craving | ECU macro of a chip snapping, masala dust in slow motion, pack edge in frame; camera pulls back continuously to reveal the pack in a hand by a rain-streaked window | Scale shift (continuous) | Close-miked snap at 0.2 s; rain; brand name spoken |
| K1→K2 | 4–8 s | Warmth | Hand offers the open pack left to right; camera tracks the pack as three hands dip in turn, family on a sofa in warm practical light | Relay hand-off; pack holds centre frame | Crunch ×3 in rhythm; laughter; J-cut of a kettle whistle |
| K2→K3 | 8–12 s | Joy (turn) | Grandmother takes the last chip; tight MCU, eye-level, 85mm, held 1.5 s as she grins | Object wipe as a hand reaches across the lens | Half-second silence, then her crunch, the loudest |
| K3 | 12–15 s | Resolution | Hero pack centred, slight low angle, label facing camera, rain bokeh behind; frame echoes K0 for the loop | Loop to K0 | Sonic logo; L-cut of laughter |

Segment one's motion prompt in the skill's format would read: "Extreme close-up macro of a single masala potato chip snapping, red spice dust drifting in ultra slow motion, camera slowly and continuously pulls back to reveal a hand holding an open [BRAND] pack beside a rain-streaked window at dusk in a Mumbai apartment, 100mm macro to 50mm feel, shallow depth of field, soft side backlight, warm color grade, vertical 9:16, pack centred in safe band. Audio: crisp snap, gentle rain. Avoid: warped label, extra fingers, text artifacts." The start frame is a generated macro still; the end frame is a reference-conditioned keyframe built from the real pack photo.

### The directing gate

Before output, the skill checks fifteen directing rules. They complement the earlier report's 16-point scripting gate rather than replace it.

| # | Rule |
|---|---|
| 1 | One observed truth and one truth detail are named before any shot is written |
| 2 | The product causes the turn (swap test passes) |
| 3 | One camera engine, plus at most one secondary |
| 4 | Every shot carries a feel tag, and size, angle, move, lens and light serve it |
| 5 | Eye level for claims and testimonials; low angle for hero product; high angle only for the "before" beat |
| 6 | Faces on a portrait lens from a distance, never a wide lens up close |
| 7 | Slow motion on product physics, never on sincerity |
| 8 | One named camera move per segment, with a speed word, direction and target |
| 9 | Cutting slows at the turn; one reaction shot held 1–2 s |
| 10 | Sound: one hero product SFX, one silence beat, an L-cut into the end frame |
| 11 | Every seam has a library device; frames on both sides match in light, lens, grade and screen direction |
| 12 | Product generated from the real pack reference with low product motion; label checked frame by frame |
| 13 | Sector light, grade and red flags applied from the profile |
| 14 | Subject, product and supers inside the 9:16 safe band; end frame held 1.5–3 s and loops to frame 1 |
| 15 | Generation budget and per-platform first/last-frame support checked before the job |

## Conclusion

The director's real job is to decide in advance where the viewer's eye and feeling go, then remove everything that competes with it. In AI production that discipline becomes more valuable, not less, because models reward precision (one move, one action, one named light) and punish vagueness with drift and warping. The camera-feeling mappings with real evidence behind them are few: angle for power, distance for trust, slow motion for intent, contrast for intensity. A newcomer should treat everything else as a well-tested house style and run A/B hook tests, not as law. Hook-rate data from their own campaigns will soon be worth more than any cheat sheet.

The one-take is the strongest differentiator available to an AI-ad newcomer in India. The canon proves that continuity alone can hold attention, the tools now chain keyframed segments reliably enough, and no verified Indian one-take ad turned up in this research. The winning move is the Old Spice and Masterpiece logic rebuilt for 2026: a locked continuity anchor, joins hidden at designed occluders, a photoreal product generated from its real pack image, and a human moment directed with the sincerity Pandey and Madhvani demand. The open questions to settle by in-house testing are which model executes which seam best, and how much shot grammar actually moves Reels metrics. No published study yet answers either.
