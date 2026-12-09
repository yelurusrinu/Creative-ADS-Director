# Audience mind: one real person, built from real voices

Load at: step 7 (audience mind: the person file), step 8 (insight: the seven-question test draws on it), step 9 (the idea: write for this person), steps 10 and 12 (the panel seats are grounded in the same verbatims). Desk sources and comment scans: `pulse.md`; region detail: `geography.md`; insight templates and the test: `india-insight.md`; the panel: `audience-panel.md`.

Step 7 sits between the pulse and the insight. The pulse tells you what the crowd feels; this step finds **one person** and what they think but won't say. The insight at step 8 is written from inside that person's head, never from a label.

## 1. Anti-bias rules (read first; all hold at every step)

| # | Rule | Why | Tag |
|---|---|---|---|
| A1 | **AI stress-tests insights; it never originates them.** Every "thinks but won't say" line traces to a real verbatim found in desk sources. A line with no source is marked `speculative` and cannot carry the insight. | LLM personas reproduce group-level patterns but are unreliable for individuals, flatten variance and drift to stereotype (Argyle et al. 2023; flattening and WEIRD-bias preprints 2025–26) | (source) |
| A2 | **Names and an interview, never labels.** Build the person from concrete implicit details (name, street, phone, this month's money); question them like an interviewer. Never write "You are a 34-year-old Tier-2 woman". | Interview-style prompts and name cues gave less stereotyped, better-aligned answers than explicit demographic labels (Lutz et al., EMNLP Findings 2025) | (source) |
| A3 | **No default North India.** Pin state, city, neighbourhood, language mix, food and festival explicitly. "Indian" never stands alone. The city follows the setting-city rule in `idea-ledger.md` (no city from the last 3 rows; rotate regions). | Models over-select Central and North India as the "default" and score 13–21% on region-specific questions (INDICA, arXiv 2601.15550, preprint) | (verify) |
| A4 | **Two to three contrast sketches before you pick one.** Sketch 2–3 people in the segment who differ by region, generation or money; keep the one with the best-sourced tension. | A single static persona reinforces stereotype (arXiv 2601.15488, preprint) | (verify) |
| A5 | **System-2 self-check.** Ask: "Which details are stereotype or exotic? What would a real person from here find false or cringe?" Cut each one. | Deliberate-reasoning prompts with a persona reduced stereotyped judgements (arXiv 2404.17218) | (verify) |
| A6 | **Real private thoughts are petty, practical and contradictory.** No therapy-speak, no festival-spice-family-drama shorthand, no upper-caste urban default. | Expected failure modes of persona text | (synthesis) |
| A7 | **Desk sources skew.** Reddit, Quora and English Instagram skew urban, English-speaking, young and male. For homemakers, Tier 2/3 and non-English audiences, mine regional-language YouTube comments and vernacular review text. | No demographic data retrieved; inference from source mix | (synthesis) |

## 2. Desk mining: where the unsaid lives

Capture **verbatims, not summaries**. Tag each one `say` (what people state in public), `think` (what slips out anonymously, in a search box or a 2-star review) or `do` (what behaviour traces show). A theme becomes an insight candidate only when it shows up in **two or more source types** (synthesis).

| Source | What to pull | Tag it usually yields |
|---|---|---|
| Google autocomplete and "how to" | Stems in English, Hinglish and the regional language: "why does my…", "is it normal…", "how to stop…", "kya … sahi hai", "how to … without …" | think, do |
| 2–3 star reviews (app store, Amazon, Flipkart) | The ambivalent middle: "good but…", "I still use it because…" | think |
| Indian subreddits | r/india, city subs, r/IndianTeenagers, r/indiasocial: confessions, "unpopular opinion", "am I the only one" | think |
| YouTube comments | Category vloggers, old ads of the brand and rivals; nostalgia comments show cultural codes | say, think |
| Instagram meme pages | The joke format shows the shared but unspoken frustration | think |
| Quora India | "Why do Indian parents…" style questions: generational tension | say |
| WhatsApp-forward culture | Only through public proxies (fact-check sites, meme compilations); forwards are private | say |

Google itself frames India's "how to" queries as signals of unmet need (Think with Google, Year in Search) **(company claim)**. No independent study links social-listening insights to better ad results, so treat desk mining as hypothesis generation, then triangulate **(source: evidence gap)**.

## 3. The person file (step 7 output)

Internal working file; the default output shows the short version (§5).

```
PERSON        [first name + surname that fits the region and community, never a type]
WHERE         [state · city · neighbourhood · home: rooms, who lives there] (city per ledger rotation; one line why this city)
LANGUAGE MIX  [e.g. Marathi at home, Hinglish at work, English on Instagram]
DAY MAP       [hour by hour, 6–10 rows; mark where the category physically appears: time, place, hands, who else is present]
PHONE         [handset tier, data plan, the 4–5 apps used daily and when]
MONEY         [what came in this month, what is fixed, what is left on the 25th, who decides spends]
CATEGORY      [what they use now, how they choose, the last time it annoyed them]
SAY / THINK / DO  [table below, 6–10 rows, every think line sourced]
JOB           [JTBD statement]
CODES         [residual · dominant · emergent]
OBJECT MEANS  [what the product's object means in Indian domestic life]
PSYCHO-LOGIC  [what the irrational-looking behaviour is really for; costly signal the brand could make]
SELF-CHECK    [stereotypes cut (A5), speculative lines flagged]
```

**Interview, don't narrate (A2).** Fill the file by asking the person questions in order: what did you do this morning · when did [category] last annoy you · what did you pay and did it feel right · who did you complain to · what would you never tell your mother / your sister / your boss about this. Answers must reuse the mined verbatims; anything new is `speculative`.

### Say / think / do map

| Say (public) | Think, but won't say | Do (behaviour trace) | Source + type |
|---|---|---|---|
| "[line]" | "[line]" | [action] | [autocomplete stem / 2-star review / subreddit post / YT comment / meme] · tag |

Rules: every `think` cell quotes or closely paraphrases a found verbatim with its source; the gap between a `say` and a `do` in the same row is where tension lives. Stated reasons are System 2 hypotheses; test them against `do` traces **(synthesis)**.

### Jobs-to-be-done

`When [situation, from the day map], I hire [product] to [functional job], so I can [emotional + social job].`

The milkshake case: commuters hired a shake as a long-lasting, one-handed breakfast that filled a boring drive; demographic segmentation had missed it (Christensen, HBS Working Knowledge) **(source)**. Always write the emotional and social job, not only the functional one.

### Cultural code map

Semiotics studies the culture, not the consumer (Lawes 2002) **(source)**. Sort the category's visual and verbal cues from 20–40 ads, packs and posts into three codes (Williams' residual / dominant / emergent, used by British marketing semiotics) **(source)**:

| Code | Means | Category cues found | Use |
|---|---|---|---|
| Residual | What has gone before | [..] | Nostalgia, inversion (Cadbury 2021 reversed its own 1993 film) |
| Dominant | What every rival says now | [..] | Goes on the negative list at step 9 |
| Emergent | Where things are heading | [..] | Often where a fresh idea lives |

Before importing any global insight, ask: **does this code mean the same thing here?** "Dirt is Good" underperformed in India because dirt codes as disease; Lowe Lintas told the stories behind the stains instead (afaqs origin story) **(company claim)**.

### What the object means in Indian domestic life

The Indian reframe, inferred from the classic cases **(synthesis)**:

1. Name the product's literal function: stain removed, wall painted, sweet eaten, search answered.
2. Find what that object means at home: a stain is a story of what the child did (Surf Excel "Daag Acche Hain"); meetha means something good is happening (Cadbury "Kuch Meetha Ho Jaaye"); a home is who you are (Asian Paints "Har Ghar Kuch Kehta Hai"); search can mean reunion (Google "Reunion"); a chair means ambition (Fevicol "Kursi Pe Nazar") **(company claim, trade press)**.
3. Find the tension inside that meaning (a mother's fear of dirt against wanting a child with good values).
4. Dramatise one specific ritual or moment that resolves it.

Desai-style reading (*Mother Pious Lady*): take a phrase or artefact of middle-class life (a matrimonial ad, a scooter, a pressure-cooker whistle, a good-morning forward) and ask what it reveals about the values people perform against those they actually hold **(synthesis)**.

### Psycho-logic pass

Ask what the irrational-looking behaviour is really for: status, safety, self-image, social proof, loss aversion. Look for a **costly signal** the brand can make, since costly effort conveys trust that cheap talk cannot (Sutherland, *Alchemy*, via secondary summaries) **(verify)**.

## 4. Feeding the insight (step 8)

Write the insight from the file: **observation** (a `do` trace, quoted) → **"but…"** tension in first person ("I want X, but I fear / feel Y", from a `think` line) → **insight** (the truth that explains it) → **brand role**. Aim the insight at a feeling-tension, not a product benefit: emotional campaigns beat rational ones on large business effects (Binet & Field, IPA) **(source)**.

The seven-question insight test lives in `india-insight.md`. The two added there come from this work **(synthesis)**:
- **Squirm test.** Would this person wince or laugh in recognition? "If you can't feel the squirm in it, you haven't found the tension." (Selfstorming framework, a commercial tool site) **(synthesis)**
- **Competitor-paste test.** Paste the insight into the main rival's brief. If it still fits unchanged, it is an observation, not your insight.

Also run the evidence check: the tension appears in at least two independent source types from §2.

## 5. Short person file (default output)

Six lines at most, shown before the insight:

```
PERSON   Name, neighbourhood, city (why this city) · household · language mix
DAY      the 2–3 hours where the category lives
MONEY    one line · PHONE one line
THINKS   "verbatim-based line" (source type) · say vs do gap in one clause
JOB      When …, I hire … to …, so I can …
CODE     emergent code used · object means …
```

## 6. The real-life test (R-real, hard)

Run at step 9 on every shown idea, at step 11 on every scene and line, and at step 14. Gate R-real in `checklists.md`. It exists because a clever, writer-made idea (an obeying flat) was rejected as "Not real life" (`feeling-engine.md`).

1. **Start from a moment, not a mechanism.** Write the observed moment (a `do` trace or the step 8 truth detail, with its source) before any device. If the idea began as a rule, an object or a metaphor, it fails.
2. **Every action:** a real person in that city, class and age would do exactly this. Name the source (verbatim, review, comment, the person file) or "observed pattern".
3. **Every line:** someone there would say exactly these words. Take the speech pattern from the §2 quotes: their code-switching, terms of address, half-sentences, what they say instead of what they mean. No line that only a copywriter would write.
4. **Writer constructs need a reason.** Invented rules, symbolic objects, metaphors made literal, talking objects, magic: each needs a one-line reason; at most one impossible beat, never the premise, and the feeling must still come from the real moment (`house-style.md` H1).

```
Real life    ✓ moment: "[observed moment]" (source type) · lines from: [quote register] · constructs: none | 1: [construct] because [reason]
```
