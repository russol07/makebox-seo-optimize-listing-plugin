# Sending approved text to Etsy

1. Use the Etsy listing ID, not the MakeBox `id`. Show the shop, the listing and the exact new text next to the current text. Ask for a clear yes. "Make it better" is a request for a draft, not a yes.
2. Send only the approved fields, once, with `etsy_update_listing`. Follow its live schema and set `confirm` only after the yes. Tags go as the full list, because Etsy replaces the whole set.
3. MakeBox refuses if the listing is not in the connected shop. Tell the seller and stop.
4. Read the listing back once. Say it is saved only when the text matches.
5. If the result is unclear, say so and read again. Do not send a second time by yourself.

Never change price, stock, photos, delivery or listing state here. Category and attributes change only through [category and attributes](../skills/category-and-attributes/SKILL.md). Never publish a draft here.
