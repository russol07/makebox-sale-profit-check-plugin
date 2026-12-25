---
name: price-change-check
description: Check what raising or lowering an Etsy price does to profit per sale, and how many fewer sales would still earn the same. Use when a seller asks whether to raise prices, what a price increase brings, or how a lower price affects profit.
---

# Check a price change

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your listings and saved costs is paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

You need the price now, the new price or the change, and the cost. Cost as in [check-sale-profit](../check-sale-profit/SKILL.md): never estimate it.

This is for a lasting price, not a sale. For a sale use [check-sale-profit](../check-sale-profit/SKILL.md).

## Calculate

With the [profit formula](../../references/profit-formula.md), for the price now and the new price: Etsy fees, profit, margin.

Then the break-even in sales. Take ten sales at the price now, or the seller's own number of sales per month if they give it.

sales needed = profit now × sales now ÷ profit after

Round **up** to a whole sale. If the profit now is zero or less, leave this out and say that the price now loses money. If the profit after is zero or less, say that no number of sales earns the same.

Example, United States: price 34 to 37, cost 9. Fees 3.68 and 3.97. Profit 21.32 and 24.03. Ten sales now bring 213.20; at the new price nine sales bring 216.27.

Several listings: one line each. Listings with sizes or other options: one line for each option, or say which price you used.

## Answer

One sentence: how much more or less stays from one sale. Then a table: price, fees, cost, profit, margin, now and after. Then the number of sales that bring the same money.

You do not know how buyers will react. Do not say that sales will stay or fall. If the seller wants to try, suggest changing a few listings first and comparing their own orders later.

This skill changes no price. Do not raise a price shortly before a sale to make the discount look bigger; that can break consumer law.
