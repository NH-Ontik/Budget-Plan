# Open-model hosting through OpenRouter: report (read 2026-12-12)

**Status: research report, not a budget change.** It does not alter the cap (US$3,740) or any line of `budget-12-months-2026-12.md`. Section 8 lists where it disagrees with that plan, for the owner to decide.

Question asked: which open-source models fit Xyra's analysis work, which to use at the start, which to test in the middle, and which hosts to pin, given that **all model calls go through OpenRouter** (owner decision) and **rate limits cannot be afforded in any phase** (owner, 2026-12-12).

## 1. What the use case needs

| Need | Why it matters |
|---|---|
| Long context (128K or more) | Many articles, reports and earlier briefs in one request |
| Strong reasoning | Causes, scenarios, second-order effects, conflicting sources |
| Multilingual strength | Russian, Chinese, Arabic, Persian and similar sources |
| Low political bias and refusal | Some Chinese-trained models soften or refuse on Taiwan, Xinjiang and similar topics (**not measured here**; test in the middle phase) |
| Reliable structured output | JSON for evidence logs and authenticity checks |
| Low cost at volume | Token-heavy work |

A single long output of 30,000 to 50,000 tokens is a quality and limit risk on every host. Split the work into passes: evidence, authenticity, synthesis in sections of about 5,000 to 10,000 tokens, then assemble in code.

## 2. Phase plan

| Phase | Aim | Model spend |
|---|---|---|
| 1. Architecture | Build the plumbing and the test harness; commit to no model | Near zero: mocks, recorded responses, a few paid calls on cheap models |
| 2. Middle (commit window) | Compare candidates on your own test sets, then commit to a set | Largest share |
| 3. Last (UX testing, academic output) | Freeze models and hosts; same behaviour for users and for the paper | Real users plus final runs |

Why OpenRouter stays through phase 3: moving host at the start of phase 3 would change model behaviour (precision, serving stack) just when results must be comparable. Pin the model and host, and log every request and response with the host that served it.

## 3. Limits: what can stop a request

