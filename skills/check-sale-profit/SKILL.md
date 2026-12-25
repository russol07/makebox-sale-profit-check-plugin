---
name: check-sale-profit
description: Check what an Etsy sale or discount does to profit for one or many listings, after Etsy fees and costs. Use before a seller runs a sale, Black Friday or coupon, or asks if a percentage off still makes money.
---

# Check a sale

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your listings and saved costs is paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Collect

You need the discount, the price and the cost of each item. Cost is what one item costs the seller: material, packing, work if they count it. Never estimate a cost or show an example with one. Without a cost, give what is left after fees now and in the sale: that is the most the item may cost before it loses money. Mark it "cost needed" and ask for the cost.

- **Typed or pasted:** use that. No tool is needed.
- **From the shop:** `get_sale_calendar` with `percent`, once. It returns price, `unit_cost` and margin after the discount for live listings, lowest margin first, up to `limit: 100`. `margin` also says how many listings have a cost and how many would lose money.

If the tool is refused, ask for prices and costs and go on.

## Calculate

Use the [profit formula](../../references/profit-formula.md). Show money, not only percent. If the seller gives shipping they charge, their label cost or ads, include them and say so. Seller outside the United States: say that the fees differ and use their rates if they give them.

A listing with sizes or other options has several prices. One line per option, or say which price you used.

## Judge

- **Loses money:** profit below zero. Suggest leaving it out or a smaller discount.
- **Hardly earns:** profit under the amount the seller named. If they named none, only show the figures.
- Do not say that a sale will bring more orders. To help them decide, give one honest figure: how many sales at the lower profit bring the same money as one or ten sales now.

If the seller asks you to guess a cost, do not. Show what is left after Etsy fees, before costs, and ask for the cost. Do not put an example cost in its place.

## Answer

One sentence: how many listings keep a profit at this discount and how many do not. Then a table: listing, price now, sale price, Etsy fees, cost, profit now, profit in the sale. Then show the result in [the window](../../references/window.md) if this app can.

A sale is set up in Etsy Shop Manager, Marketing, Sales and discounts. You cannot start, change or see sales from here. Do not lower prices in the listings instead, unless the seller asks for that.
