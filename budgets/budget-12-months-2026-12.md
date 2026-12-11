# Twelve-month budget (costed 2026-12-11)

**Hard cap: US$3,740 (BDT 467,500) for 12 months.** Set once; not to be raised. Budget lines US$3,078 plus a reserve of US$662 sized by named risks. Replaces the earlier US$6,600 estimate, whose lines were padded and not costed product by product.

Basis: built by the owner with AI agents (no hired developers); model calls through OpenRouter; planning rate 1 USD = 125 BDT. Every price below was read on 2026-12-11 from the vendor's own page unless marked *est.*

**Owner decisions (2026-12-11):** the owner is the only user and tester until the final quarter; up to 10 test users in Q4 only, and only once at least two regions are held; Claude Pro is enough for coding (no separate coding agent); the code is open source until the end of Q3; the owner's salary is BDT 15,000 a month.

## Measured inputs

| Input | Value | Source |
|---|---|---|
| Cost of one answer | **$0.036** | Owner's chat log: about 8,000 tokens in and 2,000 out per answer, follow-ups included, on Claude Sonnet 5.5 at $2 / $10 per million tokens (8,000 × $2/M + 2,000 × $10/M) |
| Documents in the year | **5,000** | Owner decision |
| Tokens per document | **about 4,900** (median 2,000; 90th percentile 11,500) | The 149 text sources held in the base now (characters ÷ 4) |
| Claims per document | **3.6** | 598 claims from 166 source files held now |
| Tokens per claim | **about 75** | Claim, quote and locator, measured on the 598 claims |

## Budget

