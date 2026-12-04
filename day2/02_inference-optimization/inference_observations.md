# Inference Optimization (Project HELVETICA): Observations

Goal: make ClauseScan (contract review) meet the SLA: accuracy >= 90%, p50 <= 5s, COGS <= $0.02/contract at production scale. Only the `CONFIG`-driven Part 5 cells were added; the original baseline cells were left as they were.

## Baseline (v0)

| Metric | v0 | SLA |
|---|---|---|
| Accuracy | 100% (30/30 fields) | >= 90% |
| p50 latency | 45.6s | <= 5s (fail) |
| Lab cost / contract | $0.1858 | n/a |

Why: two top-tier-model calls per contract, the playbook re-sent at full price each time, verbose prose output, no streaming, sequential.

## Lever findings

| Lever | Finding |
|---|---|
| 1. Caching | Works. Playbook plus instruction is about 7.9K tokens, read at 0.1x |
| 2. Routing | First triage silently labelled everything COMPLEX: Haiku returned a thinking block, `max_tokens=150` ran out, no text, parse failed, fail-safe default COMPLEX. After raising `max_tokens` to 1000: 1 of 6 ROUTINE. Routing then cost more than it saved |
| 3. Structured output | One schema pass: about 15x faster, 8x cheaper on the test contract |
| 4. Streaming | TTFT 701ms vs TTC 1,991ms on the single pass |
| 5. Parallelism | Timings unreliable (repeat requests came back almost instantly, 0-1s for six calls), no conclusion drawn |
| 6. Batch | Requests built, not submitted |

Key diagnostic (Haiku, C-103): 973 uncached input, 7,881 cache read, 965 output tokens. Output was about 73% of the call cost, mostly thinking.

## Sprint runs (6-contract sample)

| Run | Config | Acc | p50 | Lab $/c | Modelled prod $/c | COGS SLA |
|---|---|---|---|---|---|---|
| A | Sonnet, one pass, cached, effort low | 100% | 2.1s | $0.0088 | $0.0403 | Fail |
| B | Haiku, one pass, cached (thinking on) | 100% | 3.3s | $0.0053 | $0.0246 | Fail |
| C | Triage routed (Haiku/Sonnet) | 100% | 3.8s | $0.0101 | $0.0463 | Fail |
| **E** | **Haiku, one pass, cached, thinking disabled** | **100%** | **1.9s** | **$0.0028** | **$0.0129** | **Pass** |

## Final config (frozen)

Run E: `routine_model = complex_model = Haiku`, `structured_single_pass`, `cache_playbook`, `max_tokens=1000`, `thinking` disabled, no routing. Chosen by rule: accuracy >= 90%, no missing JSON, p50 <= 5s, then lowest cost.

## Holdout (C-201, C-202; run once, not tuned against)

Accuracy 100% (10/10 fields), p50 2.0s, $0.0031/contract. Gate passed.

## Result vs v0

| | v0 | Run E |
|---|---|---|
| Accuracy | 100% | 100% (sample and holdout) |
| p50 | 45.6s | 1.9s (about 24x faster) |
| Lab cost / contract | $0.1858 | $0.0028 (about 66x cheaper) |
| Modelled production COGS | n/a | about $0.0129, under the $0.02 SLA |

## Caveats

- **Production cost is modelled, not measured.** It assumes documents about 8x longer than the sample and 85% of work in the Batch API at half price. Batch may not be available on this provider; with no batch discount the cost would be about $0.022, which would fail the SLA.
- **Small samples.** Six sample contracts and two plain holdout contracts. This shows no obvious overfitting, not a 90% rate across the estate. Thinking-off accuracy should be audited on real contracts.
- **The engagement score (4,523) is inflated** because v0 was very slow; use the SLA table instead.
- **A single-call test on C-103 with thinking disabled printed $0.01216** for 267 output tokens, which is inconsistent with the full run ($0.0028). Cause not established (possibly a cold cache); the full run was trusted.
- **The steering-committee slide cell had not been run** when this was written, so no slide figures are recorded here.
- Routing was not tested on a mostly routine estate and may pay off there.

## Lessons

- Silent fallbacks hide bugs: the "fail-safe" COMPLEX default masked a token-limit failure. Print when a parse fails.
- Thinking tokens bill as output and count against `max_tokens`. Check blocks and token split before tuning prompts.
- Measure where the cost goes before optimizing. Here it was output, not the playbook.
- Repeat identical requests can return implausibly fast, so use fresh requests when comparing latency.
