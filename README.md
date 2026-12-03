# معرض لورنس · Lawrence Gifts & Printing — ChatGPT plugin

The staff of [Lawrence Gifts & Printing](https://web-production-22cb61b2.up.railway.app) (Nablus) use this plugin to run the shop from ChatGPT: orders, client orders from WhatsApp, fixing a design on an order, turning old designs into templates, and catalog changes.

**Staff only.** The plugin is public, but it holds no secrets. Every action needs a sign-in with a shop staff account and a press on «اسمح». Staff accounts are made by the owner; there is no public sign-up.

## What's inside

```
.agents/plugins/marketplace.json     the plugin list (for "add from GitHub")
plugins/lawrence-print/
  plugin.json                        name, description, icon
  mcp.json                           the shop's AI address (OAuth sign-in)
  .codex-plugin/plugin.json, .mcp.json   the same, in the layout the ChatGPT desktop app reads today
  skills/                            ready-made jobs: start, orders, new-order,
                                     edit-order-design, recreate-design, catalog-change
  assets/                            icon and logo
```

## Install

**ChatGPT desktop, from GitHub** (needs the Codex CLI):

```sh
codex plugin marketplace add mohamadhase/lawrence-chatgpt-plugin
```

Then open the ChatGPT desktop app → Plugins → install «معرض لورنس · Lawrence» (restart the app if it does not show). Update later with `codex plugin marketplace upgrade`.

**ChatGPT desktop, from a folder:** download this repo, then `codex plugin marketplace add ./lawrence-chatgpt-plugin` (the folder that holds `.agents/`), and install it from Plugins.

**Zip upload** (where your account offers plugin import): zip the `plugins/lawrence-print` folder itself, so `plugin.json` is at the top of the zip.

**Business workspace** (to give it to staff): Admin Console → Plugins → Add → Import marketplace → this repo URL, path empty, branch `main`. It syncs daily.

**Without the plugin** (web and phone): ChatGPT → Settings → Apps & connectors → add a custom connector with `https://web-production-22cb61b2.up.railway.app/api/mcp`, then sign in.

## First use

Ask «شو بتقدر تعمل؟». ChatGPT opens the shop's login page: sign in with your staff email and password, then press «اسمح». You can disconnect it any time in the shop admin: Settings → «ربط الذكاء الاصطناعي» → «فصل».

## Notes

- The shop address will change when the shop moves to its own domain; this repo is then updated and you reconnect once.
- The shop server sends its full working rules to ChatGPT on every session; the skills here are short starting points.
