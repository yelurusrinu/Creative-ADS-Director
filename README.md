# Creative ADS Director

A Claude Code skill that acts as the **director** of an ad: the film director who owns vision, tone, casting, performance, look, rhythm and the cut, not only the copy. Give it any brand and it diagnoses the sector, positions the brand for the region (what stays fixed, what flexes), locks the geography (region, city tier, language and register, season, local cues, risk flags) before scripting, reads the pulse of audience and client, finds a psychologically grounded insight, stress-tests every concept through ten lenses (audience, client, brand, category, region, culture, platform, regulation, AI, competitor), writes a content-first script, writes a director's vision in the studio's own house style (*Lived-in Impossible*: real Indian life, one beat only AI can make, the client's own recurring device holding it together), and directs it as a realistic, continuous one-take AI video ad for Instagram Reels: situation, casting, performance notes per shot, camera, lenses, lighting, sound, transitions, ready-to-paste AI image and video prompts, a dailies review of every generation, and a director's cut with cutdowns.

Built on five research rounds (ad psychology, success patterns, 18 sector playbooks with Indian ad rules, Reels attention science, directing, camera grammar, one-take craft and 14 hidden-cut transitions; realistic ad writing: Indian insight, dialogue, AI realism, sound and licensing, production design, recent award winners, testing and business; then how ad film directors work, and geography: four Indian regions, a localisation playbook and global markets; then what drives ad effectiveness, brand positioning by region, how China, the USA, Japan, Korea and Thailand portray brands, audience and client pulse, and studio signature styles).

## What's inside

| Path | What |
|---|---|
| `skills/creative-ads-director/SKILL.md` | The 22-step director's procedure with 4 approval gates and a director's priority order: positioning, geography lock, pulse check, insight, all-directions stress test, realism and dialogue passes, director's vision in the house style, shot list with director's notes, dailies review, director's cut and cutdowns; plus teardown mode (with positioning and market lines) |
| `skills/creative-ads-director/references/` | Psychology, Reels attention, success patterns, sector playbooks, script frameworks, directing, camera & lighting, one-take & transitions, AI prompting, checklists (positioning check, geography gate, 16-point gate, all-directions lens check, house-style check, realism & dialogue gate, director's checklist), case library (incl. 2022–2026 award winners and China, USA, Japan, Korea and Thailand cases) |
| `references/what-matters-most.md` | Ranked factor model with weights and evidence grades (creative 47–49% of sales lift; 70% of explained variance; emotion, early branding, ESOV, 60:40, characters vs celebrities, overrated factors) and the director's priority order |
| `references/positioning.md` | Graded frameworks (Ehrenberg-Bass vs opinion and lore), 9-field brand + region positioning method, leader/challenger/niche, fixed vs flex by region, premium vs mass cues, repositioning risks, Thums Up worked example |
| `references/markets.md` | China, USA, Japan, Korea, Thailand: storytelling, humour, celebrity vs character, platform grammar, regulation (China superlatives ban and AI labels, FTC fake-review rule), backlash triggers, what to borrow; India-studio cautions |
| `references/pulse.md` | Audience pulse (sends, comment mining, sends test, moods, fandoms, AI-ad scepticism) and client pulse (CMO pressures, why clients leave, brief interrogation, presenting an AI ad for approval) |
| `references/house-style.md` | The studio's house style, *Lived-in Impossible*: who owns what, principles, craft rules H1–H8, never-list, how it flexes, review ritual, 10-lens "think in all directions" stress test |
| `references/director-mindset.md` | Director vs CD/DOP/editor, vision statement template, tone register, performance direction ("a tenth of that"), live action mapped to AI production (takes, dailies, director's cut, cutdowns), why treatments win, signature-style menu, AI-director practice |
| `references/geography.md` | Geography lock checklist; North, South, West/Central, East/NE quick tables; tier cues; language strategy (native-first vs dubbing); monsoon and festival timing by region; outdated props; map law; GCC, SE Asia, UK, US notes; glocal kit; native reviewer |
| `references/india-insight.md` | Insight definition, 5 templates and test, Indian situations bank, region/class cues, backlash risk map, Gen Z, festive calendar |
| `references/dialogue-copy.md` | Word budgets per length, natural-dialogue rules, Hinglish/regional, taglines and supers, humour, caption-first writing, bad-copy checklist |
| `references/ai-realism.md` | AI video failure modes, safe vs risky shots, scripting-around rules, realism prompt recipe, post pipeline, audience and India evidence |
| `references/sound.md` | Sonic branding evidence, product sound, SFX notation, music structure, India music licensing, AI music/voice law, captions |
| `references/production-design.md` | Lived-in sets, casting, wardrobe, skin-tone light and grade, product styling, continuity bible, art direction, weather |
| `references/briefing-testing.md` | Brief template, Meta diversification, benchmarks, testing, UGC, India pricing, ASCI/IT Rules labels, client rejections, contracts |
| `skills/creative-ads-director/examples/coca-cola-reel.md` | A complete worked production pack (original spec concept): positioning (fixed vs flex for Jaipur), geography lock, pulse note, all-directions stress test, director's vision with house-style check, director's notes, sample dailies, cutdown plan |
| `reports/` | The research reports (HTML to read, Markdown source) and the starter playbook |
| `research_notes/` | Raw research notes behind the reports, with sources |
| `briefs/` | Production packs the skill writes for each ad |

## Install

As a plugin (this repo has `.claude-plugin/plugin.json`):

```bash
claude plugin install /path/to/Creative-ADS-Director
```

Or as a personal skill:

```bash
ln -s "$PWD/skills/creative-ads-director" ~/.claude/skills/creative-ads-director
```

## Use

> Make a 20-second continuous Instagram Reel ad for Coca-Cola India.

> Direct a 15-second one-take ad for a fintech app — feeling: relief.

> Make a Kannada-first Reel for a Bengaluru coffee brand, set during the monsoon.

> Tear down this ad and tell me how the transitions were done.

The skill stops at four gates — concept, vision and treatment, stills (the PPM), final — so you approve ideas before spending generation credits. It positions the brand and locks geography before the insight, reads the audience and client pulse, runs realism and dialogue passes before the vision, and reviews every generation as dailies before the cut.

## Ground rules the skill enforces

- Use AI for the impossible; keep the human emotion real.
- Keep the client's distinctive assets and core promise fixed; flex only the entry point, cast, language, proof and setting by region.
- Lock the place first; write natively, never dub humour; a native reviewer signs off every version; no AI-generated maps.
- Generated imagery never stands in for a product claim.
- No real-person likeness or voice without consent; no recreating existing ads or characters.
- Spec work is labelled as spec; AI use is disclosed per ASCI and platform rules.