| # | Line | Named product and price (per million tokens: in / out) | Working | USD | BDT |
|---|---|---|---|---:|---:|
| **A** | **Claude Pro, yearly** | Anthropic Claude Pro: $200 billed up front for the year ($17 a month; $20 if billed monthly) | Paid in Q1 | **200** | **25,000** |
| **B** | **OpenRouter API use, with the fee** | | | **788** | **98,500** |
| B1 | Claim extraction | **Claude Haiku 5.5, batch** ($0.05 / $0.25); documents the checker rejects are re-run on **Claude Sonnet 5.5, batch** ($1 / $5) | Extraction: 7,000 tokens in + 1,000 out on Haiku batch = $0.0006 a document; a quarter of documents re-run on Sonnet batch at $0.012 each adds $0.003; $0.0036 × 5,000 = $18. Pilot (S3): 40 held sources × 20 prompt rounds on Sonnet batch × $0.012 = $9.60, rounded to $10. $18 + $10 = $28 | 28 | 3,500 |
| B2 | Embeddings for search | **Qwen3 Embedding 8B** ($0.01), multilingual | Claims, questions and full source text ≈ 28M tokens, embedded three times = $0.84. The line ($3 a quarter) covers a switch to OpenAI text-embedding-3-large ($0.13) | 12 | 1,500 |
| B3 | Evaluation (the 300-question test) | Answers from five models: **Claude Sonnet 5.5** ($2 / $10), **GPT-6.2 Sol** ($2 / $10), **Gemini 4 Hydrogen** ($1.50 / $7.50), **Claude Haiku 5.5** ($0.10 / $0.50), **DeepSeek V4.1 Flash** ($0.05 / $0.48). Graded by **GPT-6.2 Sol, batch** ($1 / $5); GPT's own answers graded by **Claude Sonnet 5.5, batch**, so no model marks itself | Answers $0.102 + grading 5 × $0.013 = $0.167 a question; a full run of 300 = $50. Runs: S4 $50, S6 $60 (with region 1 questions), S10 $15, S12 $50, S17 $20, S18 $50, S22 $20, S23 $70 (seven models) | 335 | 41,875 |
| B4 | Owner's own use | Building and debugging on **free models** (OpenRouter's free models, 1,000 requests a day once $10 of credit is bought; the owner's existing free Gemini key); paid answers on Claude Sonnet 5.5 only for quality checks | 10 paid answers a working day × $0.036 × 22 days × 12 months = $95 | 100 | 12,500 |
| B6 | Test users, Q4 only | Claude Sonnet 5.5 | $90 a month × 3 months. Up to 10 testers; daily limit $90 ÷ $0.036 ÷ (10 × 22) = 11 answers each | 270 | 33,750 |
| B7 | OpenRouter credit fee | 5.5% on card purchases ($0.80 minimum per purchase); 5% by crypto | 5.5% of each quarter's OpenRouter use, rounded up: 9 / 6 / 6 / 22 | 43 | 5,375 |
| **C** | **Hosting** | $0 in Q1 to Q3 (owner's Mac; public code repository; from week 12 a read-only public site of region 1, the evidence and perspectives with no AI answers, on a free static host such as GitHub Pages or Cloudflare Pages, decided 2026-12-12 for the sponsor proposal). From week 37: **DigitalOcean** Basic server, 2 GB memory, 2 processors, $18 a month, plus daily backups at 30% ($5.40), Singapore or Bangalore region. Domain about $15 a year (*est.*) | $23.40 × 4 months + $15 = $108.60 | **110** | **13,750** |
| **D** | **Paid data source** | **NewsAPI.ai** basic plan: $90 a month for 5,000 searches, full article text, full archive. Paid only after its terms are confirmed in writing to allow storing articles and quoting them in an AI tool. If not, fall back to free, openly licensed sources at $0: UCDP (CC BY 4.0), GDELT, ReliefWeb, UN documents | $90 × 6 months (weeks 27 to 52) | **540** | **67,500** |
| **E** | **Owner's salary** | BDT 15,000 a month (owner, 2026-12-11) | 12 × BDT 15,000 = BDT 180,000 at 125 = $1,440 | **1,440** | **180,000** |
| | **Budget lines** | | | **3,078** | **384,750** |
| **R** | **Reserve** | Named risks below; only for overruns in A to E, never new items | | **662** | **82,750** |
| | **Total (hard cap)** | | | **3,740** | **467,500** |

## Reserve: named risks

| Risk | If it happens | Covers |
|---|---|---:|
| Answers cost 50% more than $0.036 (a dearer model wins the test, or answers grow longer) | +50% on the answer part of B3 (~$200), B4 and B6 | 285 |
| Claude Pro's limits too tight for a stretch | One month of Claude Max | 100 |
| The data source needs its next plan ($150 a month) for 3 months | +$60 × 3 | 180 |
| The test server needs 4 GB ($24 a month plus backups) | +$7.80 × 4 months, rounded | 40 |
| 25% more documents | B1 and B2 | 10 |
| Haiku’s suggestions fail more often: half the documents, not a quarter, re-run on Sonnet 5.5 | 1,250 more re-runs × $0.012 | 15 |
| Rounding and small extras (the taka moving against the dollar, purchase minimums) | | 32 |
| **Reserve** | | **662** |

## By quarter (before reserve)

| | Q1 | Q2 | Q3 | Q4 | Year |
|---|---:|---:|---:|---:|---:|
| A Claude Pro | 200 | 0 | 0 | 0 | 200 |
| B1 Claim extraction | 14.50 | 4.50 | 4.50 | 4.50 | 28 |
| B2 Embeddings | 3 | 3 | 3 | 3 | 12 |
| B3 Evaluation | 110 | 65 | 70 | 90 | 335 |
| B4 Owner's own use | 25 | 25 | 25 | 25 | 100 |
| B6 Test users | 0 | 0 | 0 | 270 | 270 |
| B7 OpenRouter fee | 9 | 6 | 6 | 22 | 43 |
| C Hosting | 0 | 0 | 39 | 71 | 110 |
| D Paid data | 0 | 0 | 270 | 270 | 540 |
| E Owner's salary | 360 | 360 | 360 | 360 | 1,440 |
| **Total USD** | **721.50** | **463.50** | **777.50** | **1,115.50** | **3,078** |
| **Total BDT** | **90,187.50** | **57,937.50** | **97,187.50** | **139,437.50** | **384,750** |

## Rules that keep it under the cap

1. **Prepay each quarter.** Load OpenRouter credits for the quarter only (four purchases, so the $0.80 minimum fee never applies). Money a quarter does not spend rolls forward; nothing is borrowed from a later quarter except through the reserve.
2. **One OpenRouter key per line** (extraction, evaluation, owner, test users), each with its own spending limit (OpenRouter Standard plan: budgets and spend controls).
3. **Test users have a daily limit each** (11 answers at $0.036). Opening to more than 10 people, or to the public, needs a new plan inside this cap.
4. **Batch mode for anything that can wait** (extraction, grading): half the price, results within hours.
5. **OpenRouter privacy settings:** allow only providers that do not train on prompts for paid calls. Free models may log prompts; use them only for building and debugging, never for testers' questions.
6. **Monthly check** against the quarter table. Any line over 80% of its quarter is frozen until the owner moves reserve to it.

## Alternatives considered

- **OpenRouter fee:** bringing your own provider keys to OpenRouter has no fee up to $25,000 of use a month, but needs a separate paid account with each provider. At about $755 of use a year the fee is $43, so the plan keeps one OpenRouter account. Paying by crypto (5%) would save about $4.
- **Data:** ACLED is excluded. Its content terms bar using ACLED content to build AI tools, and commercial use needs a licence priced only by private quote.
- **Hosting:** Hetzner was cheaper on paper (CX23 about €6 a month, third-party figure), but its own site showed every cloud server as unavailable on 2026-12-11, and its prices rose from June 2026. DigitalOcean's prices are fixed and published.
- **Coding agent:** removed. The owner judges Claude Pro enough; one month of Claude Max is held in the reserve if not.

## Open source until the end of Q3: what may and may not be published

- **May be published:** the code (`site/`, `tools/`), the evidence rules, the claims ledger structure.
- **Must not be published** without checking each licence: the saved source files in `01__myanmar_rohingya/sources/` (mostly third-party articles and reports), API keys (`~/.config/xyra/`, never in the repository) and the owner's chat log (`~/.local/share/xyra/`, outside the repository).
- The owner does not use git; publishing the repository needs git, which an agent would handle.

## Not included

Removed by the owner on 2026-12-11 as not needed for now: lawyer review of terms and privacy, regional experts grading answers, a security review and outreach to researchers. Also not included: hired developers; a company or trade licence and tax advice; paid journal or news archives beyond line D; mobile apps; payment processing; a public launch. Any of these would need a new plan inside this cap, by cutting another line.

## Sources (read 2026-12-11)

- Claude Pro price: https://claude.com/pricing (read 2026-12-12)
- OpenRouter model and embedding prices: https://openrouter.ai/api/v1/models and https://openrouter.ai/api/v1/embeddings/models
- OpenRouter fee, bring-your-own-key terms and free-model limits: https://openrouter.ai/pricing and https://openrouter.ai/docs/faq
- DigitalOcean server prices and backups: https://www.digitalocean.com/pricing/droplets
- NewsAPI.ai plans: https://newsapi.ai/plans
- ACLED terms: https://acleddata.com/eula and https://acleddata.com/contentusage
- Hetzner availability: https://www.hetzner.com/cloud/regular-performance

## Sprint plan

The 24 sprints that spend this budget, with live checks: `00_meta/sprint-plan-12-months.html` (also a private claude.ai artifact).
