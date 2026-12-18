# gaps.md: weak points in the Geopolitical Knowledgebase plan (Xyra is the sponsor)

Found while the owner played a sponsor and questioned the plan (from 2026-12-12). **Update this file after every sponsor question**: add the question to the log at the bottom, and add or change a gap if the answer exposed one. Nothing here changes the budget; fixes that touch the plan need the owner's yes.

Planning rate 1 USD = 125 BDT. Status: **open**, **parked** (owner said not now), **fixed**.

## Gaps, most serious first

### 1. Nobody has said who it is for (fixed 2026-12-12)
**Fixed:** vision: IR and political science students, independent researchers and journalists, worldwide, multilingual, multicultural. Year one: **students first**, a pilot of up to 50 at public universities from week 16; researchers and journalists as Q4 testers. Languages: English, Bangla, Burmese, Hindi, Chinese; volunteer reviewers (student email from Myanmar, India or China, higher limit) for the three the owner can't read. Cap raised by the owner to $4,140 (BDT 517,500); +$400 (BDT 50,000). Q1 public article added. Written into the budget, sprint page, deck and handoff.
- **Still open from this fix:** no reviewer is named yet; the departments are not chosen; student use is assumed (3 a week), not measured; the deck still says "[Venue]" for the article.

*Original gap:*
The owner is the only user until week 40, outreach is cut, and nothing names who should end up choosing Xyra. A sponsor asking "who will use this?" gets no answer.
- **Seen in:** Q4 (top pick in a year?), Q5 (top 10 for IR students).
- **Seen in Q11 too:** the sponsor asked for an AI website for students by the end of Q1. Worked out below as the student pilot.
- **Fix:** the owner chooses a target user. One option worked out in Q5: students in 2 to 3 public-university IR and political science departments (see the note at the end).

### 2. No comparison with what people already use (parked)
"Why not NotebookLM?" has no answer in the plan; its "Alternatives considered" section does not mention it. No side-by-side test has been run.
- **Seen in:** Q1, Q2.
- **Fix:** the same 20 questions to NotebookLM and to Xyra, shown side by side with their evidence. Owner said "not now" to adding it as a costed task (2026-12-12).
- **Unverified:** NotebookLM's current limit on sources per notebook; do not quote it to a sponsor until checked.

### 3. The repository and the plan disagree (fixed 2026-12-12)
**Fixed:** re-checked against the sprints. Gemini and Groq → OpenRouter was already sprint 1's first task (my Q3 answer overstated this). Added to sprint 2: publish from a **new public repository with a fresh history** (code and evidence rules only), never make the private one public, scan before the first push. Added to sprint 6: the public pages are built **without the chat box**; the AI analyst stays on the rented server. Same rules added to the budget's open-source section. No money changed. Uncommitted changes in the base are the owner's work in progress, not a plan gap.

*Original gap:*
Checked 2026-12-12 in `xyra-regional-researchbase` (private on GitHub):
- all 166 third-party source files are tracked, so they are in the history;
- the site (`site/serve.py`) sends chat to Gemini and Groq, not OpenRouter;
- the site gives AI answers, while the promised week-12 site gives none;
- uncommitted changes, including `site/serve.py`.

The plan does not mention that the code release (sprint 2, weeks 3 to 4) needs a **clean new copy with no history**.
- **Seen in:** Q3 (why not publish today?).
- **Fix:** add the clean-copy step to sprint 2; move site chat to OpenRouter; build the read-only site with no AI answers.

### 4. Key costs rest on assumptions (fixed 2026-12-12)
**Fixed:** every assumption now has a measuring point and a rule for what happens if it is wrong, in the budget (new section "Assumptions: when each is measured") and in the sprint page's Basis table (two new columns, new validation rows). Found: the $0.036 an answer is only partly measured (the log has no input tokens; answers run about 1,100 tokens, under the 2,000 assumed), now labelled so. Claim approval holds up to 32 seconds; at 33 the plan breaks; owner chose to measure it in the sprint 3 pilot. Domain: own name (xyra.systems is the sponsor's). Budget now says Claude Pro can't pay for the site's answers. Assumptions stay assumptions until measured; no money changed.
- **Resolved after the fix:** the owner is Lead Researcher of the "Geopolitical Knowledgebase"; Xyra is the sponsor. The tool is renamed to the project's name throughout the plan and deck.

