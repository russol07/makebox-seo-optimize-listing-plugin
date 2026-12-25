---
name: category-and-attributes
description: Check whether an Etsy listing is in the right category and fill in its attributes such as colour, occasion or size. Use when a seller asks about categories, attributes, item details, or why a listing is missing from Etsy filters.
---

# Category and attributes

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and changes on Etsy are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

1. The listing once with `etsy_get_listing`: title, description, `taxonomy_id`, `shop_id`.
2. `search_categories` once with the words for the item. It returns full paths with an ID.
3. For the category that fits: `etsy_get_properties_by_taxonomy_id` with `supports_attributes: true`. It shows which attributes there are and which values Etsy accepts.
4. `etsy_get_listing_properties` for what is filled in now.

## Decide

**Category:** the most exact path that names the item. Not the one with the most listings. If the one now is right, say so and leave it.

**Attributes:** only facts the seller gave, the listing states, or a photo plainly shows. Occasion or holiday only if the item is made for it. Several values fit: ask. An empty attribute is better than a wrong one. Buyers can filter by attributes; do not promise a place in search for filling them.

## Answer

A table: field, now, suggested, why. The suggested values must be spelled as Etsy lists them. Mark facts you need from the seller.

## Change

A new category can drop attributes and options that do not exist there. If the listing has options such as sizes, say that and suggest changing the category in the Etsy editor instead.

Show the exact values, say that buyers see them at once on an active listing, and ask for a clear yes. Then, with the Etsy listing ID:

- Category: `etsy_update_listing` once with only `taxonomy_id` in the body.
- Each attribute: `etsy_update_listing_property` once, with `property_id`, and in the body `value_ids` and `values` from step 3. Change the category first and read the attributes of the new category.

Read back once with `etsy_get_listing_properties`. Report only what the read shows. Unclear result: read, do not send again.

Not signed in: suggest the category in words and list the attributes to look for in the Etsy editor. Say that the exact path is not checked.
