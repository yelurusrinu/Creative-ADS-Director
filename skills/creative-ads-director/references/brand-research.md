# Brand research: from a brand name to a one-page dossier

Load at: step 1 (brand research), step 2 (brief: prefill from the dossier), step 4 (positioning: the rival map sets the stance and the enemy), step 9 (the idea: concrete markers, the only-this-brand test, rivalry play), step 10 (panel: the rival-loyalist seat), step 25 (compliance: claims and regulation). Sector rules: `sector-playbooks.md`; non-India markets: `markets.md`; assets and positioning: `positioning.md`.

The user may give only a name ("Zomato", "make me an ad for Bisleri"). Research the brand before asking anything; ask only for what research can't find. Ideas are new combinations of old elements, so the quality of the inputs caps the quality of the idea (Young's "gather raw material" step, via Farnam Street). Concrete facts, quotes and objects fed into ideation reduce generic AI output (Galton's Law paper, arXiv 2509.25767).

## 0. Before searching

| Check | Action |
|---|---|
| A brand skill or playbook is available in this session (e.g. a `<brand>-brand-check` skill, a brand-guidelines skill, a brand kit in a connected tool) | Load it first. It binds **voice, naming, distinctive assets and approved lines** (end lines, taglines) and overrides the web on those; cite it as the brand book. It does **not** decide what is shipped (§3 rule 3) |
| The name is ambiguous (several companies, a parent and a product, a regional namesake) | Ask one question: "Which one: A (category, country) or B?" Then continue |
| Product vs parent | Research the product or app being advertised, not the holding company (sector diagnosis rule, `sector-playbooks.md`) |
| Market | Default to the brand's home market, or India if the user works there; say which you assumed |
| Files the user gave (deck, brief, packshots, brand book) | Read them before the web; they outrank web sources |

## 1. What to find

Time-box: about 10–20 searches and 5–10 page reads for a known brand; stop when every row below is filled or marked as a gap.

| # | Field | What to find | Typical sources |
|---|---|---|---|
| 1 | **What it is today** | What the product actually does now, the variants/SKUs or app features that are live, price band, where it is sold. Separate **shipped** from **announced / beta / roadmap**: only shipped features may appear in the ad | Product pages, app store listing and its "What's new" history, pack shots on retailer listings, help centre |
| 2 | Category and competitors | Sector (by this product), purchase type, leader / challenger / niche, 3–5 named competitors; the top 2–4 go into the **rival map** (§1a). Their ads from the last 12 months stay on the step 9 ban list for copying | Trade press, market-share reports (note the year), competitors' own channels |
| 3 | Positioning and line in use | Current tagline and platform, the claim the brand leads with, how long it has run | Brand site hero, latest ads, brand's social bios, trade press on the campaign |
| 4 | Distinctive assets | Logo, colours (HEX if published), typeface, sound/sonic logo, jingle, characters or mascots, pack shape, recurring line or device. Note which are famous and which are new | Brand book or press kit, ads archive, packaging photos |
| 5 | Past ads | 3–5 notable ads or campaigns: what the idea was, which device, how it was received, results if published. Also what flopped or drew backlash | Brand YouTube/Instagram, Ads of the World, Campaign/afaqs/exchange4media/Social Samosa, award archives (Cannes, D&AD, Effie, IPA) |
| 6 | Audience and markets | Who buys vs who uses, segments, cities/regions, languages the brand already advertises in | Brand's own targeting cues (languages of its ads), investor material, trade interviews with the CMO |
| 7 | Recent news | Launches, funding, leadership change, results, partnerships in the last 6–12 months | News search sorted by date |
| 8 | Controversies and red flags | Recalls, regulator actions, ASCI complaints, boycotts, lawsuits, data or safety incidents, a past ad that was pulled | News search "[brand] controversy / ASCI / boycott / recall / lawsuit" |
| 9 | Voice | How the brand talks: register, language mix, humour, words it avoids. Quote 2–3 real lines from its channels | Brand's social posts, app copy, push notifications, brand book if public |
| 10 | Regulation for the category | Sector rules that bind the ad (claims, mandatory supers, age limits, comparative ads, AI labels) | `sector-playbooks.md`, `markets.md`, regulator sites (ASCI, SEBI, IRDAI, FSSAI, RBI) |
| 11 | Proof available | Any claim the ad could use, with its substantiation (test, certification, official figure) | Brand site footnotes, regulator filings, third-party tests |

## 1a. Rival map

Rivals are a planning input, not only a ban list. Map the **top 2–4 rivals**: the direct ones plus **one indirect rival or substitute** (what people use instead: a habit, another category, doing nothing). Two sources per fact, as everywhere; a single source is (verify), no source is a gap.

| Field | What to find | Typical sources |
|---|---|---|
| Positioning and promise | The line in use and the promise it makes | Rival's site hero, latest ads, social bios |
| Distinctive assets | Logo, colour, sound, character, pack, recurring line; which are famous | Ads archive, packaging, trade press |
| Last 12 months of ads | Each ad: tone, device, setting (city, home, street), year | Rival's YouTube/Instagram, afaqs, Campaign India, Social Samosa, exchange4media |
| Who they own | The audience, cities or regions, moments and CEPs the rival is linked to | Their ads' casting and settings, their targeting languages, trade interviews |
| Where they are weak | Repeated complaints and gaps: 1–3 star reviews, comment threads, Reddit, app-store replies; what they never show | Reviews, comments, subreddits (`audience-mind.md` §2) |
| Share and status | Leader / challenger / niche and share, **only if sourced and dated**; otherwise "gap" | Filings, market reports (note the year), trade press |
| Public rivalry | Any ad war or open banter (e.g. Coke vs Pepsi; Zomato vs Swiggy billboard and social banter; Rapido vs Ola/Uber): what each side did, how audiences reacted, any complaint or ruling | Trade press, news, ASCI decisions |

Output (internal working table; ≤4 rows in the default dossier):

```
RIVAL     | line & promise | assets | last ads (tone · device · setting) | owns | weak spot | share/status | rivalry
[A, direct] …
[B, direct] …
[C, substitute] …
```

The map feeds the stance, the enemy and the white-space table at step 4 (`positioning.md` §6a), the rivalry-play territory at step 9 (`creative-director.md` §3.3), the ban list (rival ads are never copied) and the rival-loyalist panel seat (`audience-panel.md`).

## 2. Source priority

Use the highest tier that answers the question; drop to a lower tier only to fill a gap, and say so.

| Tier | Sources | Use for | Treat as |
|---|---|---|---|
| 1 | Brand book or skill in session; files the user supplied | Voice, naming, assets, approved lines, mandatories | Binding for those; not evidence of what is shipped |
| 2 | Brand's own site, product pages, help centre; **app store listing and release notes** | What is shipped today, price, features | Fact for what exists; **company claim** for any benefit |
| 3 | Brand's own social channels and ad archive | Voice, past ads, current campaign | Fact for what ran; company claim for results |
| 4 | Filings and regulators (annual reports, DRHP/prospectus, stock-exchange filings, ASCI decisions, court orders) | Scale, revenue, disputes, rulings | Fact, dated |
| 5 | Trade press (afaqs, Campaign India/Asia, exchange4media, Social Samosa, Storyboard18, The Drum, Adweek, WARC) and award entries | Campaign history, agency, results | Reported; award-entry results are self-reported |
| 6 | General news | Recent events, controversies | Reported; check the date |
| 7 | Blogs, aggregators, AI summaries, Wikipedia | Leads only | Never cite alone; follow to a higher tier |

## 3. Fact-check rules

1. **Two sources** for any fact the ad or the dossier relies on (a feature, a number, a date, a past result). One source → mark **(verify)**; no source → leave it out.
2. **Mark company claims.** Anything the brand says about itself ("India's most trusted", "10 min delivery", download counts, award-entry results) is tagged **(company claim)** until a tier-4/5 source confirms it.
3. **Shipped, not promised.** What is shipped is decided by current product evidence: the app store listing and its release notes, the product site, recent dated press, or a live build, checked today. A brand playbook binds voice, naming, assets and approved lines only; it is not shipping evidence. A feature appears in the script only if it is live in the target market on the date of writing. Announced, beta, waitlist, "coming soon", regional-only features, and anything the playbook describes but the evidence calls roadmap, go under *Not for the ad*, each with an open question to the user. This also guards the AI-risk pass (A3: no depiction acting as a claim the product can't back).
4. **Date everything.** Every number carries its year; market shares and user counts older than 2 years are marked stale.
5. **Never invent.** No statistic, quote, result or award without a source. If a field stays empty, write "gap" and either ask the user or design the idea so it doesn't need it.
6. **Use the five output tags** (source), (company claim), (vendor), (synthesis), (verify); convert legacy tags from reference files with the legend in `SKILL.md`.
7. **Controversy beats cleverness.** If a red flag touches the idea's territory (a past backlash, a regulator ruling), the idea must avoid it or the dossier must say why it is safe.

## 4. What to ask the user (only these, only if research didn't answer)

| Ask | Why research can't find it |
|---|---|
| Spec or commissioned? Client contact and approver | Private |
| Objective and the business number (brand-building, launch, performance; measurement proxy) | Internal; default brand-building and say so |
| Mandatories, budget ceiling, "No AI" or disclosure clauses | Contractual |
| Real packshots and logo files | Must be real assets, never generated |
| Which market and language, if the brand runs in several | Choice, not fact |
| Anything off-limits (topics, competitors, celebrities) | Internal |

Ask at most five questions, in one message, with your default for each. If the user said "just do it", proceed on the defaults and list them.

## 5. Output: Brand dossier (one page)

The default output shows the dossier at **≤15 rows**: ★ rows first, unstarred rows only while under the cap. Each row cites short source keys [1], [2]… (plus (company claim) or (verify) where they apply); a compact numbered source list follows (one line each: publisher or page, date, URL). Keep the full table in the pack.

```
BRAND DOSSIER — [Brand] ([product/SKU]) · [market] · researched [date]
Brand skill / book loaded: [name | none found] (binds voice, naming, assets, approved lines)

★ What it is today     [one line: what it does, live features/SKUs, price band]  [1][2]
★ Not for the ad       [announced / beta / roadmap / playbook-only / other-market features] → open question  [n]
★ Category & role      [sector] · [leader | challenger | niche] · competitors: [A, B, C]  [n]
★ Rival map (≤4 rows)  [A: line · owns [CEP/audience] · weak: [..] · last ad: [tone, device, year] · rivalry: [.. | none]]  [n]
                       [B …] · [C, substitute …]  (rival ads → banned for copying at step 9)
★ Line & positioning   "[tagline in use]" since [year]; leads with [claim] (company claim)  [n]
★ Approved lines       [from the brand book | "none: line in use only"]
★ Distinctive assets   [logo, colours #HEX, type, sound, character, pack] — famous: [which]  [n]
★ Past ads             [campaign, year, device, result/reception] ×3 — backlash: [any]  [n]
★ Audience & markets   buyer: [who] · user: [who] · regions/languages: [..]  [n]
★ Voice                [register, language mix, humour]; real lines: "…", "…"  [n]
  Recent news (12 mo)  [dated items]  [n]
★ Red flags            [controversies, rulings, sensitivities] — or "none found"  [n]
★ Regulation           [sector rules that bind this ad; mandatory supers]  [n]
  Proof available      [claim + substantiation] or "none: use no claims"  [n]
★ Gaps / asked user    [what research couldn't find; questions sent]

Sources: [1] [publisher, page] · [date] · [URL]   [2] …
```

The dossier feeds: the brief (step 2), sector record (step 3), fixed vs flex assets (step 4), the concrete markers and the banned list of obvious ideas, the rival map (stance, enemy and white space at step 4; rivalry play at step 9; the rival-loyalist panel seat at step 10), the brand's last ads and competitors' recent ads (step 9, `originality-engine.md` E0–E2), and the claims check (step 25).