*Original gap:*
- Grading cost $0.013 (BDT 1.63) an answer, which drives the evaluation line, $335 (BDT 41,875).
- 30 seconds to approve a claim.
- How many building and debugging answers a day.
- The domain, about $15 (BDT 1,875).
- 10 Sonnet quality-check answers every working day for the year: $95 (BDT 11,875) of the owner's testing line (B4), not measured. Some of these checks may repeat what the 300-question test (B3) already does. At 5 a day it would be about $48 (BDT 5,938). Seen in Q8. **Owner kept B4 at $100 (BDT 12,500) on 2026-12-12; this option was declined:** a fixed 20-question set once a week after that week's changes, 20 × 52 × $0.036 = $37.44, about $40 (BDT 5,000); line B4 becomes about $45 (BDT 5,625) and $55 (BDT 6,875) moves to the reserve. Weakness: a fixed set doesn't catch problems outside its 20 questions; the eight full test runs cover that. Keep a weekly check habit inside the $100 so the volume gets measured.
- Claude Pro does not pay for the site's own model calls (those go through OpenRouter), but the plan doesn't say so, so the two lines look like double counting. Seen in Q8.
- **Fix:** measure the grading cost in the first test run (S4); time claim approval in the pilot (S3); count debugging answers in the first month.

### 5. Everything depends on one person (decided 2026-12-12: risk accepted)
**Decision:** the lead researcher makes up lost time, first in the catch-up week, then with extra hours; nothing slips; no backup person. Written into the budget (new section), the sprint page FAQ and the deck's risks slide. Planned approval stays ≤ 10 h a week; only make-up time goes over. The checker still rejects any quote not found word for word, so tired approvals can't admit false quotes.
- **Still weak for a sponsor:** "what if he's ill for a month?" has no backup answer. One catch-up week absorbs one lost week a quarter; a second lost week means about 9 extra approval hours over the following weeks.

*Original gap:*
The owner builds, approves every claim and writes every report. The busiest sprints already use 9.4 of the 10 approval hours a week allowed. There is no slack for illness or exams and no backup person.
- **Fix:** name what slips first if the owner loses two weeks, and say so in the risks.

### 6. The deck cannot be sent yet (partly fixed 2026-12-12)
**Done:** start date January 2027; article outlet and paper journal written as 'to be chosen'; the real-AI-error box cut until the test (weeks 7–8) and the week-13 article supply examples.
**Left, owner only:** name and email (cover, ask, people); a two-to-three-line bio; two supporters' own written words. Possible supporters, not yet asked: Prof. Shahab Enam Khan and Masrur Khan (Assistant Professor), BUP IR; one visit can also ask the department's permission for the pilot. A screenshot of the analyst answering a question.

*Original gap:*
Missing: founder bio, two named supporters, a screenshot, a real example of an AI error, the start date, when and where the paper will appear. The founder and the supporters are what a sponsor judges first.

- **Q12:** a public article at the end of Q1 adds a second venue decision, and the owner should check the final paper's intended journal accepts an earlier short article.

### 7. Decisions still open (fixed 2026-12-12)
**Fixed:** decision date aligned to sprint 18 (weeks 37 to 38). Open-weight models join the test and may replace the main model if they match Sonnet overall, in each language and on region 3 (no new money). NewsAPI.ai is asked in sprint 13 as planned (owner); the $540 (BDT 67,500) line stays conditional until then.

*Original gap:*
- Whether open-weight models join the 300-question test.
- NewsAPI.ai's written terms (the plan waits on them; sprint 13).
- The deck's decision date "around week 36" against weeks 37 to 38 in the sprint plan.

