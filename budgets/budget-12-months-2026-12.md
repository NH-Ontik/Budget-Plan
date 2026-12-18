# Twelve-month budget (costed 2026-12-11)

**Hard cap: US$4,893 (BDT 611,625) for 12 months, US$4,760 (BDT 595,000) if the sponsor pays the foreign services directly (option A below).** Still a draft: the owner is preparing the budget to present, and the cap is not yet agreed with the sponsor (owner, 2026-12-18). Raised four times by the owner (2026-12-12 and 2026-12-18): from US$3,740 (BDT 467,500) to US$4,140 (BDT 517,500) for a student pilot (B5) and test questions in four more languages (B3); then to US$4,400 for 20 BUP students from week 11 growing to 100 students across campuses (B5), four student-led focus groups (G) and their OpenRouter fee, rounded up (the extra $15 to the reserve); then to US$4,515 on 2026-12-18 for bank and transfer costs (H, $115), spent only if the sponsor sends the whole amount (option B); then to US$4,893 the same day when Claude moved from the yearly Pro plan ($200) to monthly plans, with Claude Max in each quarter's final month (A, $560; H rose to $133 with the larger foreign payments). Budget lines US$4,276 (BDT 534,500) plus a reserve of US$617 (BDT 77,125) sized by named risks. Replaces the earlier US$6,600 estimate, whose lines were padded and not costed product by product.

**What year one is for:** Year one proves the method with one audience first: six regions held to one evidence standard, a measured accuracy figure in five languages, and a student pilot (20 BUP students in Q1, growing to 100 across campuses) whose use and focus groups are reported. It does not make the Geopolitical Knowledgebase a top pick for geopolitics. Reaching students, researchers and journalists widely is a question for year two, with its own plan and budget, decided on year one's results.

**Start: January 2027** (owner, 2026-12-12); week 1 is taken as Monday 4 January 2027, so BUP students start the week of 15 March and the article and first focus group fall in the week of 29 March. Article outlet to be chosen by week 10; paper submitted within six months of the year’s end to a peer-reviewed journal, to be chosen.

Basis: built by the owner with AI agents (no hired developers); model calls through OpenRouter; planning rate 1 USD = 125 BDT. Every price below was read on 2026-12-11 from the vendor's own page unless marked *est.*

**Owner decisions (2026-12-11, users changed 2026-12-12):** The Geopolitical Knowledgebase is for students of international relations and political science, independent researchers and journalists, worldwide, in many languages and cultures; in year one **students first**: 20 international relations students at BUP (Bangladesh University of Professionals, the base campus) from week 11 testing region 1 in Bangla and English; 50 BUP students from several departments in Q2; 100 students from BUP, DU, JU, CU, RU, JnU and other campuses in Q3 and Q4; a student community in a free chat group and a student-led focus group each quarter. Languages: English, Bangla, Burmese, Hindi and Chinese. Up to 10 invited test users (researchers and journalists) in Q4 only, and only once at least two regions are held; Claude Pro is enough for coding (no separate coding agent), with Claude Max in each quarter's final month (owner, 2026-12-18); the code is open source until the end of Q3; the owner's salary is BDT 15,000 a month.

## Measured inputs

| Input | Value | Source |
|---|---|---|
| Cost of one answer | **$0.036** (*partly measured*) | About 8,000 tokens in and 2,000 out per answer, follow-ups included, on Claude Sonnet 5.5 at $2 / $10 per million tokens (8,000 × $2/M + 2,000 × $10/M). The owner's chat log (16 answers, 2026-12-11) shows answers of about 1,100 tokens (median, characters ÷ 4), under the 2,000 assumed; it records no input tokens, so 8,000 in is an estimate. Measured for real in sprints 1 and 2 |
| Documents in the year | **5,000** | Owner decision |
| Tokens per document | **about 4,900** (median 2,000; 90th percentile 11,500) | The 149 text sources held in the base now (characters ÷ 4) |
| Claims per document | **3.6** | 598 claims from 166 source files held now |
| Tokens per claim | **about 75** | Claim, quote and locator, measured on the 598 claims |

