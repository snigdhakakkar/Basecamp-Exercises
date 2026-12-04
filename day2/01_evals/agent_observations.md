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
