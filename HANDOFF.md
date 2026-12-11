# HANDOFF.md: Xyra budget and sponsorship work

Read this whole file before changing anything. Update it before you stop (see "Before you stop").

Last updated: 2026-12-12. Moved here from `xyra-regional-researchbase/00_meta/` on the owner's request, so the budget work lives apart from the knowledge base.

## 1. What this is

The money side of turning the owner's Rohingya-crisis knowledge base (`/Users/apple/Documents/xyra-regional-researchbase`, "the base") into a public geopolitical research AI, **Xyra**. The base is the product; this folder is its budget, its twelve-month plan and its sponsorship pitch.

The owner is seeking a **sponsorship**, not venture capital (owner, 2026-12-12). The amount is small on purpose and every line must survive line-by-line questioning: the owner's standard is "it should hold that standard" for a funder.

| Path | What it is |
|---|---|
| `budgets/budget-12-months-2026-12.md` | **The chosen plan.** Twelve months, cap **US$3,740 (BDT 467,500)**. Every line: named product, vendor price with date, working, USD and BDT; reserve built from named risks; quarter table; rules; alternatives rejected; sources |
| `budgets/budget-2026-12.md` | The one-month alternative, cap US$1,380. **Not chosen**; kept for reference. Its claim-extraction line still uses the old $0.008-a-document basis |
| `sprint-plan/sprint-plan-12-months.html` | Self-contained interactive page: 24 two-week sprints, 10 live checks, 12 outcomes, sliders, presets, money table, glossary. Every item has an expandable Explanation and an expandable Validation |
| `sponsor-deck/project/` | Source files of the sponsor deck (a claude.ai Slides artifact): `deck.json` (order, sections, fonts), `deck.css`, one `slides/<id>.html` per slide |

## 2. Published copies (claude.ai artifacts, private to the owner)

| Artifact | Slug | Last version | URL |
|---|---|---|---|
| Sprint plan | `299e0e7f-644f-497d-941c-8d7b299484f2` | `1797013504-7e8b` | https://claude.ai/artifact/694v7cJv3Mz5b9MXy8NwAR |
| Sponsor deck (Slides type) | `287455f3-64c3-4089-9c8b-524b71554a24` | `1797013501-6bcb` | https://claude.ai/artifact/5zjpKaKyZc6YrPMZJUHaaw |

- Sprint plan: republish with `publish_files`, `as: index.html`, `path` = `sprint-plan/sprint-plan-12-months.html`, `base_version` = the live version (check with `get_artifact`). Read mode is owner, so no `shared_live`.
- Deck: a Slides-type artifact. Before editing, call `list_files` and compare the live version with the one above: if it moved, the owner edited slides in the page; read those files with `read_file` and keep the edits. Send changed files with `publish_files` in mode `patch`, `as: project/...`. Read the type's `SKILL.md` (via `describe_type`) before restyling.
- The local files here are the source of truth only if the live versions still match the table.

## 3. Owner's decisions (do not reopen without the owner)

- **Twelve-month plan chosen** for the sponsor (2026-12-12). The cap may not be raised. Do **not** lower it or republish a changed cap without asking (an earlier agent did once, unasked; the owner objected).
- **Builder:** the owner alone with AI agents; **Claude Pro** (yearly), no separate coding agent ("Claude Pro will be enough").
- **All model calls through OpenRouter.** One API key and spending limit per budget line.
- **Owner's salary: BDT 15,000 a month** (US$1,440 a year at 125 BDT/USD).
- **Users:** the owner is the only user until week 40. **Testers only in Q4** (weeks 40 to 52), at most 10, and only after at least two regions are held.
- **Open source until the end of Q3.** Code only. Never published: third-party source texts (`01__myanmar_rohingya/sources/` in the base), API keys (`~/.config/xyra/`), the chat log (`~/.local/share/xyra/chat-log.jsonl`). What happens after Q3 is decided around week 36 and reported to the sponsor.
- **Region 1 public as a read-only site by week 12** (no AI answers for the public, free static host, $0).
- **Sponsor receives:** acknowledgement (no say over content); quarterly reports; a complete research paper on Xyra after the twelve months, sponsor acknowledged. **Unspent reserve: the sponsor decides** at year end.
- **Left out as "not necessary for now":** lawyer review, expert grading, security review, outreach.
- **Paid data:** NewsAPI.ai only after its terms allow storing and quoting articles in an AI tool, confirmed in writing. **ACLED excluded** (its terms bar building AI tools on its content).

