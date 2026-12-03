---
name: recreate-design
description: Turn a photo or scan of an old print design (or a Photoshop file) into an editable shop template — same look, editable texts and photo slots, saved as a draft. Use for «حوّل هالتصميم لقالب», «اعمل قالب زي هاد», "recreate this design", a PSD file.
---

# Old design → template

Follow the server's «Recreating an old design as a template» steps (and «Importing a Photoshop file» for a .psd). In short:

1. Ask which product it is for if it is not clear. `get_design_guide` with the product: print areas in mm, fonts, colours, example templates.
2. Read the old design: list every text exactly (Arabic and English), pick the closest shop font by its look (or add a free one with `add_font`, giving its licence and page), note the colours and where each item sits.
3. Build it as layers: text layers for every word, library art from `list_elements`, generated art as separate transparent PNGs (no text in them), photo areas as photo slots with a sample photo (`upload_image` purpose `template_photo`).
4. `save_template` with `dryRun: true`, fix the issues it lists, then save for real.
5. `preview_template` and compare side by side with the old design; adjust a few rounds at most.
6. Leave it as a **draft**. Give the user the template's links. Publish only when they ask.
