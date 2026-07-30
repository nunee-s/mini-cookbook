# Cookbook

A personal recipe app in **one HTML file**. Save recipes you find online — name, ingredients, method, times, servings, your own notes — and look them up in one place. Phone-first, with a big-type cooking mode.

No build step, no dependencies, no account, no server.

## Run it

Open `index.html` in a browser. That's it.

## Host it free on GitHub Pages

1. Create a public repo (e.g. `cookbook`) and push these files.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
3. A minute later it's live at `https://<your-username>.github.io/cookbook/`.
4. On your phone, open that URL and use "Add to Home Screen" so it behaves like an app.

## How your data is stored

Recipes live in your browser's `localStorage` under the key `cookbook.recipes.v1`, on the device you added them on. Nothing is uploaded anywhere.

That means: **export regularly.** Tap **Data → 1** to download a `recipes-YYYY-MM-DD.json` backup. Keep it in this repo (`recipes.json`) so your cookbook is versioned in git; **Data → 2** imports it back on any device, merging or replacing.

Clearing your browser data clears the recipes. The JSON file is the real archive.

## The data format

A plain JSON array. This is the whole schema — hand it to any tool, script, or assistant:

```json
[
  {
    "id": "r1a2b3c",
    "name": "Garlic Oil Pasta",
    "source": "https://example.com/recipe",
    "image": "data:image/jpeg;base64,…  (or an https:// URL, or \"\")",
    "servings": "2",
    "prep": "5 min",
    "cook": "15 min",
    "ingredients": ["200 g spaghetti", "4 cloves garlic, thinly sliced"],
    "steps": ["Boil the pasta…", "Warm the oil…"],
    "notes": "Low heat on the garlic is the whole trick.",
    "created": 1753900000000
  }
]
```

All fields are strings or arrays of strings — `ingredients` and `steps` are one entry per line/step. Only `id` and `name` are required; anything missing just doesn't render.

### About photos

A picked photo is shrunk to ~900px JPEG and embedded in the recipe as a data URL, so the JSON export stays self-contained. That makes files bigger — browser storage is usually ~5 MB total, so roughly 30–60 photos. If you plan to save hundreds of recipes with pictures, paste image **URLs** instead (stored as a link, a few bytes each).

## Adding a recipe you found online

Copy the recipe text from the page, paste the whole blob into the box at the top of **+ Add recipe**, and press **Split it up**. It looks for `Ingredients` / `Instructions` headings, bullets, numbered steps, and lines like `Serves 4` or `Prep: 10 min`, then fills the form. Fix anything it got wrong and save.

## Maintaining / migrating it

- Everything is in `index.html`: `<style>` at the top, then one `<script>` with clearly separated sections (storage, routing, list, detail, form, paste parser, cooking mode, import/export).
- Colors, fonts and radius are CSS variables in `:root` — change the look there. Note: this app intentionally does **not** use the Organic design system in `_ds/`; the look was specified separately (near-white, grotesk, one green accent) and lives entirely in those `:root` variables.
- To move to another platform (Notion, Airtable, a real database, a different app): export the JSON. It maps directly onto any table with those columns.
- To hand to an assistant: give it `index.html` plus the schema above and describe the change.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire app |
| `recipes.json` | Your exported recipes — the portable backup, versioned in git |
| `README.md` | This file |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

MIT licensed — do whatever you like with it.
