---
name: find-discount-limit
description: Find the biggest discount an Etsy listing can take while keeping a chosen profit or margin. Use when a seller asks how much they can discount, the lowest price they can accept, or break-even for a sale.
---

# How far can the discount go

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your listings and saved costs is paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Ask for the profit to keep if the seller did not say: an amount per sale, or zero for break-even. Price and cost as in [check-sale-profit](../check-sale-profit/SKILL.md).

## Calculate

With the [profit formula](../../references/profit-formula.md):

lowest sale price = (cost + profit to keep + 0.45) ÷ 0.905

biggest discount = 1 − lowest sale price ÷ price now, in percent, **rounded down** to a whole percent.

Then put the rounded discount back into the formula and show the profit it leaves. It must be at least the profit to keep; if rounding of cents breaks that, go one percent lower. If the lowest price is above the price now, there is no room for a discount: say so, and give the price that would be needed.

With shipping, use the longer form in the reference.

For several listings, one sale has one percentage, so the listing with the least room sets the limit. Show which one it is, and what the limit would be without it.

## Answer

The biggest discount in the first sentence, with the sale price and profit. Then a small table with three steps, for example that limit, five points less and ten points less. Then show the result in [the window](../../references/window.md) if this app can.