## 4. The logic: how every number is built

Planning rate 1 USD = 125 BDT. Prices read from vendors' own pages on 2026-12-11 and 2026-12-12 (URLs in the budget file's Sources section).

**Measured inputs (from the base):**
- One answer = about 8,000 tokens in + 2,000 out (owner's chat log) on Claude Sonnet 5.5 ($2 / $10 per million) = **$0.036**.
- 149 text sources average about 4,900 tokens (characters ÷ 4). 598 claims from 166 source files = **3.6 claims a document**; a claim with quote and locator is about 75 tokens.
- Assumptions (not measured): 30 seconds to approve a claim; at most 10 hours a week approving; 22 working days a month; 5,000 documents in the year (owner decision).

**Prices per million tokens (OpenRouter, read 2026-12-11):** Claude Sonnet 5.5 $2 / $10 (batch $1 / $5); Claude Haiku 5.5 $0.10 / $0.50 (batch $0.05 / $0.25); GPT-6.2 Sol $2 / $10 (batch $1 / $5); Gemini 4 Hydrogen $1.50 / $7.50; DeepSeek V4.1 Flash $0.05 / $0.48; Qwen3 Embedding 8B $0.01; OpenAI text-embedding-3-large $0.13. OpenRouter fee 5.5% per card purchase ($0.80 minimum). Batch mode = half price, results within hours.

| Line | USD | Working |
|---|---:|---|
| A Claude Pro | 200 | $200 billed up front for the year (claude.com/pricing) |
| B1 Claim extraction | 28 | Extraction: Haiku batch $0.0006 a document + a quarter re-run on Sonnet batch ($0.012 each) $0.003 = $0.0036 × 5,000 = $18. Pilot in S3: 40 held sources × 20 prompt rounds × $0.012 = $9.60 → $10 |
| B2 Embeddings | 12 | ~28M tokens (5,000 × 4,900 + 18,000 claims × 75 + questions) × 3 passes = 84M × $0.01 = $0.84; budgeted at the dearer model ($0.13) = $10.92 → $12 ($3 a quarter) |
| B3 Evaluation | 335 | Per question: five answers $0.102 (Sonnet 0.036, GPT 0.036, Gemini 0.027, Haiku + DeepSeek 0.003) + grading 5 × $0.013 = $0.167; × 300 = $50 a full run. Runs: S4 50, S6 60, S10 15, S12 50, S17 20, S18 50, S22 20, S23 70. **$0.013 a graded answer is a planning figure, not measured** |
| B4 Owner's testing | 100 | Free models for building; 10 paid answers a working day × 22 × 12 = 2,640 × $0.036 = $95 |
| B6 Testers, Q4 | 270 | $90 a month × 3 = 2,500 answers a month; daily limit 90 ÷ 0.036 ÷ (10 × 22) = 11 each |
| F OpenRouter fee | 43 | 5.5% of each quarter's OpenRouter spend, rounded up: 9 / 6 / 6 / 22 |
| C Hosting | 110 | $0 to week 36 (Mac; free static host for the week-12 site). DigitalOcean 2 GB, $18 + 30% backups = $23.40 × 4 months + domain ~$15 (*est.*) |
| D NewsAPI.ai | 540 | $90 a month × 6 (weeks 27 to 52), gated on written terms |
| E Salary | 1,440 | 12 × BDT 15,000 |
| **Lines** | **3,078** | Quarters 721.50 / 463.50 / 777.50 / 1,115.50 |
| **Reserve** | **662** | Seven named risks: answers 50% dearer 285; a month of Claude Max 100; NewsAPI next plan 180; 4 GB server 40; 25% more documents 10; half the documents re-run on Sonnet 15; rounding and exchange 32 |
| **Cap** | **3,740** | BDT 467,500 |

History of the cap, so nobody repeats it: $26,400 → $20,700 (cuts) → $10,200 (single user in Q1) → $6,600 (measured $0.036, 5,000 documents) → **$3,740** (every line costed by product; salary added; testers Q4 only). Claude Pro corrected $204 → $200; claim extraction $40 → $28 (the $12 went to the reserve).

## 5. The sprint page: how it works

One HTML file, no build step, no network needed (web fonts may be blocked; it falls back). Key constants near the top of the script:

- `CAP=3740, SUB=3078, RES=662, BDT=125, DEFC=0.036, DEFD=5000`; `CPD=3.6, SEC=30, MAXH=10, MINLIM=5, WD=22, TESTERS=10, B6M=90`.
- `LN` line names; `LX` line explanations (named products and prices); `RISKS` [name, USD]; `Q` four quarters with budgets `b` per line; `RG` region names; `S` 24 sprints (`t` title, `w` why, `g` tasks, `k` done-when, `s` spend per line, `d` dependencies, `o` outcomes, `r` region index, `pl` pilot spend not counted as documents); `OUT` 12 outcomes; `CKX` check explanations; `GL` glossary.
- Functions: `model()` totals and documents (`docsS` from B1 spend, pilot excluded), `checks()` the 10 checks, `sprintVal()`, `outcome()`, `metrics()`, `render()`, `draw()`.
- **Invariants a change must keep:** sum of sprint spends per quarter ≤ `Q[i].b`; sum of `Q` budgets = `SUB`; sum of `RISKS` = `RES`; `SUB + RES = CAP` (check 10); busiest approval sprint ≤ 10 h/week (check 8: eight extraction sprints at $2.25 = 625 documents each = 9.4 h/week; giving one sprint more breaks it); no B6 spend before week 40 and at least two regions before it (check 6).
- **Test after every change** in a browser: the status line must read "All 10 checks pass · all 12 outcomes reached · all 24 sprints pass" (planned $3,072 of $3,078 as written); the "Stress test" preset should fail (4 checks as of 2026-12-12); open all validations and read the changed rows. The owner's rule: explanation and validation are **foundational**; every new item needs both, visible and expandable.

## 6. The sponsor deck

16 slides: cover, problem, approach (real claim CLM-104 from the base), demo, today, people, year, budget, safeguards, returns, independence, risks, ask, then appendices A (model prices, the $0.036 answer), B (usage × price for each AI line), C (the 300-question test). Palette navy `#14213D`, paper `#F7F5EF`, sand `#ECE8DE`, accent `#A63D2A`; EB Garamond headings, Public Sans text. Previewed only with fallback fonts.

**Placeholders the owner must fill (dashed boxes or brackets):** `[Your name]`, `[email]`; a real example of an AI error (problem slide); a screenshot of the analyst (demo); founder bio and two named supporters (people); start month and year (year); paper timing and venue (returns).

Owner's rating history: 7/10 before the last two passes; filling the founder, supporters and screenshot is what lifts it.

## 7. Open items

1. NewsAPI.ai: ask in writing whether articles may be stored and quoted in an AI tool (sprint 13 gate).
2. Measure the grading cost in the first test run (S4) and replace the $0.013 planning figure.
3. Choose the free host for the week-12 read-only site; check that short quotes with locators are acceptable for each saved source before it goes public.
4. The domain price (~$15) is an estimate; the DigitalOcean server has not been ordered.
5. Whether Claude subscription API credits (Max/Ultra) could pay for site calls is unchecked; not counted.
6. Re-cost the one-month budget's extraction line if that option is ever revived.
7. Deck placeholders (section 6).

## 8. Rules for any agent here

- Write for the owner in plain words; technical names only in brackets after the plain description.
- Never invent a price, statistic, quote or supporter. Mark estimates *est.* and say what is not measured.
- Ask before downloading or deleting anything. Never print or store API keys.
- Check every sum with a script before publishing; say what was and was not tested.
- The base's own rules live in `/Users/apple/Documents/xyra-regional-researchbase/AGENTS.md`; its evidence rules are unchanged by this work.

## 9. Before you stop

Update the date at the top, sections 2 (versions), 4 and 7, and add a row below.

## 10. Work log

| Date | Done |
|---|---|
| 2026-12-11 | Budgets written and re-costed (see AGENTS.md of the base for the full history up to this move). Sprint page built with live checks and expandable explanations and validations. |
| 2026-12-12 | Every line costed by product from vendor pages; salary added; cap $3,740. One-month plan re-costed ($1,380). Sponsor deck built (16 slides incl. appendices). Claim extraction $40 → $28 with a named pilot; reserve $662. Region 1 read-only public by week 12 added. Moved into this folder and pushed to a private GitHub repository. |
