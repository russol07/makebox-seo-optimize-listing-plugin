---
name: check-listing-seo
description: Check the SEO of one Etsy listing and say what to fix first and why, without rewriting it. Use when a seller asks to check, audit, score or review a listing, asks why it is not found, or pastes a listing and asks what is wrong. For several listings it finds which one to start with.
---

# Check listing SEO

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and changes on Etsy are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Get the listing

- Pasted text: use it as it is.
- An Etsy listing ID or link, signed in: read it once with `etsy_get_listing`. If the seller wants photos or alt text checked, ask for them in the same read with `includes: ["Images"]`.
- "My listings": use `list_listings` with `live: false` and `limit: 100`. Say it is the copy saved in MakeBox and how many listings you looked at. It has titles and tags but no descriptions, so judge only those and name up to three to start with. Then ask which one to check. Use its `etsy_listing_id`, not `id`, in the next call.

## Check

Use the [writing rules](../../references/writing-rules.md). Look at:

1. **Title:** is the item named first, are the main facts there, is anything repeated or against a limit.
2. **Tags:** how many of 13 are used, which are one word, repeated, too long or not about this item.
3. **Match:** do the title, tags and description talk about the same item, in words a buyer would type.
4. **Description:** does the first sentence say what it is; are size, material, contents, care and delivery there.
5. **Attributes and alt text:** only when you can see them. Not seen means "not checked", not "missing".
6. **Risk:** other brands, unproved claims, facts that disagree.

If signed in, check up to 40 of the seller's own phrases in one `check_keywords` call. A phrase with no data is "not measured", not "bad".

## Answer

Start with one sentence: the single most useful fix. Then a table with at most seven rows, most useful first:

| Fix | What is there now | Why it matters |

Quote the exact words or count you mean. Then list what is already good in one line, and what you could not check in one line.

Do not invent a score. If a tool returns a MakeBox score, call it a MakeBox content check, not an Etsy rank. `photo_score` rates the main photo, not SEO.

Do not rewrite the listing here. End by offering one next step: a new title and tags, or a new description, whichever is the first fix. If the seller already asked for the rewrite too, continue with that skill in the same answer.
