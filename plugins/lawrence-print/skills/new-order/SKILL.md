---
name: new-order
description: Place an order for a client who asked outside the website (WhatsApp, Instagram, Facebook, phone, walk-in) — pick the product and template, put the client's text and photos in the design, preview, add to the cart and place it. Use for «اعمل طلب لزبون», «زبون بدّه مج عليه اسم», "make an order for a client".
---

# Order for a client

Follow the server's «Placing an order for a client» steps. In short:

1. Ask only what is missing: the product, the client's text and photos, the quantity and options, pickup (which branch) or delivery (zone and address), the channel (whatsapp, instagram, facebook, phone, walk_in, other), and the client's name and phone if they gave them (both optional; no phone means no tracking link).
2. Product: `list_products`. Design: `list_templates` with the product's slug — show the user 3–5 fitting templates with their pictures (`get_image`) and let them pick, or start blank.
3. `start_design` (product, template) → designId. Put the client's words and photos in as **separate layers** (text layers in a shop font; photos as image layers via `upload_image` purpose `template_photo`). Never flatten the design into one picture.
4. `preview_design` and show the picture. Fix and preview again if the user asks (a few rounds at most).
5. `add_to_order_draft` (designId, quantity, options). More items: repeat from step 2. `get_order_draft` shows the cart.
6. **Confirm the summary with the user** (items, total, pickup/delivery, contact), then `place_order`.
7. Show the links from the answer: the order in the admin, the WhatsApp message text, the tracking link. Never give an editor/design link (it only opens in this session).

Prices come from the shop; never invent or change a price while placing an order.
