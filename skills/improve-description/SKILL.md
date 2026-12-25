---
name: improve-description
description: Rewrite an Etsy listing description so buyers and Etsy search understand it, keeping every size, material, care, licence and delivery detail. Use when a seller asks to improve, rewrite, shorten or structure a product description for Etsy.
---

# Improve the description

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and changes on Etsy are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Keep the facts

Before writing, list for yourself every fact in the current text: contents and count, size, material, options, how to order, care, licence, delivery and returns. All of them must be in the new text unless the seller asks to remove one. Keep a measurement or format as the seller wrote it when its meaning is unclear. Follow the [writing rules](../../references/writing-rules.md).

If signed in and the seller gives an Etsy listing, read it once with `etsy_get_listing`. If its text was already read in this conversation, use that.

## Write

1. The first sentence says what the item is, in the words of the main search phrase, and reads like normal speech.
2. Then what makes it useful or different, from the facts.
3. Then short sections with plain headings: details, how to order, care, delivery. Skip a section that has no facts.
4. Plain text only. Etsy does not show Markdown, so use no asterisks or hash signs. Use line breaks and simple capitals or dashes for lists.

Use the main phrase once or twice where it fits. Do not repeat keywords in a row and do not paste the tag list. Keep the seller's voice. Write in the language of the listing.

For a digital item say clearly that nothing is shipped, what files the buyer gets and how to use them, when those facts are known.

## Answer

1. The full new description, ready to paste, in one block.
2. "Kept": one line that names the facts carried over.
3. "To confirm": facts that are missing or disagree, at most five. They stay out of the description.

Then ask whether to send exactly this text to the listing, if signed in, and follow [sending approved text](../../references/save-to-etsy.md). If the title or tags no longer match the new text, say so and offer to update them.
