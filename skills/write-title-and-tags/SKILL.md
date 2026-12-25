---
name: write-title-and-tags
description: Write or improve an Etsy listing title and its 13 tags, using MakeBox keyword data when signed in and showing the source of each keyword. Use when a seller asks for a better title, new tags, keywords for one listing, or to optimize a listing for Etsy search.
---

# Write the title and 13 tags

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and changes on Etsy are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Facts first

Take the item, material, size, style, use and who it is for from the listing, the seller or their photo. Follow the [writing rules](../../references/writing-rules.md). If a fact is missing, write without it and ask at the end. Do not stop the work to ask.

## Find the keywords

Signed in:

1. `list_my_keywords` with a short query, once. The seller's own list comes first when it fits the item.
2. `search_keywords` for one or two phrases that name the item.
3. `check_keywords` once, with up to 40 candidates.

That is enough for one listing. Choose by fit to the item first, then by searches and competition. Drop a popular phrase that describes a different item.

Not signed in: choose phrases by meaning and say they are not measured. Never write a number you did not receive.

## Write

- One recommended title. The item comes first, then the facts that set it apart. Offer a second title only if it aims at a really different buyer.
- 13 tags. Cover different ways to look for this item: what it is, material, style, use, person, occasion if it is true. The main phrase from the title is also a tag.
- Count every tag with spaces. Replace a tag over 20 characters with a natural shorter phrase, not a cut word.
- Fewer than 13 honest tags is fine when facts are missing. Say which fact would give more.

## Answer

1. The title, then the tags on one line separated by commas, ready to paste.
2. A short table: tag, searches, competing listings, source (MakeBox estimate, seller's list or not measured). Leave the cell empty when there is no figure.
3. One or two sentences on what changed and what was removed on purpose.
4. Questions about missing facts, at most three.

Then show the result in [the window](../../references/window.md) if this app can.

If signed in and the listing is on Etsy, ask whether to send exactly this title and these tags, then follow [sending approved text](../../references/save-to-etsy.md). Do not call `optimize_listing` or bulk SEO: you write the text here, and those tools use the seller's MakeBox AI allowance. Use them only if the seller asks for them by name: say first that they use the allowance, treat the result as a draft, and send it only through the approval steps above.
