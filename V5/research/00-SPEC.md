# SPEC FOR RESEARCH AGENTS: Telugu Smart Investor, V5 roadmap briefs

Today's date in this project: **25 Dec 2026** (the live web is also at this date; **your own training knowledge is older, so every rate, limit, rule, subsidy, tax figure and scheme status MUST be verified on the live web, never from memory**).

## 0. What you are doing
You are one of several researchers. You get a batch of topics from `V5/research/shortlist.json` (field `batch`). For each topic you do **live web research** and write a **final-quality research brief** plus a **JSON record**. The lead will assemble all briefs into one roadmap document, so your output must be final-quality, consistent and self-contained.

Channel: **Telugu Smart Investor** (YouTube Shorts, 45 sec). Mission: help ordinary Indians discover, understand and evaluate investment opportunities and alternative income. Think **investment researcher first, YouTube creator second**. Not a generic personal-finance channel.

## 1. Hard content rules
- No individual stock picks; no ETFs/ REITs/ InvITs/ SM-REITs (those belong to Series 2); no crypto; no MLM; no episode that is mainly "how a scam works". Fraud/ legal/ due-diligence risk inside a legitimate topic is mandatory, one block, not the whole episode.
- No fabricated numbers, interviews, personal experience or "years of expertise". No guaranteed-return language.
- Never compare gross business revenue with FD interest. Separate: operating profit vs investment return; rental yield vs appreciation; advertised vs realised vs post-tax return for financial products.
- Classify each topic honestly: **Passive**, **Semi-passive** or **Active (daily involvement)**. Do not call a business passive because it "can be managed by employees".
- Every figure you use in the brief must be one of: `[OFFICIAL]` (government/ regulator/ company filing/ official rate card, with URL + date), `[INDUSTRY]` (association/ credible report), `[PRESS]` (reputable publication), `[OPERATOR]` (operator/ business page), `[ASSUMPTION]` (your stated assumption, inputs labelled), `[UNVERIFIED]` (could not verify). Never present an assumption as a fact.
- Each source gets: URL (must have actually loaded), the document's own date or "as-of" date, and `fetched 2026-12-25` (or the actual fetch date). If a government site is JS-heavy, try: raw HTML, a PDF/ gazette copy, PIB, the ministry's other pages, `curl` via bash. If still unreachable, mark `[UNVERIFIED]` and say exactly what must be checked before scripting. **Do not fill gaps with invented values.**
- If economics vary by state/ city/ operator, state the variation and (for Telugu audiences) prefer Andhra Pradesh/ Telangana evidence where available.

## 2. FD benchmark
Read `V5/research/fd-benchmark.md` and follow its rules (SBI rate card dated 15-12-2026, 31.2% primary tax assumption, 20.8% and 0% sensitivities, same period, same amount).

## 3. Telugu writing rules (hooks and verdicts)
- Write in **Telugu script, keeping English financial/ product terms in English** (as spoken in Telugu YouTube), e.g. "Car రెంటల్‌లో అసలు profit ... utilisation, depreciation ...". Short sentences, spoken style, easy for a layperson.
- **Hook (0-5 sec): 1-2 sentences.** The first sentence must itself create an information gap: a surprising verified number, a contradiction, or a hidden opportunity. No definitions, no "Have you heard about...", no long setup, do not reveal the answer, do not promise guaranteed income. A number appears only if verified (cite it) or if it is explicitly labelled illustrative in the brief (the Telugu line can say "ఉదాహరణకు"). Each hook must have a *fresh* structure; do **not** reuse the user's example structure ("మన ఇంట్లో కారు ... నమ్ముతారా?") and do not reuse the same opening pattern across your batch. 
- **Verdict (final 8 sec): 3-5 Telugu sentences**, written like a deeply researched analyst: where the money actually comes from, the biggest hidden cost, the condition that must hold, who should avoid it, and the single insight to remember. Specific to this opportunity. Banned generic endings: "worth considering", "high risk", "good opportunity", "suitable for experienced investors" (as the whole verdict). Do not fabricate personal experience.
- The Telugu will be proof-read by the channel owner; still make it correct and natural.

## 4. Scoring (0-10, honest, use the full range; at most 1-2 topics in your batch may score 9+ on any criterion)
`viral` (immediate curiosity; a 9+ needs a verified, surprising fact), `usefulness` (meaningful financial lesson), `accessibility` (can the intended audience realistically act on it), `differentiation` (overlooked angle vs generic YouTube), `research` (claims/ economics verifiable with the evidence you actually found), `attractiveness` (genuine economic case vs FD/ alternatives after costs, tax and risk), `storytelling` (explainable in one Short with one central insight).
Lead computes the weighted overall: viral 20%, usefulness 20%, attractiveness 15%, differentiation 15%, research 15%, accessibility 10%, storytelling 5%.
Low `attractiveness` is allowed and can still make a valuable episode ("why this looks profitable but isn't"), but if `research` < 6 or `usefulness` < 6, set `status` = `REPLACE`.

## 5. Replace protocol
If research shows a topic is not researchable (no verifiable economics), not legitimate/ not accessible (e.g. retail cannot participate), duplicates another shortlist topic, or has no meaningful financial lesson: set `"status": "REPLACE"`, give `replace_reason` with evidence, and **propose a replacement** from the `reserve` list in the JSON or your own idea (with category and one-line angle). Still write a short brief (items 1, 3-4, 12 only) showing what you found. Do not silently rewrite the topic.
If the verified facts change the story (e.g. scheme closed, limit changed), **follow the facts** and change the angle; say so in `angle_change`.

