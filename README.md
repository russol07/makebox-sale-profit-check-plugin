# Sale & Profit Check for Etsy

See what a discount leaves you, listing by listing, before you set up the sale.

## What you can do

- **Check a sale.** Profit for each listing at 10, 20 or any other percent off.
- **Find the limit.** The biggest discount that still keeps the profit you want.
- **See profit now.** Which listings earn well and which hardly earn anything.
- **Check a price change.** Profit before and after, and how many sales bring the same money.
- **Choose sale dates.** The next retail moments, with time to deliver.

## Try it

- "What happens to my profit if I run a 25% sale on Etsy?"
- "How much can I discount this mug and still make 8 dollars?"
- "Which of my Etsy listings make the least profit?"
- "If I raise my mug from 34 to 37 dollars, how much more do I keep?"

## The window in the chat

Your listings with the profit now and in the sale. Move the discount and see which ones would lose money. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

The check changes nothing. If you ask, Claude saves the cost of a product in MakeBox. It cannot start a sale: you set it up in Etsy Shop Manager, Marketing, Sales and discounts.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. Claude can use them only if you ask for that work.

## What you need

Prices and costs typed in the chat are enough. To use your live listings and saved costs, you need a MakeBox account with your Etsy shop connected; saved product costs need a plan that includes Inventory.

Sign in once: in Claude open Customize, Connectors, MakeBox, Connect. In Claude Code use `/mcp`, choose `makebox`, then Authenticate. MakeBox has a free allowance and paid plans. Your account page shows your plan and limits: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for a sale across several listings. For the price and the exact fees of one product in your country, use Product Pricing for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

Claude sends MakeBox the request it needs: the discount to check and, if you ask to save it, the cost of a product. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

The figures are estimates with Etsy fees for a seller in the United States. Shipping, ads and tax are left out unless you give them. A discount does not guarantee more sales. This is not tax or financial advice.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
