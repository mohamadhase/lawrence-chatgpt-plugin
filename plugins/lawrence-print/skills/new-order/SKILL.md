---
name: new-order
description: Place an order for a client who asked outside the website (WhatsApp, Instagram, Facebook, phone, walk-in) — pick the product and template, put the client's text and photos in the design, preview, add to the cart and place it. Use for «اعمل طلب لزبون», «زبون بدّه مج عليه اسم», "make an order for a client".
---

# Order for a client

Call `get_workflow` with `staff_order` (or `free_design`) and follow it. In short:

1. Ask only what is missing: the product, the client's text and photos, the quantity and options, pickup (which branch) or delivery (zone and address), the channel (whatsapp, instagram, facebook, phone, walk_in, other), and the client's name and phone if they gave them (both optional; no phone means no tracking link).
2. Product: `list_products`. Design: `list_templates` with the product's slug — show the user the product's templates in one picture (`template_sheet`) and let them pick by number, or start blank.
3. `start_design` (product, template, and `fill` with the client's name, year and photo for the template's slots, `preview: true`) → designId and the picture. `get_design` shows its layers; `edit_design` puts the client's words and photos in as **separate layers** (text layers in a shop font; photos via `upload_image` purpose `template_photo`, then the `photo` op). Never flatten the design into one picture.
4. `edit_design` with `preview: true` (or `preview_design`) and show the picture. Fix and preview again if the user asks (a few rounds at most).
5. `add_to_order_draft` (designId, quantity, options). More items: repeat from step 2. `get_order_draft` shows the cart.
6. **Confirm the summary with the user** (items, total, pickup/delivery, contact), then `place_order`.
7. Show the links from the answer: the order in the admin, the WhatsApp message text, the tracking link. Never give an editor/design link (it only opens in this session).

## Nothing in the catalog fits: «تصميم حر» (free design)

When the client wants something no product covers (a poster, a menu, a card of any size, several pages):

1. Ask the size of each page (cm), how many pages, what to print it on (the item name, e.g. «بوستر A3 كانفس»), and the price the staff member agreed with the client.
2. `start_design` with product `free-design` (no template), then `set_design_pages` with the pages (`widthMm`, `heightMm` each; A4 = 210 × 297, A3 = 297 × 420, A3+ = 329 × 483).
3. Design every page as separate layers with `edit_design`, as above; `preview: true` or `preview_design` shows all pages.
4. `add_to_order_draft` with `selections`: `item_name`, `unit_price` in agorot (45 ₪ = 4500) and an optional `item_note` for the print team. It is refused without name and price.
5. Confirm and `place_order` as usual.

Prices come from the shop; never invent or change a price while placing an order. The only exception is the free design, whose price the staff member tells you.