## 6. Output files (create these exactly; one pair per topic)
- `V5/research/briefs/dayNN.md`  (NN = two-digit day, e.g. day08.md)
- `V5/research/briefs/dayNN.json`
Use the `create` tool (no shell redirection). Make the `briefs` directory exist first (it will already exist). End with a short summary message: list each day, status PASS/REPLACE, data status, and the 3 most important unverified items across your batch. Do not paste full briefs into the final message.

### 6a. Brief markdown template (final-quality; 550-900 words per brief, excluding the source table; Day 7/ Day 8 may go to 1,500)
```
### Day NN — <Topic title> (<Weekday DD Mon YYYY>)
**Category:** ... · **Class:** Passive | Semi-passive | Active · **Capital band:** Micro/Low/Mid/High/Very high (₹ range) · **Audience:** ... · **Data status:** A/B/C

1. **Topic and unique angle:** ...
2. **Suspenseful Telugu hook (0–5 sec):** "<Telugu>"  
   *Hook support:* <which verified fact/ illustrative number it rests on, with [S#]>
3. **Core concept (how it works):** ...
4. **How money is generated (actual revenue mechanism):** ...
5. **Entry requirements:** capital · eligibility · permissions/ licences · practical requirements
6. **What to investigate before scripting:** 4–6 numbered research questions (mark those already answered ✔ with [S#])
7. **Financial model:** table of inputs → initial investment, recurring costs, gross income, platform/ intermediary commission, maintenance & operating costs, taxes/ charges, depreciation, vacancy/ idle losses, net income, break-even, annualised return/ yield (only if meaningful), worst case, exit & liquidity. Every input tagged [S#]/ [ASSUMPTION]/ [UNVERIFIED]. If evidence is not enough, do NOT invent: list exactly what must be researched.
8. **Hidden costs beginners overlook:** ...
9. **Risks:** financial · operational · legal/ regulatory · liquidity · fraud/ due-diligence (one block)
10. **FD comparison:** benchmark, tenor, rate, tax assumption, post-tax FD value vs the opportunity's post-tax outcome, same period. State clearly who wins and by how much, and under what condition the answer flips.
11. **Final verdict direction:** the analyst answers to the 10 questions in compact form: attractive? · where the money comes from · biggest hidden cost · what most people misunderstand · conditions for it to work · who benefits · who should avoid · return worth capital+effort? · FD/ alternative better? · the single insight. Then the **Telugu verdict (3–5 sentences)**.
12. **Research sources:** table | # | Source | URL | Source date / as-of | Type | Used for |
13. **One central takeaway:** one sentence (English) + Telugu one-liner.
**45-sec Short map:** 0–5 hook · 5–15 central opportunity · 15–28 ONE number · 28–37 hidden risk/ surprising reality · 37–45 verdict + takeaway (one line each, specific to this topic).
**Verification checklist before scripting:** items still [UNVERIFIED] or likely to change by the script date.
```
### 6b. JSON record
```
{
 "day": 12, "topic": "<final title>", "category": "<Rental | Property | Business | Farming | Bonds/Govt | Retirement | Gold | Insurance | Alternative>",
 "audience": "<segments e.g. Salaried, Retirees>", "capital_band": "Micro|Low|Mid|High|Very high (use 'Low–Mid' style for spans)", "capital_detail": "<₹ range with basis>",
 "income_model": "<how money is generated, ≤ 20 words>", "passive_class": "Passive|Semi-passive|Active",
 "unique_angle": "<≤ 30 words>", "hook_concept": "<English one-line direction of the Telugu hook>", "hook_te": "<Telugu hook>",
 "verdict_direction": "<English ≤ 40 words, specific>", "verdict_te": "<Telugu verdict>", "takeaway": "<English one sentence>",
 "scores": {"viral":0,"usefulness":0,"accessibility":0,"differentiation":0,"research":0,"attractiveness":0,"storytelling":0},
 "score_notes": "<≤ 40 words justifying the extremes>",
 "data_status": "A|B|C",  // A = official data available, B = partly, C = economics not public
 "status": "PASS|REPLACE", "replace_reason": "", "replacement_proposal": "", "angle_change": "",
 "research_priority": "High|Medium|Low", "priority_reason": "<what is volatile or unverified>",
 "verified_facts": ["<short fact + [S#] + as-of date>", ...],
 "unverified": ["<item still to verify>", ...],
 "fd_comparison_summary": "<one sentence: opportunity post-tax vs FD post-tax and the flip condition>"
}
```
Ensure the JSON is valid (double quotes, no trailing commas, no comments).

## 7. Quality bar before you finish each topic
Topic: genuinely different, relevant to Indian viewers, real financial mechanism, enough evidence. Financial: realistic, gross vs net separated, hidden costs, fair FD comparison, labelled assumptions, honest risks. Content: hook stops scrolling, angle differs from generic videos, one surprising insight, simple to explain, verdict adds real value.

## 8. Concept ownership (explain fully only on the owner day; elsewhere reference in one line)
- Utilisation × depreciation × damage for rented assets: owner Day 7 (Self-Drive Car Rental).
- Net rental yield after all costs: Day 12. Subsidy-adjusted return: Day 19 (PMEGP). Franchise fee/ royalty/ fixed-cost break-even: Day 27 (Amul). Default-risk break-even (spread ÷ loss-given-default): Day 29 (P2P). Insurance-as-investment IRR: Day 35. Bond interest-rate (price) risk: Day 45. Collectible buy-sell spread: Day 69. Fund fees, carry, J-curve: Day 83.
