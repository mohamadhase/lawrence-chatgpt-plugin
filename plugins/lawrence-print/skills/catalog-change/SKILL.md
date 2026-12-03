---
name: catalog-change
description: Change the shop's products — a price, an option, a product's photo, hide or show a product — through a draft that is checked and then published. Use for «غيّر سعر المج», «حط صورة جديدة للمنتج», «خبّي المنتج», "change a price".
---

# Catalog changes

1. `list_products`, then `get_product` for the one the user means. Show the current value before changing anything.
2. **Prices and business facts come from the owner.** Ask for the exact new value; never guess. Catalog prices are in agorot (1 ₪ = 100 agorot): 25 ₪ → 2500.
3. Change through a draft: POST `/api/admin/catalog/products/{id}/draft`, edit the documents, PUT `/api/admin/catalog/versions/{versionId}` with `ifMatch`, validate, then publish only after the user confirms. Find each exact endpoint and body with `list_admin_endpoints` (filter "catalog").
4. Product photo: `upload_image` purpose `product_cover` with the product id; look at it with `get_image`.
5. Show / hide: the product's `active` endpoint (with `ifMatch`).

After a change, show the product's links (admin and the shop page) and say what changed (before → after).
