---
name: optimize-many-listings
description: Improve the titles, tags and descriptions of many Etsy listings in one go, with a preview and approval before Etsy. Use when a seller wants to optimize several listings, a section or the whole shop, or asks for bulk SEO.
---

# Optimize many listings

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and changes on Etsy are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Choose the listings

Use the group the seller names. If they say "all", read `list_listings` with `live: false` and `limit: 100`, and suggest up to ten that need it most: empty tags, one-word tags, titles that do not name the item. Leave good listings alone. Listings that sell well: ask before you touch them.

## Two ways

| | You write here | MakeBox writes in the background |
|---|---|---|
| Good for | up to 5 listings at a time | up to 50 in one run |
| Costs | no MakeBox AI allowance | uses the seller's MakeBox AI allowance |

Up to five: write them here, one after another, with [write-title-and-tags](../write-title-and-tags/SKILL.md). More: explain both ways in two sentences and let the seller choose.

Two listings in one shop should not open with the same words or share all tags. Compare the new titles and tags with each other before you show them.

## In the background

1. `quote_bulk_seo` with the listing IDs and the fields. It costs nothing. Tell the seller the exact figure and whether it is enough.
2. After a clear yes to that figure call `start_bulk_seo` once with `confirm: true` and the same IDs and fields. Do not repeat it if the answer is unclear; look with `get_bulk_seo_job`.
3. Check `get_bulk_seo_job` until it is done, with a pause between. Name the listings that failed.
4. Read the new text with `get_listing`, the MakeBox `id` and `live: false`. Read the text now from Etsy, once for the group, with `etsy_get_listings_by_listing_ids`. Show both for each listing. Check the new text with the [writing rules](../../references/writing-rules.md): new facts that the seller never gave must go.
5. Nothing is on Etsy yet. Ask which listings to send. Send each approved one as in [sending approved text](../../references/save-to-etsy.md). That sends only the text you showed.

Do not use `push_bulk_seo_job` or `push_listing_to_etsy` here. They send the whole saved copy, which can put older details and stock numbers back on Etsy.

A text the seller did not approve stays in the MakeBox copy, and a later send from MakeBox would carry it to Etsy. Offer to put the old text back with `update_listing` and `publish: false`.

## Texts you wrote here

Follow [sending approved text](../../references/save-to-etsy.md), one listing at a time, after a yes that names the listings.

## Answer

A table: listing, title now and after, tags changed, status. "Sent" only for listings you read back. Do not promise a place in search.

Not signed in: work through pasted listings, up to five in one answer.
