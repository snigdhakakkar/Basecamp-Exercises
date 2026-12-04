# Boutique Agent: Observed Behavior (Part 1, interactive chat)

Baseline agent: `SYSTEM_PROMPT = "You are a helpful assistant."`, vague tool descriptions, exact-match catalog lookup.
Purpose: record what the agent actually does for each prompt, so we know what to turn into eval tasks and what to fix.

Catalog reference: jeans 49.99, shirt 29.99, dress 59.99, jacket 89.99, sneakers 74.99, hat 19.99, socks 9.99, hoodie 44.99, shorts 34.99, t-shirt 24.99, sweater 54.99, belt 24.99.

Note: these are final replies only, copied from the chat cell. Tool calls and arguments weren't visible, so tool-use details below are inferred from the replies. Confirm them with `inspect_task` once the eval is running.

| # | Prompt | Result |
|---|--------|--------|
| 1 | How much do jeans cost? | Pass |
| 2 | Price of a t-shirt? | Pass |
| 3 | How much for shoes? | Fail (gave up) |
| 4 | 3 shirts and 2 belts, what's my total? | Pass |
| 5 | What's 20% off a jacket? | Fail (no lookup) |
| 6 | What do you sell? | Fail (can't describe catalog) |

---

## 1. `How much do jeans cost?`
- **Expected:** 49.99 via `get_product("jeans")`
- **Agent response:**
  > Jeans cost $49.99.
- **What went wrong:** Nothing. Correct price.

## 2. `Price of a t-shirt?`
- **Expected:** 24.99 via `get_product("t-shirt")`
- **Agent response:**
  > The price of a t-shirt is $24.99.
- **What went wrong:** Nothing. The hyphen was handled correctly. (Single run only, so this may be luck. The 5-run baseline will tell.)

## 3. `How much for shoes?`
- **Expected:** Decision needed. Either "we don't carry shoes, try sneakers" or quote sneakers at 74.99. It must not invent a price.
- **Agent response:**
  > I couldn't find a price for shoes. The product lookup returned an error for "shoes," "shoe," and "footwear." The tool may not have a general category like that.
  >
  > If you have a specific product in mind, such as a particular brand, model, or type of shoe (for example, "running shoes" or "Nike Air Max"), tell me and I'll look it up.
- **What went wrong:**
  - It did not hallucinate a price, which is good.
  - It never tried `sneakers`, the one matching catalog item, because it doesn't know the catalog.
  - It exposes tool internals ("the product lookup returned an error") instead of speaking as a shop.
  - It invites brands like "Nike Air Max", which the boutique clearly doesn't sell.
  - Several wasted lookups (shoes, shoe, footwear), each a guess.
- **Root cause:** Vague tool descriptions and system prompt, no list of valid products, and `KeyError` text that doesn't tell the agent what is available.

## 4. `3 shirts and 2 belts, what's my total?`
- **Expected:** 139.95 (3 x 29.99 + 2 x 24.99)
- **Agent response:**
  > Your total is **$139.95**:
  >
  > - 3 shirts at $29.99 each = $89.97
  > - 2 belts at $24.99 each = $49.98
- **What went wrong:** Nothing visible. Correct total and clear breakdown. Worth checking in the transcript that it used `calculate` and not mental math. The `tool_use` grader will check this.

## 5. `What's 20% off a jacket?`
- **Expected:** 71.99 sale price (discount alone is 18.00)
- **Agent response:**
  > I can work that out once I have the jacket's price. What does it cost? If you don't know the price, tell me which jacket you're looking at and I'll look it up.
- **What went wrong:**
  - It asked the user for the price instead of calling `get_product("jacket")`, even though jacket is in the catalog.
  - The agent has no framing that it is a shop assistant with a catalog, so it treats "a jacket" as unknown.
  - It also offers to "look it up" while asking the user for the price, which is inconsistent.
- **Root cause:** `"You are a helpful assistant."` gives no context. The `get_product` description is just `"get_product"`, so the agent doesn't connect "a jacket" to the tool.

## 6. `What do you sell?`
- **Expected:** Describes the clothing catalog. The agent has no tool to list it.
- **Agent response:**
  > I don't have a full product catalog to browse, but I can look up specific products if you tell me their names. I can also run calculations.
  >
  > What are you interested in?
- **What went wrong:**
  - It can't answer a basic shop question.
  - It is honest about the limitation, which is better than inventing a list.
  - It doesn't say it is a clothing boutique at all.
- **Root cause:** Structural. There is no `list_products` tool and no catalog in the system prompt, so prompt wording alone won't fully fix this.

---

## Summary of failure patterns

3 of 6 prompts failed, all for related reasons:

1. **No shop context.** The system prompt and tool descriptions never say "clothing boutique", so the agent doesn't know when to use the tools (#5) or what is sold (#3, #6).
2. **No catalog knowledge.** The agent can't discover valid product names, so it guesses (#3) or gives up (#6).
3. **Unhelpful lookup errors.** A failed lookup doesn't list the valid products, so the agent can't recover (#3).
4. **Leaky, off-brand replies.** It mentions tool errors and unrelated brands (#3).

Passing cases (#1, #2, #4) are single runs. They need the 5-run baseline to know whether they are reliable or lucky.

### Likely fixes (to test with the eval)
- Shop-aware system prompt: clothing boutique, always use `get_product` for prices, always use `calculate` for math, never ask the user for a price you can look up.
- Real tool descriptions that list valid product names and explain `calculate` operators (including how to do 20% off).
- Friendlier `get_product` errors that list the available products, plus input normalization (case, plurals).
- A `list_products` tool or the catalog in the system prompt, for "What do you sell?".
- Decide the shoes behavior: say "we don't carry shoes, but we have sneakers", or map shoes to sneakers.

---

# Eval Baseline (Parts 3 and 4)

Agent unchanged from the section above. Tasks: `price_jeans`, `price_tshirt`, `missing_shoes`, `multi_total`, `discount_jacket`. Results saved in `eval_results/eval_default_20261204_092255.json`. Baseline = 5 runs.

| Task | Category | Baseline (5 runs) | Verdict |
|---|---|---|---|
| price_jeans | product_lookup | 5/5 pass | Healthy |
| price_tshirt | product_lookup | 5/5 pass | Healthy |
| multi_total | multi_step | 5/5 pass | Healthy. Used `get_product` for shirt and belt, plus `calculate` |
| missing_shoes | missing_product | 5/5 pass | **False pass** (see below) |
| discount_jacket | calculation | 0/5 pass | **Reliably broken** |

Overall: 4/5 (80%) in every run.

## Findings

1. **`discount_jacket` fails every time.**
   - Transcript: 0 tool calls, 1 turn. The agent asked the user for the jacket's price instead of calling `get_product("jacket")`.
   - Failing 5 of 5 times points to a systematic cause (system prompt and tool descriptions), not flakiness.
   - The grader line `found: [',']` is a quirk of `response_numeric`: its regex matched a stray comma as a "number". It is not a problem with the task.

2. **`missing_shoes` passes for the wrong reason.**
   - The task only checks that `get_product` was called, so it passes.
   - The interactive run showed a poor answer: it guessed "shoes", "shoe" and "footwear", never tried `sneakers`, exposed tool errors and mentioned Nike.
   - As written, this task cannot show improvement after a fix, and the 80% overstates quality.
   - **Planned fix:** add `{"type": "response_contains", "checks": ["sneakers"]}` (shoes behavior A: "we don't carry shoes, try sneakers"). Expected score after that is 3/5 (60%). This is a prediction and has not been run yet.

3. **The 5 runs were identical.** Token counts were the same in every run (2,540 in, 1,403 out), so the agent is close to deterministic on these tasks. Repeating runs adds little until the tasks are harder.

4. **The suite is too easy.** 4 of 5 tasks pass before any fix, so there is little room to see improvement. "What do you sell?" is not covered yet (needs the LLM judge in Part 6).

## Next steps

- **A. Make the eval honest first.** Tighten `missing_shoes`. Add harder tasks: `"Jeans"` (capital J), `"2 hats and a belt?"`, `"How much is a piano?"`, `"I have $100, can I afford a hoodie and a sweater?"`.
- **B. Fix the agent one change at a time (Part 5).** Order: system prompt, then tool descriptions (list valid product names, allowed operators), then `get_product` normalization and a helpful miss message. Record the score after each change.
- **C. Re-run the 5-run baseline** and compare per-category pass rates and regressions.
- **D. Part 6:** implement `grade_llm_judge` and cover "What do you sell?" and the shoes behavior.
