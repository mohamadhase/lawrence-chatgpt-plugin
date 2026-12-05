---
name: edit-order-design
description: Fix the design of an order that is already placed — a wrong name or date, a different photo, a colour — and undo an edit. Staff only. Use for «غلط بالاسم على طلب LW-1234», «بدّل الصورة بالطلب», "fix the text on an order".
---

# Fix an order's design

Call `get_workflow` with `edit_order_design` and follow it. In short:

1. `get_order` → the line. Then GET `/api/admin/orders/{id}/lines/{lineId}/design` (with `admin_request`) to see the revisions. If the order is done or cancelled, stop and say so.
2. POST `.../design/edit` → a working copy (designId). Use the same session for every step.
3. `get_design` (an outline: one line per layer with its id), then `edit_design` with small changes to only what the user asked (an `update` of the text layer, or a `photo` op after `upload_image` purpose `template_photo`); `preview: true` shows the picture.
4. POST `.../design/save` with the designId. New pictures and print files are ready in a minute or two — check `get_order` again and show the new picture.
5. Undo: POST `.../design/restore` with the revisionId of an older revision.

Tell the user exactly what changed (before → after). Keep every other layer as it was.
