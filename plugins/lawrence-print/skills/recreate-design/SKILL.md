---
name: recreate-design
description: Turn a photo or scan of an old print design (or a Photoshop file) into an editable shop template — same look, editable texts and photo slots, saved as a draft. Use for «حوّل هالتصميم لقالب», «اعمل قالب زي هاد», "recreate this design", a PSD file.
---

# Old design → template

Call `get_workflow` with `recreate_template` (or `psd_import` for a .psd) and follow it. In short:

1. Ask which product it is for if it is not clear. `get_design_guide` with the product, once per product in a chat: print areas in mm, the document shape, fonts (`script` arabic or latin), colours, one example.
2. Read the old design: list every text exactly (Arabic and English), pick the closest shop font by its look (or add a free one with `add_font`, giving its licence and page), note the colours and where each item sits.
3. Build it as layers: text layers for every word, library art from `list_elements`, generated art as separate transparent PNGs (no text in them), photo areas as photo slots with a sample photo (`upload_image` purpose `template_photo`).
4. `save_template` once with the whole document and `preview: true` (no dry run: a document with errors is not saved and the answer lists the issues).
5. Compare every side with the old design. Fix with `edit_template` (small changes by layer id, `preview: true`), a few rounds at most; never send the whole document again for a small change.
6. Leave it as a **draft**. Give the user the template's links. Publish only when they ask.