Read on [openrouter.ai/docs/api_reference/limits](https://openrouter.ai/docs/api_reference/limits), 2026-12-12.

| Limit | Applies to | Effect |
|---|---|---|
| Free variants (`:free`) | Free models only | 20 requests a minute; 50 a day under $10 of credits bought, 1,000 a day above |
| Host limits | Any model, per host | A 429 from the host; OpenRouter retries other hosts unless restricted |
| In-flight spending budget | Prepaid accounts, mainly new or low-balance | A 402 when the estimated cost of running requests (input plus `max_tokens`) exceeds a share of the balance; threshold not published; invoice-billed accounts exempt |
| Your own key cap or budget | Any capped key | A 402 or 403 once spent |

Paid models have **no platform-level request cap** (same page). **Free models therefore do not meet the owner's no-rate-limit rule**, in any phase.

Practical rules: set `max_tokens` to what each pass needs, not the model maximum; keep a healthy balance; set key caps with headroom and alerts; pin an **ordered list of two or three hosts** per model with the same precision and allow fallback only among them (parameter names: check the routing docs, not verified here). Per-host concurrency limits are **not published** in what was read: load-test each pinned host at the expected concurrency in phase 2.

## 4. Candidate models

Prices are OpenRouter's per-host rates, read through its public model-endpoint listing on 2026-12-12. Quality ranks come from secondary blogs that disagree with one another and are **not verified**; the middle-phase tests decide.

| Model | Origin | Context | Role to test | Note |
|---|---|---|---|---|
| Kimi K3.1 Pro | China | 1M | Primary reasoner | Most often ranked first among open-weight models; dearest output |
| DeepSeek V4 Pro | China | 1M | Primary reasoner | Strong reasoning at a fraction of Kimi's output price |
| GLM-5.3 | China | 1M | Primary reasoner | Mid price |
| DeepSeek V4.1 Flash 1017 | China | 1M | Cheap worker | Very cheap, 1M context |
| Qwen4-35B-A3B | China | 1M | Cheap worker | Qwen's multilingual strength |
| gpt-oss-120b | US | 131K | Worker and cross-check | Western-trained bias counterweight; smaller context |
| Nemotron 3 Ultra 550B | US | 262K | Cross-check | Quality **not evidenced**; one host reports a price |
| Gemma 4 31B | US | 131K to 262K (host-dependent) | Cross-check, small-window tests | Likely not a primary reasoner |

Leave out: Kimi K3 (older, $14.25 output against $9.50), Llama 3.3 70B and Llama 4 Scout (older, smaller context), the Qwen "Max" and "Prime" variants (not confirmed open-weight), and closed models listed by hosts.

Watch list, **unverified and not checked on OpenRouter**: Amazon Ergo, Tencent Hy4, InclusionAI Ling 3.2 Flash, named in the same secondary rankings. Check the catalogue in phase 2.

## 5. Phase 1 table (paid models only)

Cost per report is 200,000 tokens in and 40,000 out (**an assumed mix, not measured**), with the 5.5% OpenRouter fee. Uptime is OpenRouter's one-day figure. Use the reliable host, since failures cannot be afforded.

| Model | Reliable host (precision) | Cost per report | 1-day uptime | Cheapest host | Its cost | Its uptime |
|---|---|---:|---:|---|---:|---:|
| gpt-oss-20b | DeepInfra (bf16) | $0.010 | 99.4% | Darkbloom (fp4) | $0.007 | 96.1% |
| Qwen4-35B-A3B | PrimeIntellect (fp8) | $0.014 | 99.9% | Darkbloom (int4) | $0.011 | 95.8% |
| Nemotron 3.5 Lightning | CoreWeave (bf16) | $0.017 | 100% | Darkbloom (int4) | $0.008 | 100% |
| DeepSeek V4.1 Flash 1017 | Cohere (fp8) | $0.021 | 99.5% | Sail Research (fp4) | $0.016 | 100% |
| Gemma 4 31B | OpenInference (bf16) | $0.035 | 99.8% | Chutes (fp4) | $0.033 | 99.9% |

The OpenInference Gemma endpoint has about a 65K context and 65K maximum output: use it to test small windows, not as a general worker.

## 6. Phase 2 table (test in the middle)

First column: the host to pin first. Then two backups for the ordered fallback list.

| Role | Model | Pin first (cost per report) | Backups (cost) | Cheapest host (cost, 1-day uptime) |
|---|---|---|---|---|
| Primary reasoner | Kimi K3.1 Pro | DeepInfra bf16 ($0.80) | Morph ($0.83), BaseTen ($0.84) | Relace fp4 ($0.40, **92.4%**) |
| Primary reasoner | DeepSeek V4 Pro | DeepInfra ($0.38) | Baidu ($0.076), StreamLake ($0.080) | Baidu fp8 ($0.076, 100%) |
| Primary reasoner | GLM-5.3 | SiliconFlow fp8 ($0.23) | Tenstorrent ($0.23), Sail ($0.29) | Relace fp4 ($0.07, 99.7%) |
| Cheap worker | DeepSeek V4.1 Flash 1017 | Cohere fp8 ($0.021) | Tenstorrent ($0.021), DeepInfra ($0.026) | Sail fp4 ($0.016, 100%) |
| Cheap worker | Qwen4-35B-A3B | PrimeIntellect fp8 ($0.014) | Venice ($0.021), DeepInfra ($0.028) | Darkbloom int4 ($0.011, **95.8%**) |
| Worker and cross-check | gpt-oss-120b | DeepInfra bf16 ($0.015) | Crusoe ($0.021), Cerebras ($0.105) | Near AI fp4 ($0.013, 100%) |
| Cross-check | Nemotron 3 Ultra 550B | Fireworks, precision unlisted ($0.114) | none reported at fp8 or better | Same host |
| Cross-check | Gemma 4 31B | OpenInference bf16 ($0.035) | Makora ($0.040), DeepInfra ($0.047) | Chutes fp4 ($0.033, 99.9%) |

DeepInfra appears wherever the data put it (bf16 or fp8 with high uptime). It is one host among 100 or more on OpenRouter, not a recommendation to leave OpenRouter.

Spread of one model across hosts (same report, with fee): Kimi K3.1 Pro $0.40 to $1.94; DeepSeek V4.1 Flash 1017 $0.016 to $0.17. **Host choice is the largest cost lever**, and the cheapest hosts have the weakest daily uptime.

What to test in the middle: faithfulness on long evidence; bias and refusal on a sensitive-prompt set (30 to 50 prompts: Taiwan, Russia and Ukraine, Gulf politics and similar); accuracy in the key source languages; valid-JSON rate; whether a 5,000 to 10,000 token section stays coherent; cost per full report; throughput at expected concurrency.

## 7. Findings to decide on

- **Cheapest is not cheapest to run.** Relace on Kimi (92.4% a day) and Darkbloom on Qwen4 and gpt-oss-20b (about 96%) have the lowest daily uptime.
- **Quantization differs by host.** DeepInfra serves Kimi K3.1 Pro at bf16; the cheapest hosts mostly serve fp4. Lower precision can change outputs, which matters for bias tests and for the paper. Precision is as OpenRouter reports it.
- **China-hosted cheap hosts.** DeepSeek V4 Pro's two cheapest hosts (Baidu, StreamLake) are China-hosted; the nearest US-hosted option on this list costs about five times more. GLM-5.3's pinned host SiliconFlow is a Chinese company. **Data-retention policy of every host: not checked.** Use OpenRouter's zero-data-retention filter and read each host's policy in phase 2.
- **Nemotron 3 Ultra has no backup host** and reports no precision at fp8 or better. Do not make it the only cross-check.
- **Single host, same price as direct.** On the same host, OpenRouter passes the host's per-token price through; the extra cost is the 5.5% platform fee. OpenRouter wins on one key and invoice, cheaper hosts, and fallback.

## 8. Where this disagrees with the chosen budget

Not changed; for the owner. See `budget-12-months-2026-12.md`.

1. **Free models: settled 2026-12-12.** Line B4 used OpenRouter free models, which have request caps (section 3). On the owner's decision it now uses a cheap paid model (DeepSeek V4.1 Flash 1017, about $0.0009 an answer); the line stays at $100 and the cap is unchanged. The $5 left after the Sonnet checks buys about 5,500 such answers (*est.*; real building volume not measured).
2. **Model set.** The budget answers and grades with Claude Sonnet 5.5, GPT-6.2 Sol, Gemini 4 Hydrogen, Claude Haiku 5.5 and DeepSeek V4.1 Flash. This report concerns open-weight models only. Whether open models would replace, or only join, those in the 300-question test is not decided.
3. **Per-answer cost, for comparison.** At the budget's measured mix (8,000 in, 2,000 out), before fee, checked with a script:

| Model and host | Per answer |
|---|---:|
| Claude Sonnet 5.5 (budget basis) | $0.0360 |
| Kimi K3.1 Pro, DeepInfra bf16 | $0.0342 |
| DeepSeek V4 Pro, DeepInfra fp8 | $0.0156 |
| GLM-5.3, SiliconFlow fp8 | $0.0094 |
| Nemotron 3 Ultra, Fireworks | $0.0048 |
| DeepSeek V4 Pro, Baidu fp8 | $0.0031 |
| Gemma 4 31B, OpenInference bf16 | $0.0015 |
| DeepSeek V4.1 Flash 1017, Cohere fp8 | $0.0009 |
| gpt-oss-120b, DeepInfra bf16 | $0.0006 |
| Qwen4-35B-A3B, PrimeIntellect fp8 | $0.0006 |

Per-answer cost says nothing about quality; open models are only cheaper if they pass the middle-phase tests.

## 9. What was and was not checked

Checked: per-host prices, precision, context, maximum output and uptime for the models above (OpenRouter's public listing, 2026-12-12); OpenRouter's 5.5% platform fee ([pricing page](https://openrouter.ai/pricing)); its limits documentation; DeepInfra's pricing page; all sums, by script.

**Not checked:** model quality and bias (secondary sources only, conflicting); host data-retention policies; per-host concurrency limits; real latency; whether the host list will be the same when phase 3 freezes. Prices and uptime change within minutes (Baidu's DeepSeek V4 Pro price moved between two reads on the same day). Some DeepInfra prices are limited-time promotions (for example 51% off DeepSeek V4.1 Flash 1017); the list price is double.

## Sources

- [OpenRouter models](https://openrouter.ai/models) and its public listing at `openrouter.ai/api/v1/models` and `.../{model}/endpoints`, read 2026-12-12
- [OpenRouter pricing](https://openrouter.ai/pricing), read 2026-12-12
- [OpenRouter limits](https://openrouter.ai/docs/api_reference/limits), read 2026-12-12
- [DeepInfra pricing](https://deepinfra.com/pricing), read 2026-12-12
- Model-ranking blogs (secondary, conflicting, unverified): [thundercompute.com](https://www.thundercompute.com/blog/best-open-source-llms), [geotoolbox.ai](https://geotoolbox.ai/blog/best-open-source-llms), [benchlm.ai](https://benchlm.ai/best/open-source), [benchleader.com](https://www.benchleader.com/best/open-weights-llm)
