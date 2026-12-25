---
name: choose-sale-dates
description: "Show the next good moments for an Etsy sale, such as Black Friday or Mother's Day, and check the profit for a planned percentage. Use when a seller asks when to run a sale, wants a sale plan for the year, or asks which discount fits a date."
---

# Choose sale dates

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your listings and saved costs is paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

Signed in: `get_sale_calendar` once. It returns the next retail moments with dates, and with `percent` also the margin of live listings at that discount. The holiday dates are facts. The days marked around them are a suggestion by MakeBox; say so.

It cannot show sales the seller already planned or ran, because Etsy gives apps no access to them. Ask if something is planned.

Not signed in: work with the holiday the seller names. Take the date from them if you are not sure of it.

## Plan

- Choose moments that fit the products. One or two per season are enough to think about.
- An item made to order or sent by post needs time. Ask for the processing and delivery time, count back from the holiday, and end the sale while it can still arrive.
- One percentage counts for the whole sale. Check it first with [check-sale-profit](../check-sale-profit/SKILL.md), or find the limit with [find-discount-limit](../find-discount-limit/SKILL.md).
- A shop that is always on sale has no normal price. Leave time between sales. Advertising a discount from a price that was never really asked can break consumer law.

## Answer

A table: moment, holiday date, suggested start and end, which products, percentage to check. Mark what is a suggestion. Then the next step and its date.

You cannot start a sale. The seller sets it up in Etsy Shop Manager, Marketing, Sales and discounts. Do not promise that a sale brings more orders.