### 8. Ambition and plan do not match (fixed 2026-12-12, reworked the same day)
**Reworked (owner):** the sponsor must see what each quarter gives. Added a per-quarter 'Sponsor receives' table (budget) and quarter cards (deck year slide). Students start at BUP in Q1: 20 IR students from week 11, 50 BUP students in Q2, 100 across campuses (BUP, DU, JU, CU, RU, JnU and others) in Q3 and Q4; a student chat group; four student-led focus groups. Cap raised by the owner to $4,400 (BDT 550,000).
- **Still open from this:** BUP's written permission is not yet asked; the student who leads focus groups isn't named; the server isn't load-tested for 100 users (sprint 12); 100 students plus approval work all fall on the lead researcher.

*Earlier fix:*
**Fixed:** students first (gap 1) narrowed the year; the plan now says plainly what year one proves and that wide use is a year-two question decided on its results. In the budget (top), the sprint page ("What year one is for" note under what the sponsor receives) and the deck's year slide.

*Original gap:*
The sponsor wants a top pick for geopolitics. The plan funds a proof: six regions, a measured accuracy figure, 10 testers, open code, a paper. The plan should say plainly that wide use is a year-two question.
- **Seen in:** Q4, Q5.

### 9. The week-12 site looks like a Wikipedia page (fixed 2026-12-12)
**Fixed:** the sponsor sees the AI working in Q1 through 20 BUP students (week 11) and the week-13 article. The public site is framed on its front page as the checked evidence the analyst answers from, and from sprint 7 (weeks 14–15) it shows real questions BUP students asked, with the analyst's answer and evidence, as fixed pages: chosen and checked by the lead researcher, with each student's consent (added to the sprint 6 consent form), no names, more at each quarter's release. $0: the answers are already paid for; no chat box, no new AI calls from the public site. Written into sprints 6 and 7, the public-site outcome and its validation, the glossary, the budget hosting line, the handoff and the deck's year slide notes.

*Original gap:*
The plan sells the read-only site as "something real to see in the first quarter". A sponsor sees static pages with no AI, in a product pitched as an AI. Its real job, showing checked evidence with quotes and locations, is not said plainly.
- **Seen in:** Q7, Q10. In Q10 the sponsor priced it: Q1 costs $721.50 (BDT 90,187.50) and the site is all they see. Of that: salary $360 (BDT 45,000), Claude Pro for the whole year $200 (BDT 25,000), the accuracy test $110 (BDT 13,750), other AI use $51.50 (BDT 6,438), the site $0. The AI work of Q1 (OpenRouter limits, database, claim pilot, first 300-question score sheet, model choice) is invisible to the sponsor.
- **Q12 option (not adopted):** a public article at week 13, "How often do leading AI models get the Rohingya crisis right?", reporting the S4 and S6 test results, two or three wrong answers against checked evidence, and how Xyra keeps evidence. $0 (BDT 0) cash; about 15 to 20 owner hours (*est.*) in the week-13 catch-up week. Must not claim Xyra is accurate or better. Owner's article; sponsor acknowledged, no review.
- **Changed after Q10 (another session, 2026-12-12):** the owner chose a yearly Hostinger server paid in sprint 1, so Q1 is now $892.50 (BDT 111,562.50), not $721.50. The Q10 breakdown above is out of date; recompute it from the budget file before using it with a sponsor.
- **Fix for Q10 at $0 (not adopted):** the Q1 report includes a recorded demo of the owner asking Xyra real questions with the evidence, and the score sheet from the test. Keeps the rule that only the owner uses the AI until week 40.
- **Fix:** present it as the evidence layer the AI answers from, not as the product. Option for the owner (not adopted): add about 50 questions answered in advance, each with its evidence, as plain pages. Cost 50 × $0.036 = $1.80 (BDT 225), still free to host. This touches the owner's decision "no AI answers for the public", so it needs the owner's yes.

