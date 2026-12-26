# Macro - notes for Claude Code

Static meal planner. Sibling of `offport/KryptoniteProfile`: served files live on GitHub
(Pages), user data lives only in the browser. No backend, no account, no authentication.

## Hard rules

- **No food data in this repo.** No specific food items, macros, meal plans, targets or
  intake logs in any committed file, including examples, tests, screenshots and this file.
  The app ships empty. Use placeholders like `"n": "name"` in docs.
- The repo is **public**. Nothing personal goes in it.
- `.gitignore` excludes `macro-data*.json`, `macro-log*.csv`, `data/`, `*.local.json`.
  Keep it that way.
- Default theme is light (plain white). Dark is opt-in via the top-right button.
- One self-contained `index.html`: inline CSS and JS, no build step, no dependencies.

## Files

- `index.html` - the whole app
- `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` -
  white plate logo on a dark tile. `icon-180.png` is the iPhone home-screen icon
  (`apple-touch-icon`); iOS needs PNG, not SVG. Regenerate PNGs from `icon.svg` with the
  rounded corners removed (`rx` dropped) so iOS can apply its own mask.
- `README.md` - user-facing docs, including the export file format

## How the app works

- State `S` in localStorage key `macro-data-v1`; theme in `macro-theme`.
- Shape: `{v, foods[], days[2], tg[4], week[7], log{}}`
  - food: `{id, n, d, u, per, st, m:[kcal, protein, carbs, fat]}` - `m` is for `per` units
    of `u`; `st` is the +/- step
  - day: `{name, meals[3]}`; meal: `{t, n, i:[[foodId, qty], ...]}`
  - `tg`: daily targets `[kcal, P, C, F]`; `week`: 0/1 day-type index per weekday (Mon first)
  - `log`: `{"YYYY-MM-DD": [kcal, P, C, F]}` - daily totals only, never items
- `normalize(o)` validates and cleans anything loaded or imported. Any new state field
  must be added to both `blank()` and `normalize()` or it will be dropped on load.
- Tabs: two day types, Week (schedule + groceries), Log, Foods, Data.
- Rendering is full `innerHTML` re-render via `render()`; `commit()` = save + render.
  Events are delegated on `document` (click / change / submit) using `data-*` attributes.
  All user text goes through `esc()`.
- Export: full JSON (`macro-data-YYYY-MM-DD.json`) and log CSV
  (`macro-log-YYYY-MM-DD.csv`, header `date,kcal,protein_g,carbs_g,fat_g`).
  Import replaces everything.

## Status

- Built and logic-tested in Node with stubs (totals, log add/replace/delete, CSV, import
  validation).
- **Browser-tested 2026-12-26: 52/52 passed, no console or page errors.** Headless Chromium
  at 393x851 (narrow phone). Covered: first paint and empty state, six tabs with no label
  clipping and no sideways scroll, add/edit food, add to meal, +/- stepper including the
  clamp at zero, meal and day rename, target change, week day-type toggle and groceries,
  log fill/add/accumulate/replace and the empty-submit guard, JSON export, CSV export and
  header, reload persistence, theme toggle and persistence, two-tap erase and its reset on
  navigation, import round-trip, rejection of broken JSON and of wrong-shape JSON with data
  left intact, and that user text is escaped rather than executed.
- Still unverified: **real iOS** (Add to Home Screen icon and name) - needs the phone.
- Local folder has no git repo. To publish:

  ```
  git init -b main
  git add -A
  git commit -m "Macro"
  gh repo create offport/Macro --public --source . --push
  gh api -X POST repos/offport/Macro/pages -f "source[branch]=main" -f "source[path]=/"
  ```

  Live URL once Pages is on: https://offport.github.io/Macro/

## To check next

- iPhone: Add to Home Screen shows the plate icon and the name "Macro". Needs the phone;
  everything testable on the PC has passed.
- Publish (see the commands above) - not done, needs the owner's go-ahead.
- Add screenshots to the README only with throwaway placeholder data.

## Writing an import file by hand

The owner plans to hand over a plan as text and get back a `macro-data-*.json` to import.
Two traps, both silent:

- A meal item `[foodId, qty]` whose `foodId` is not in `foods[]` is **dropped by
  `normalize()` without any warning**. Generate the ids first, then reference them.
- **Import replaces everything.** Tell them to export first if the browser already holds
  anything they want.

Check a generated file by loading it in a scratch copy and confirming the food count and
day totals match what was intended, before handing it over.

## Ideas not built

- Merge-on-import instead of replace
- More than two day types
- Log view: weekly averages vs targets
