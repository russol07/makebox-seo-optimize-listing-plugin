# Connection and limits

## Not signed in

There are no MakeBox tools, there is only a sign-in tool, or a call fails with a sign-in error. Do the work that needs no connection. In the first reply add one short note in the seller's language, outside any text they will paste:

- MakeBox is installed but not signed in, so this answer uses only what the seller sent. Keyword data, reading the shop and changes on Etsy are paused.
- Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Guide with pictures: https://makebox.ai/etsy-mcp#connect

Say it once per conversation. After the seller says they signed in, check once with `get_account_status`.

## Signed in, no Etsy shop

Keyword lookups, pasted text and reading an active listing by its Etsy link or ID still work. Drafts, inactive listings, the list of their listings and any change need the shop linked at https://app.makebox.ai/account#etsy-connect

## A limit was reached

Repeat the number and period from the tool message. Do not retry, do not switch to another tool to get around it, and finish what needs no tool. The account page shows the plan and usage: https://app.makebox.ai/account

If the message says the shared Etsy allowance is used up, work from pasted text and tell the seller that reading the shop is paused for now.

## Use few Etsy reads

All sellers share one daily Etsy allowance.

- Read one listing once and reuse the answer for the whole conversation.
- For several listings use the copy saved in MakeBox: `list_listings` with `live: false`. Say that it is the saved copy and may be older than Etsy.
- With `live: false`, `list_listings` returns two numbers. Tools whose name starts with `etsy_` need `etsy_listing_id`. The plain `id` is the MakeBox number. No `etsy_listing_id` means the listing is not on Etsy yet.
- Do not open other sellers' shops or listings one by one. Keyword data comes from `search_keywords` and `check_keywords`, which read the MakeBox keyword base.