### 10. Q2 shows the sponsor almost nothing (fixed 2026-12-12)
**Fixed:** Q2 now shows 50 BUP students, regions 2 and 3 on the public site as each passes its check (every region does the same: 1 / 3 / 5 / 6 public by quarter's end), real student questions with answers on the public site, the chat group, a focus group and a report with student use. $0. Written into the region sprints, the public-site outcome and its validation, the budget's per-quarter table, the deck's year slide and the handoff.

*Original gap:*
Q2 costs $463.50 (BDT 57,937.50): salary $360 (BDT 45,000, 78%), evaluation $65 (BDT 8,125), owner's use $25 (BDT 3,125), fee $6 (BDT 750), claims $4.50 (BDT 563), embeddings $3 (BDT 375). It delivers regions 2 and 3, test fixes and a rerun, saved research, tester accounts and a rebuild drill. But the public site shows region 1 only (the plan never says regions 2 and 3 go public), and the tester accounts and saved research sit unused until week 40.
- **Seen in:** Q14.
- **Fix at $0 (not adopted):** add each region to the public read-only site once it passes the checker (three regions public by week 26); put before-and-after test scores (S10, S12) in the Q2 report; or give the accounts real users through the student pilot.

### 11. Paying foreign companies from a Bangladeshi bank account (partly fixed 2026-12-18, found 2026-12-13)
The sponsor pays in US dollars into the owner's regular BRAC Bank taka account, so the dollars become taka on arrival. Paying OpenRouter, Anthropic, Hostinger and NewsAPI.ai turns them back into dollars by card. With no top-ups (owner, 2026-12-13), every cost of doing this must fit inside $4,400 (BDT 550,000).
- **Central bank rule (read 2026-12-13 in Bangladesh Bank FEPD-1 Circular No. 40, 30 Sep 2026, Part-I para 2(20); clarified by Circular Letter No. 26, 7 Dec 2026):** online card payments for goods and services are capped at USD 300 a single payment, and limited in a year to the holder's *unused annual travel quota plus at most USD 1,000*. A card against the travel quota (USD 18,000 a year) needs the bank to endorse the amount on the passport (Part-I para 1(3)).
- **The plan's foreign card spending is about $2,279 (BDT 284,875) a year:** OpenRouter credits $1,295 + fee $73, Claude Pro $200, Hostinger server $155.88, NewsAPI.ai $540, domain about $15 (*est.*). That is more than the USD 1,000 extra allowance, so the owner needs a card endorsed against the travel quota (or another permitted route), or the plan cannot be paid as written. Every payment must be split to USD 300 or less: OpenRouter credits in several purchases, NewsAPI.ai monthly ($90), Claude Pro ($200) and Hostinger ($155.88) each fit.
- **The freelancer virtual card does not fit:** Part-C para 20 covers mobile app and game developers only, capped at USD 500 a year.
- **Exchange loss, not yet costed:** the bank buys the incoming dollars at its buying rate and sells them back for card payments at its selling rate plus any card conversion markup. The earlier note that dollar lines "carry no exchange risk" was wrong for a taka account.
- **Unknown, ask BRAC Bank:** (1) fee and rate for an incoming SWIFT transfer in USD to a retail taka account, and any encashment certificate fee; (2) which international card the account can have against the travel quota, its issue and yearly fees, and its foreign-transaction markup; (3) whether VAT or other tax is collected on these foreign online services (the circular makes the bank check that applicable taxes are paid); (4) whether the owner can instead hold the sponsor's dollars in a foreign-currency account. BRAC Bank's schedule-of-charges PDFs found by search returned "not found" on 2026-12-13.
- **Bank's answers (owner, 2026-12-18; spoken, no written schedule):** no fee to receive the transfer, no middle-bank deduction, converted at BRAC's buying rate on the day, encashment certificate free, a foreign-currency account not allowed. A 2.5% remittance incentive was mentioned in general, not confirmed for a company sponsorship: not counted (if it applies, about $110, BDT 13,750, on $4,400).
- **Owner's route (2026-12-18):** no BRAC card. A friend or relative in Bangladesh pays with their own international card; accounts and invoices in the helper's name; no fee for the favour, the owner pays the helper's bank costs. How the money reaches the helper: not decided.
- **Weak points of that route, still open:** (a) the helper's card is under the same circular, so about $2,279 a year is still more than USD 1,000 unless the helper has a card endorsed against their own travel quota; (b) invoices in the helper's name are weaker proof for the sponsor (the Ledger's 'proof kept'), and the accounts, keys and spending limits belong to someone outside the project; (c) the helper's bank's markup, fees and VAT (questions 8 to 12) are unknown and not costed.
- **Fixed by the owner (2026-12-18):** two payment options offered to the sponsor. **Option A, preferred:** the sponsor pays the foreign services directly (about 13 payments, $2,279), and the owner receives only salary and focus groups ($1,504); most the sponsor pays $4,400 (BDT 550,000). **Option B:** one transfer to BRAC; the helper (who makes foreign card payments more than most and knows the steps) pays each service, $300 or less a payment, repaid in taka; proof is invoice + card-statement line + repayment receipt. New line **H, bank and transfer costs, $115 (BDT 14,375)**, an allowance of about 5% of $2,279 (*est.*), spent only under option B (30.50 / 11.50 / 28.50 / 44.50 by quarter). The owner added it on top rather than cutting the reserve ("we don't have a cap yet, we're preparing the budget"): lines $3,898, reserve $617 unchanged, **cap $4,515 (BDT 564,375)**. Written into the budget file (line H, quarter table, 'Payment: two options'), the sprint page (Payment section, ledger account H, appendix 'Payment options' with validation) and the deck (budget slide, new payment slide, ask, cover).
- **Updated the same day (owner: Claude paid monthly, Max in each quarter's final month):** foreign payments $2,279 → $2,639 (about 24 payments), H $115 → $133 (27.50 / 18.50 / 36 / 51, still 5%, owner's choice), lines $4,276, **cap $4,893 (BDT 611,625)**, option A $4,760 (BDT 595,000).
- **Still open under option B:** (a) and (c) above: the helper's travel-quota endorsement must cover about $1,639 beyond the USD 1,000 allowance, and the helper's bank has not given its rates, so the 5% is not measured. If the sponsor chooses option A, both fall away.

## Note: the students version (from Q5, not adopted)
Goal: the tool students at 2 to 3 public-university IR and political science departments reach for, measured by a Q4 survey.
- **Build:** sign-in by university email with a daily limit; regions chosen from the course outlines; references in the department's citation style; the perspectives view; Bangla and English; two or three teachers try it in Q3.
- **Cost (*est.*, usage assumed: 300 students × 3 answers a week × 20 weeks = 18,000 answers):** $648 (BDT 81,000) at $0.036 an answer, or $32 (BDT 4,050) on Claude Haiku 5.5 at about $0.0018 an answer if it passes the 300-question test. Server 3 months earlier: $70 (BDT 8,775).
- **Conflicts with owner decisions:** testers only in Q4 and at most 10; no AI answers for the public; outreach left out. Also competes with the owner's 10 approval hours a week.

## Note: the student pilot (from Q11, not adopted)
An AI website for region 1 only, opened at week 13 to one department (50 students, sign-in, daily limit), every answer with quote, source, location and a link to the original. Not before week 12: region 1 and the accuracy test finish in sprints 4 to 6.
- **Extra cost (*est.*, 50 students × 3 answers a week × weeks 14 to 52 = 5,850 answers):** answers $211 (BDT 26,375) at $0.036, or about $11 (BDT 1,375) on Claude Haiku 5.5 if it passes the test; server from week 12 not week 37, 6 more months × $23.40 = $140 (BDT 17,550). Total $351 (BDT 43,925).
- **Paid for by:** students replace the Q4 testers (B6, $270, BDT 33,750); NewsAPI.ai 6 months → 4 (D, $180, BDT 22,500). Frees $450 (BDT 56,250); about $99 (BDT 12,325) left. Cap unchanged.
- **Changes owner decisions:** no AI answers for the public; owner the only user until week 40; testers only in Q4, at most 10. Adds student support to the owner's time.

## Question log

| # | Sponsor's question | Short answer | Gaps |
|---|---|---|---|
| 1 | Why can't I use NotebookLM? | Fine for reading; it keeps no checked claims and its model can't be held fixed to measure accuracy | 2 |
| 2 | You'll explain it this way to the sponsor? | No; rewritten in plain words; the claim needs the side-by-side test to back it | 2 |
| 3 | What value does the first code release add; why not publish today and save a week? | Credibility and keeping the open-source promise; today it would publish 166 third-party texts and a paid AI chat; saves no time or money | 3 |
| 4 | Will it be a top pick for geopolitics in one year? | No; the year funds the proof (six regions, measured accuracy, 10 testers, paper) | 1, 8 |
| 5 | What would you build to be top 10 for IR and political science students? | The students version (note above); cap can hold if a cheaper model passes the test; needs three owner decisions changed | 1, 8 |
| 6 | You do see the gaps, right? | Yes; listed as gaps 1 to 7 | all |
| 7 | A read-only site is nothing in the age of AI; why invest in a Wikipedia page? | You aren't paying for the site ($0); it shows the checked evidence the AI stands on, which Wikipedia doesn't keep. Fair hit: it's framed badly and shows no AI | 9 |
| 8 | You already pay for Claude Pro; why a separate owner's-use line? | Pro is for building; it can't power the site's own model calls, which go through OpenRouter and are billed per answer. Fair hit: 10 Sonnet checks a day is assumed and may overlap the evaluation test | 4 |
| 9 | Practically, do I need that line? | The $5 for debugging, yes; the $95 for Sonnet checks, no. A weekly 20-question check costs about $40 (BDT 5,000), so the line could be about $45 (BDT 5,625). Owner: keep $100 | 4 |
| 10 | After Q1 I see a well-documented Wikipedia page costing BDT 90K | Right sum ($721.50, BDT 90,187.50); half is salary, $200 (BDT 25,000) is a year of Claude Pro, the site is $0. Fair hit: the AI work is invisible; show a recorded demo and the score sheet in the Q1 report | 9 |
| 11 | For BDT 1 lakh I should get an AI website that helps students with proper resources | Possible from week 13 for region 1 only, one department, sign-in and daily limit; extra $351 (BDT 43,925) paid by replacing Q4 testers and cutting NewsAPI.ai by 2 months; cap unchanged; changes three owner decisions | 1, 8, 9 |
| 12 | Why can't we take Hostinger's Unlimited plan? Which plan, at what price? | Unlimited is shared web hosting: no Python server that stays running, fair-use limits, 48 months up front. KVM 1 server instead, at its normal $19.49 a month (BDT 2,436), not the sale price; hosting $110 → $93 (BDT 11,625), the $17 (BDT 2,125) moved to the reserve; cap unchanged | 4 |
| 12 | Can we publish an article at the end of Q1? | Yes, at $0: report the first two accuracy test runs on region 1, with real wrong answers against checked evidence; owner's article, sponsor acknowledged; venue undecided | 6, 9 |
| 13 | What if we take the server for a whole year, from Q1? | Fits at the 12-month renewal price, $155.88 (BDT 19,485); hosting $171 (BDT 21,375), reserve $601 (BDT 75,125), cap unchanged. At the crossed-out price the risks are $67 (BDT 8,375) short. Adopted. Weak point: under the stress test the year now runs $9 (BDT 1,125) over the reserve | 4 |
| 13 | Add the Q1 article to the plan | Owner said yes; added on 2026-12-12 with the gap 1 fix (budget, sprint page, deck, handoff) | 9 |
| 14 | What do I get at the end of Q2, and why pay almost BDT 60K? | $463.50 (BDT 57,937.50), 78% salary; buys regions 2 and 3, test fixes, saved research, tester accounts. Fair hit: none of it is visible; put regions 2 and 3 on the public site and the score change in the report | 10 |
| 15 | (Fixing gap 1) Who is the main user? | Students first; researchers and journalists as Q4 testers; five languages with volunteer reviewers; cap raised to $4,140 (BDT 517,500) | 1 fixed |
| 16 | (Fixing gap 3) Does the plan cover the repository problems? | OpenRouter move was already in sprint 1; added the fresh-history public repository (sprint 2) and the public pages without the chat box (sprint 6) | 3 fixed |
| 17 | (Fixing gap 4) Which assumptions can be measured, and when? | Each gets a sprint and an if-wrong rule; $0.036 relabelled partly measured; approval time to be measured in sprint 3 (breaks at 33 s); own domain | 4 fixed |
| 18 | (Owner) I am the Lead Researcher of "Geopolitical Knowledgebase"; use the project name | Deck now says Lead Researcher; tool renamed from Xyra to the Geopolitical Knowledgebase everywhere in the plan | — |
| 19 | (Fixing gap 5) What slips, and who stands in? | Nothing slips: the lead researcher makes up lost time (catch-up week, then extra hours); no backup; risk accepted and written down | 5 decided |
| 20 | (Fixing gap 7) Open models, NewsAPI terms, decision date | Open models may replace the main model; NewsAPI asked in sprint 13; date aligned to sprint 18. Gap 6 skipped by the owner | 7 fixed, 6 skipped |
| 21 | (Fixing gap 8) Say what year one is for | One statement: year one proves the method with students first; top-pick reach is year two, on year one's results | 8 fixed |
| 22 | (Owner reopened gap 8) What does the sponsor get each quarter? | Per-quarter table; BUP 20 in Q1 → 50 in Q2 → 100 across campuses in Q3–Q4; four student-led focus groups; cap $4,400 (BDT 550,000) | 8 fixed |
| 23 | (Fixing gap 9) Does the public site show the AI? | Front page framed as the evidence layer; from sprint 7, real BUP students' questions with answers and evidence, with consent, no names, $0 | 9 fixed |
| 24 | (Fixing gap 10) Do regions go public as they pass? | Yes: 1 / 3 / 5 / 6 regions public by each quarter's end, $0 | 10 fixed |
| 25 | (Fixing gap 6) What can be filled now? | Start January 2027; venues 'to be chosen'; AI-error box cut until the test; supporters (two BUP IR teachers) to be asked; name, bio, screenshot left to the owner | 6 partly fixed |
| 26 | (Owner) The sponsor pays in dollars into my regular BRAC Bank account | Dollars become taka on arrival; foreign card spending about $2,279 (BDT 284,875) a year is over the central bank's USD 1,000 yearly online allowance without a travel-quota card; USD 300 a payment; bank charges, exchange spread and any VAT not costed | 11 open |
| 27 | (Owner, answering the bank questions) BRAC's answers; a helper in Bangladesh pays by their own card, invoices in their name | Receiving is free, buying rate on the day, no USD account; incentive 2.5% not confirmed; the helper still meets the USD 1,000 limit; proof in the helper's name; helper's bank costs unknown | 11 open |
| 28 | (Owner) The helper knows the steps; offer two options, the sponsor paying vendors directly preferred; a lump sum for bank costs | Option A (sponsor pays vendors, $4,400) or B (helper route, $4,515 with line H $115); cap not yet agreed, so H is added on top | 11 partly fixed |
| 29 | (Owner) Each quarter's final month needs Claude Max; take Pro monthly, not yearly; never Pro and Max in the same month | Line A $200 → $560 (8 × Pro $20 + 4 × Max $100, read on claude.com/pricing 2026-12-18); H kept at 5%, $133; cap $4,893; reserve unchanged, its Max risk now 'one more month' | 11 partly fixed |