## Budget

| # | Line | Named product and price (per million tokens: in / out) | Working | USD | BDT |
|---|---|---|---|---:|---:|
| **A** | **Claude Pro and Max, monthly** | Anthropic **Claude Pro** $20 a month billed monthly, in the first two months of each quarter; **Claude Max** $100 a month (five times Pro's usage, billed monthly only) in each quarter's final month, when the release and test run need the most building. One plan a month, never both (owner, 2026-12-18; prices read on claude.com/pricing 2026-12-18, tax not included). The yearly Pro plan ($200) is not taken: it would be paid alongside the Max months | Each quarter $20 + $20 + $100 = $140 (sprints 1, 3 and 5 of the quarter); 8 × $20 + 4 × $100 = $560 | **560** | **70,000** |
| **B** | **OpenRouter API use, with the fee** | | | **1,368** | **171,000** |
| B1 | Claim extraction | **Claude Haiku 5.5, batch** ($0.05 / $0.25); documents the checker rejects are re-run on **Claude Sonnet 5.5, batch** ($1 / $5) | Extraction: 7,000 tokens in + 1,000 out on Haiku batch = $0.0006 a document; a quarter of documents re-run on Sonnet batch at $0.012 each adds $0.003; $0.0036 × 5,000 = $18. Pilot (S3): 40 held sources × 20 prompt rounds on Sonnet batch × $0.012 = $9.60, rounded to $10. $18 + $10 = $28 | 28 | 3,500 |
| B2 | Embeddings for search | **Qwen3 Embedding 8B** ($0.01), multilingual | Claims, questions and full source text ≈ 28M tokens, embedded three times = $0.84. The line ($3 a quarter) covers a switch to OpenAI text-embedding-3-large ($0.13) | 12 | 1,500 |
| B3 | Evaluation (the 300-question test) | Answers from five models: **Claude Sonnet 5.5** ($2 / $10), **GPT-6.2 Sol** ($2 / $10), **Gemini 4 Hydrogen** ($1.50 / $7.50), **Claude Haiku 5.5** ($0.10 / $0.50), **DeepSeek V4.1 Flash** ($0.05 / $0.48). Graded by **GPT-6.2 Sol, batch** ($1 / $5); GPT's own answers graded by **Claude Sonnet 5.5, batch**, so no model marks itself | Answers $0.102 + grading 5 × $0.013 = $0.167 a question; a full run of 300 = $50. Runs: S4 $50, S6 $60 (with region 1 questions), S10 $15, S12 $50, S17 $20, S18 $50, S22 $20, S23 $70 (seven models) = $335. **Languages (added 2026-12-12):** 200 more questions, 50 each in Bangla, Burmese, Hindi and Chinese, on the five full runs (S4, S6, S12, S18, S23): 200 × $0.167 = $33.40 a run × 5 = $167. The owner checks English and Bangla; Burmese, Hindi and Chinese are checked by volunteer reviewers (B5). **Open-weight models (owner, 2026-12-12):** they are among sprint 17's two cheap candidates and at least two of sprint 23's seven models, inside this line; one may replace Claude Sonnet 5.5 as the main model if it scores at least as well overall, in each language and on region 3 (China) questions. Any saving stays in its line; unspent money is the sponsor's to decide at year end | 502 | 62,750 |
| B4 | Owner's own use | Building and debugging on a **cheap paid model**: **DeepSeek V4.1 Flash 1017** on OpenRouter, about $0.0009 an answer at 8,000 in + 2,000 out (host Cohere, fp8, $0.045 / $0.27 per million, read 2026-12-12). No free models: their request caps are not affordable (owner, 2026-12-12). Paid answers on Claude Sonnet 5.5 only for quality checks | 10 Sonnet answers a working day × $0.036 × 22 days × 12 months = $95. The other $5 buys about 5,500 cheap answers (5 ÷ $0.0009), about 21 a working day over 264 days. *est.*: the real number of building answers is not measured. More than that comes from the reserve, only with the owner's approval. Claude Pro (line A) cannot pay for these: it is a subscription for building, while the site's own answers go through OpenRouter and are billed per answer | 100 | 12,500 |
| B5 | Student pilot, weeks 11 to 52 | **Claude Sonnet 5.5** ($0.036 an answer), 3 answers a week each. Q1: 20 international relations students at BUP from week 11, invite codes, region 1 in Bangla and English, with the department's written permission. Q2: 50 BUP students from several departments. Q3 and Q4: 100 students from BUP, DU, JU, CU, RU, JnU and other campuses, signed in with a university email. Three volunteer reviewers from Q2, one each for Burmese, Hindi and Chinese, must hold a student email from Myanmar, India or China; they check answers in their language and get 6 answers a week. Until a language has its reviewer, answers in it are labelled "not reviewed by a person". Own key with a hard spending limit, so it cannot overrun | 20 × 3 × 3 weeks + 50 × 3 × 13 + 100 × 3 × 26 + 3 × 6 × 39 = 10,632 answers × $0.036 = $382.75. By quarter 6.50 / 78.70 / 148.90 / 148.90. *est.*: real use not measured | 383 | 47,875 |
| B6 | Test users, Q4 only | Claude Sonnet 5.5 | $90 a month × 3 months. Up to 10 testers; daily limit $90 ÷ $0.036 ÷ (10 × 22) = 11 answers each | 270 | 33,750 |
| B7 | OpenRouter credit fee | 5.5% on card purchases ($0.80 minimum per purchase); 5% by crypto | 5.5% of each quarter's OpenRouter use, rounded up: 13 / 12 / 16 / 32 | 73 | 9,125 |
| **C** | **Hosting** | From week 1: **Hostinger KVM 1** virtual server (1 processor, 4 GB memory, 50 GB disk, weekly backups included), **a 12-month plan paid up front in Q1** at its yearly renewal price, **$12.99 a month** (not the sale price), India or Malaysia data centre (read 2026-12-12; owner's choice the same day). It runs the owner's AI site all year, off the owner's computer, and the testers' site from week 40. The week-12 read-only public site of region 1 (evidence and perspectives, no chat box; from sprint 7, also real questions BUP students asked, with the analyst's answer and evidence, chosen and checked by the lead researcher, with consent and no names; $0, the answers are already paid for). Each later region joins the public site as soon as it passes the checker (owner, 2026-12-12): 1, 3, 5 and 6 regions public by the end of Q1, Q2, Q3 and Q4 stays on a free static host such as GitHub Pages or Cloudflare Pages. Domain about $15 a year (*est.*; Hostinger lists a free first-year domain, conditions not checked, not counted) | $12.99 × 12 = $155.88 + $15 = $170.88 | **171** | **21,375** |
| **D** | **Paid data source** | **NewsAPI.ai** basic plan: $90 a month for 5,000 searches, full article text, full archive. Paid only after its terms are confirmed in writing to allow storing articles and quoting them in an AI tool. If not, fall back to free, openly licensed sources at $0: UCDP (CC BY 4.0), GDELT, ReliefWeb, UN documents | $90 × 6 months (weeks 27 to 52) | **540** | **67,500** |
| **E** | **Owner's salary** | BDT 15,000 a month (owner, 2026-12-11) | 12 × BDT 15,000 = BDT 180,000 at 125 = $1,440 | **1,440** | **180,000** |
| **G** | **Student focus groups** | Four student-led focus groups, one at the end of each quarter (weeks 13, 26, 39, 52): refreshments and printed consent forms. A trained student volunteer leads; the lead researcher is not in the room. Summary, without names, in each quarter report. Students talk between sessions in a free chat group ($0) | 4 × BDT 2,000 (owner's figure) | **64** | **8,000** |
| **H** | **Bank and transfer costs (option B only)** | Only if the sponsor sends the whole amount to the owner's BRAC Bank account (see "Payment: two options"). A trusted person in Bangladesh who makes foreign card payments regularly pays the foreign services from their own international card; the owner repays them in taka. Their bank's conversion markup, card fees and any VAT. *est.*: the helper's bank has not given its rates (owner's allowance, 2026-12-18) | Foreign payments (A, B, C, D): 549.80 + 361.60 + 710.80 + 1,016.80 = $2,639 × 5% = $131.95; held as 27.50 / 18.50 / 36 / 51 = $133. Not spent under option A | **133** | **16,625** |
| | **Budget lines** | | | **4,276** | **534,500** |
| **R** | **Reserve** | Named risks below; only for overruns in A to H, never new items | | **617** | **77,125** |
| | **Total (hard cap)** | | | **4,893** | **611,625** |
| | **Total if the sponsor pays the foreign services directly (option A: H not needed)** | | | **4,760** | **595,000** |

## Reserve: named risks

| Risk | If it happens | Covers |
|---|---|---:|
| Answers cost 50% more than $0.036 (a dearer model wins the test, or answers grow longer) | +50% on the answer part of B3 (~$200), B4 and B6 | 285 |
| Claude Pro's limits too tight in a month outside the planned Max months | One more month of Claude Max | 100 |
| The data source needs its next plan ($150 a month) for 3 months | +$60 × 3 | 180 |
| 25% more documents | B1 and B2 | 10 |
| Haiku’s suggestions fail more often: half the documents, not a quarter, re-run on Sonnet 5.5 | 1,250 more re-runs × $0.012 | 15 |
| Rounding and small extras (the taka moving against the dollar, purchase minimums) | | 27 |
| **Reserve** | | **617** |

The student pilot (B5) is not in the "answers cost 50% more" risk: its key has a hard spending limit, so dearer answers mean fewer student answers, not an overrun.

## By quarter (before reserve)

| | Q1 | Q2 | Q3 | Q4 | Year |
|---|---:|---:|---:|---:|---:|
| A Claude Pro and Max | 140 | 140 | 140 | 140 | 560 |
| B1 Claim extraction | 14.50 | 4.50 | 4.50 | 4.50 | 28 |
| B2 Embeddings | 3 | 3 | 3 | 3 | 12 |
| B3 Evaluation | 176.80 | 98.40 | 103.40 | 123.40 | 502 |
| B4 Owner's own use | 25 | 25 | 25 | 25 | 100 |
| B5 Student pilot | 6.50 | 78.70 | 148.90 | 148.90 | 383 |
| B6 Test users | 0 | 0 | 0 | 270 | 270 |
| B7 OpenRouter fee | 13 | 12 | 16 | 32 | 73 |
| C Hosting | 171 | 0 | 0 | 0 | 171 |
| D Paid data | 0 | 0 | 270 | 270 | 540 |
| E Owner's salary | 360 | 360 | 360 | 360 | 1,440 |
| G Focus groups | 16 | 16 | 16 | 16 | 64 |
| H Bank and transfer costs (option B only) | 27.50 | 18.50 | 36 | 51 | 133 |
| **Total USD** | **953.30** | **756.10** | **1,122.80** | **1,443.80** | **4,276** |
| **Total BDT** | **119,162.50** | **94,512.50** | **140,350** | **180,475** | **534,500** |

## Assumptions: when each is measured, and what happens if it is wrong

| Assumption | Today | Measured in | If it is wrong |
|---|---|---|---|
| Cost of one answer | $0.036 (BDT 4.50), partly measured | Sprints 1 and 2 (sprint 1 logs the cost of every answer) | Up to 50% dearer: the reserve's first risk, $285 (BDT 35,625). The student line has a hard limit, so students get fewer answers. More than 50%: a cheaper default model is chosen in sprint 6 |
| Seconds to approve one claim | 30 | Sprint 3 pilot (owner's choice, 2026-12-12) | The plan holds up to 32 seconds (busiest sprint 10.0 hours a week); at 33 it passes 10 hours. Slower than 32: documents cut to 5,000 × 32 ÷ the measured seconds (at 45 seconds, about 3,550) |
| Share re-run on Sonnet | a quarter | Sprint 3 pilot | Up to half: the reserve, $15 (BDT 1,875) |
| Cost of marking one test answer | $0.013 (BDT 1.63) | Sprint 4, first test run | The smaller runs in sprints 10, 17 and 22, $55 (BDT 6,875), are cut first so B3 stays inside $502 (BDT 62,750); beyond that, the reserve's first risk |
| Building and debugging answers a day | about 21 | Sprints 1 and 2, cost log (one session on 2026-12-11 used 16 answers in two hours) | More than 21 a working day: the owner approves a draw on the reserve |
| Sonnet quality checks a day | 10 | Weekly, cost log | Fewer leave money in B4; more need the owner's approval (owner kept B4 at $100 on 2026-12-12) |
| Student answers a week | 3 each (60 a week in Q1, 150 in Q2, 300 in Q3 and Q4) | From week 11, log | The weekly limit stops overuse; B5's key has a hard spending limit |
| Domain | about $15 (BDT 1,875) | Sprint 1, when bought (own name; xyra.systems belongs to the sponsor) | Dearer: the reserve's rounding risk, $12 (BDT 1,500) |

## If the lead researcher loses time

Lost time is made up by the lead researcher: first in the quarter's catch-up week, then with extra hours, so no work slips (lead researcher's decision, 12 December 2026). Planned approval stays at 10 hours a week or less; only make-up time goes over it. A tired approval cannot let in a false quote: the checker rejects any quote not found word for word in its source. Each quarter report says whether make-up hours were needed. This is a risk the lead researcher accepts; the plan names no backup person and budgets none.

## Rules that keep it under the cap

1. **Prepay each quarter.** Load OpenRouter credits for the quarter only (four purchases, so the $0.80 minimum fee never applies). Money a quarter does not spend rolls forward; nothing is borrowed from a later quarter except through the reserve.
2. **One OpenRouter key per line** (extraction, evaluation, owner, students, test users), each with its own spending limit (OpenRouter Standard plan: budgets and spend controls).
3. **Test users have a daily limit each** (11 answers at $0.036); **students a weekly limit** (3 answers; reviewers 6). Opening to more than 100 students and 10 testers, or to the public, needs a new plan inside this cap.
4. **Batch mode for anything that can wait** (extraction, grading): half the price, results within hours.
5. **OpenRouter privacy settings:** allow only providers that do not train on prompts, for every call, including building and debugging. No free models are used (their request caps are not affordable).
6. **Monthly check** against the quarter table. Any line over 80% of its quarter is frozen until the owner moves reserve to it.

## Alternatives considered

- **OpenRouter fee:** bringing your own provider keys to OpenRouter has no fee up to $25,000 of use a month, but needs a separate paid account with each provider. At about $1,295 of use a year the fee is $73, so the plan keeps one OpenRouter account. Paying by crypto (5%) would save about $6.
- **Data:** ACLED is excluded. Its content terms bar using ACLED content to build AI tools, and commercial use needs a licence priced only by private quote.
- **Hosting (owner's choice, 2026-12-12): Hostinger KVM 1 for the whole year from Q1, at the 12-month plan's renewal price ($12.99 a month, $155.88 paid up front).** Rejected the same day: the monthly plan from week 37 only ($19.49 a month, $93 with the domain; the site would stay on the owner's computer until then); the 12-month plan at the crossed-out price $19.49 × 12 = $233.88, which would leave the named risks $67 short under the cap; the sale price ($6.99 a month, $83.88 a year; ends about 2026-12-14, and the year would start on the day of purchase, before the project's start date is set). If it is bought on sale, the $72 saved goes to the reserve. Against DigitalOcean (2 GB with daily backups, $23.40 a month): twice the memory for less, but backups are weekly, not daily. Hostinger's shared "Unlimited" web hosting was rejected: it runs websites and Node.js apps, not a Python server that stays running and streams answers, and its "unlimited" is subject to a fair-usage policy. Hetzner was cheaper on paper (CX23 about €6 a month, third-party figure), but its own site showed every cloud server as unavailable on 2026-12-11, and its prices rose from June 2026.
- **Coding agent:** removed. The owner judges Claude Pro enough, with Claude Max in each quarter's final month; one more month of Max is held in the reserve.

## Open source until the end of Q3: what may and may not be published

- **May be published:** the code (`site/`, `tools/`), the evidence rules, the claims ledger structure.
- **Must not be published** without checking each licence: the saved source files in `01__myanmar_rohingya/sources/` (mostly third-party articles and reports), API keys (`~/.config/xyra/`, never in the repository) and the owner's chat log (`~/.local/share/xyra/`, outside the repository).
- **Published from a new public repository with a fresh history** (sprint 2). The existing private repository is never made public: its history holds all 166 saved third-party source files (checked 2026-12-12). Before the first push, the new repository is scanned for source files, keys and the chat log.
- **The week-12 public site is built without the chat box** (sprint 6); the AI analyst stays on the rented server.
- The owner does not use git; publishing the repository needs git, which an agent would handle.

## Sponsor receives, quarter by quarter

Always: acknowledgement on the site and in the public code (no say over content); a report each quarter with spending against every line; the decision on any unspent reserve at year end; a complete research paper after the twelve months, sponsor acknowledged.

| Quarter | Pays | What the sponsor can see or check |
|---|---|---|
| **Q1** (weeks 1–13) | $953.30 (BDT 119,162.50) | Code public (week 4); 20 BUP international relations students using the analyst on region 1 in Bangla and English (from week 11); region 1 public as a read-only site (week 12); **a public article** on the first accuracy test, sponsor acknowledged (week 13; owner's article, short quotes only, must not claim the Knowledgebase is accurate or better; venue not chosen); first student-led focus group (week 13); Q1 report with the accuracy score sheet |
| **Q2** (weeks 14–26) | $756.10 (BDT 94,512.50) | 50 BUP students from several departments; **regions 2 and 3 public** as each passes its check; real student questions with answers on the public site (from sprint 7); test fixes and rerun; a free student chat group; second focus group (week 26); Q2 report with student use and the focus-group summary |
| **Q3** (weeks 27–39) | $1,122.80 (BDT 140,350) | 100 students from BUP, DU, JU, CU, RU, JnU and others (from week 27); **regions 4 and 5 public**; licensed news if its terms allow; whether an open model replaces the main model (sprint 17); the open-source decision (sprint 18); third focus group (week 39); Q3 report |
| **Q4** (weeks 40–52) | $1,443.80 (BDT 180,475) | **Region 6 public**; up to 10 invited researchers and journalists; the full evidence check and final accuracy test; fourth focus group (week 52); year-end review and report |

## Payment: two options (owner, 2026-12-18)

The sponsor pays in US dollars. The foreign services in the plan (A, B, C and D: OpenRouter credits and fee, Claude Pro, the server and domain, NewsAPI.ai) come to $2,639 (BDT 329,875) a year, billed in dollars.

| | Option A (preferred): the sponsor pays the services directly | Option B: the sponsor sends the full amount |
|---|---|---|
| How | The sponsor pays each foreign service itself, on the dates in the plan: about 24 payments (12 monthly Claude plans, 4 OpenRouter purchases, the server, the domain, 6 months of NewsAPI.ai). The owner receives only the costs in Bangladesh: salary and focus groups, $1,504 (BDT 188,000) | One transfer in US dollars to the owner's BRAC Bank account. A trusted person in Bangladesh who makes foreign card payments regularly (and knows the steps) pays the services from their own international card; the owner repays them in taka |
| Most the sponsor pays | $4,760 (BDT 595,000): line H is not needed | $4,893 (BDT 611,625), H included |
| Bank costs | None in the plan | H, about 5% of foreign payments (*est.*) |
| Proof for the sponsor | The vendors' invoices, held by the sponsor | For each payment: the vendor's invoice (in the helper's name), the matching line on the helper's card statement, and the receipt of the owner's taka repayment |
| Reserve | A draw for a foreign service is paid by the sponsor to that service | Drawn from the money already sent |

**What BRAC Bank said (owner, spoken answers, December 2026; no written schedule yet):** no fee to receive a transfer from abroad and no middle-bank deduction; converted at the bank's buying rate on the day; the certificate of money received is free; the money cannot be kept in a foreign-currency account. A 2.5% remittance incentive was mentioned in general, not confirmed for a sponsorship from a company, and is not counted.

**Limits under option B (Bangladesh Bank FEPD-1 Circular No. 40, 30 September 2026, Part-I para 2(20)):** online card payments abroad of USD 300 or less a payment, within the cardholder's unused travel quota plus USD 1,000 a year. Each month's Claude plan ($20 or $100), the server ($155.88), the domain and each month of NewsAPI.ai ($90) fit in one payment each; OpenRouter credits are bought in purchases of $300 or less (the busiest quarter, $606.80 with the fee, takes three). $2,639 a year is $1,639 over the USD 1,000 allowance, so the helper's card needs a travel-quota endorsement at least that large. The services' accounts and invoices are in the helper's name; the owner repays only against the invoice and the card-statement line.

## Not included

Removed by the owner on 2026-12-11 as not needed for now: lawyer review of terms and privacy, regional experts grading answers, a security review and outreach to researchers. Also not included: hired developers; a company or trade licence and tax advice; paid journal or news archives beyond line D; mobile apps; payment processing; a public launch. Any of these would need a new plan inside this cap, by cutting another line.

## Sources (read 2026-12-11)

- Claude Pro and Max prices: https://claude.com/pricing (read 2026-12-18: Pro $20 a month billed monthly, $200 a year billed up front; Max $100 a month, billed monthly; prices exclude tax)
- OpenRouter model and embedding prices: https://openrouter.ai/api/v1/models and https://openrouter.ai/api/v1/embeddings/models
- OpenRouter fee, bring-your-own-key terms and free-model limits: https://openrouter.ai/pricing and https://openrouter.ai/docs/faq
- Hostinger VPS prices (KVM 1: 12-month term $83.88 on sale, renews at $12.99 a month; 1-month term $19.49): https://www.hostinger.com/pricing/vps-hosting (read 2026-12-12)
- Hostinger web hosting (rejected): https://www.hostinger.com/web-hosting (read 2026-12-12)
- DigitalOcean server prices and backups (compared): https://www.digitalocean.com/pricing/droplets
- NewsAPI.ai plans: https://newsapi.ai/plans
- ACLED terms: https://acleddata.com/eula and https://acleddata.com/contentusage
- Hetzner availability: https://www.hetzner.com/cloud/regular-performance
- Bangladesh Bank, FEPD-1 Circular No. 40 (30 September 2026), Part-I para 2(20), and Circular Letter No. 26 (7 December 2026): limits on online card payments abroad (read 2026-12-13)
- BRAC Bank: receiving fee, deductions, rate, certificate and foreign-currency account, the owner's spoken answers (December 2026; no written schedule)

## Sprint plan

The 24 sprints that spend this budget, with live checks: `00_meta/sprint-plan-12-months.html` (also a private claude.ai artifact).
