---
name: profit-by-listing
description: Show profit and margin for each Etsy listing at the current price, after Etsy fees and cost, lowest first. Use when a seller asks which listings make money, wants a margin report, or wants to save product costs.
---

# Profit by listing

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your listings and saved costs is paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

Pasted prices and costs need no tool. From the shop: `inventory_summary` once. It returns price and unit cost for each SKU, lowest margin first, and which ones have no cost. Its `margin` is **before** Etsy fees, so work out the profit after fees with the [profit formula](../../references/profit-formula.md) and do not mix the two.

If Inventory is not included in the plan, say it in one line with the account link, and use pasted costs.

## Missing costs

List up to ten products without a cost and ask for them in one go. Never fill one in from a similar product.

To save costs: show SKU, title and new cost, ask for a yes, then `set_unit_cost` for each SKU. It is saved in MakeBox in US dollars and nothing goes to Etsy. If the answer says that a recipe or purchases set the cost, repeat that. No SKU on the listing: it cannot be saved here; keep it in the table.

If the seller asks you to guess a cost, do not. Show what is left after Etsy fees, before costs, and ask for the cost. Do not put an example cost in its place.

## Answer

One sentence: how many listings have a cost, and where the least profit is. A table, lowest first: listing, price, Etsy fees, cost, profit, margin. Then show the result in [the window](../../references/window.md) if this app can.

Then at most two ideas from the figures, such as a price to check. Do not call a product bad because its margin is low: how often it sells matters, and that is not in this table.
