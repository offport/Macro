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
- Import from file: a file with `foods`, `days` and a `log` object is a backup and
  replaces everything. Any other file is read as a plan (`takePlan()`): it replaces foods,
  day plans, targets and week and **keeps the intake log**.
- **Set up with an AI chat** (Data tab). `aiPrompt()` is the prompt the user copies. The
  answer goes through `pull()` (finds the last JSON in the text that has the right shape;
  `JSON.parse` first, then `lax()`, a forgiving reader), `asPlan()` (accepts wrappers),
  `readPlan()` (other key names and shapes, ids made or made unique, meal items resolved
  by id or by food name, extra meals folded into three, targets and week in several
  spellings) and `normalize()`. `takePlan()` applies it and returns the message, which
  gives each day's calories against the target and names what needs a look.
  - The example in the prompt (`AIEX_TX`) uses "Food one" and "Food two" with made-up
    numbers, to keep the no-food-data rule. It is refused on import, so pasting the prompt
    back does nothing.
  - `lax()` and `pull()` are the same code as in `offport/Train`. Fix a fault in both.
  - `takePlan()` warns when a day type is more than 5 % off the calorie target or 15 g off
    the protein target, and quotes a sentence for the AI with all four totals and targets.
    A message that quotes such a sentence (`send the AI this: “...”`, `Ask the AI: “...”`)
    gets a button that copies it (`forAi()`, `msgHtml()`, action `aifix`).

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
- Published 2026-12-26: https://github.com/offport/Macro, live at
  https://offport.github.io/Macro/. A push to `main` is live within a minute or two.
- Tests are kept outside the repo, in the owner's scratch area (`BotPlayground\Macro\tests`):
  `ai.py <repo> [prompt-out.txt]` covers the AI set-up and the features that change
  touched, with placeholder foods only. `BotPlayground\Train\tests\webkit_ai.py` covers
  both apps in WebKit with an iPhone 13 profile.
- **AI set-up added 2026-12-27: `ai.py` 79/79, `webkit_ai.py` 24/24, no console or page
  errors.**
- The prompt was run as a chat 8 times with the scripts in `BotPlayground\Train\ai`
  (`selfplay.py`, `import_check.py`, `repair.py`; transcripts in `runs*`): a small local
  model (Qwen, 3 billion active parameters) turn by turn with a second chat as the user,
  and Claude Haiku and Sonnet writing both sides. Personas: fat loss from scratch, a
  coach's targets for a vegetarian with an allergy, and a beginner who answers yes to the
  eating-disorder question (the assistant planned at maintenance and pointed to a doctor).
  All 8 answers were strict JSON and imported with no error.
- What the runs showed about the numbers: the three plans by Haiku and Sonnet came within
  3 % of the calorie target and 10 g of the protein target. The small model's five plans
  did not (2 % to 44 % off the calories) while saying that they did. That is why the
  import message counts the plan itself and quotes a sentence for the AI, and why the
  prompt now asks for a table per day type and gives a way to scale the amounts. Sent
  the app's sentence three times, the small model came to within about 5 % in two tries
  (from 11 % over to 3 % over; from 4 % under to 5 % over), not to 3 % on both day types.
- Not run: ChatGPT and Gemini themselves.

## To check next

- iPhone: Add to Home Screen shows the plate icon and the name "Macro". Needs the phone;
  everything testable on the PC has passed.
- Add screenshots to the README only with throwaway placeholder data.

## Writing an import file by hand

The owner plans to hand over a plan as text and get back a `macro-data-*.json` to import.
Two traps, both silent:

- A meal item `[foodId, qty]` whose `foodId` is not in `foods[]` is left out. An import
  through the Data tab now says so and names it (`readPlan()` also accepts the food's
  name in place of its id); `normalize()` alone, as used on load, still drops it silently.
  Generate the ids first, then reference them.
- **Import replaces foods, day plans, targets and week.** Only a file with a `log` object
  replaces the intake log as well. Tell them to export first if the browser already holds
  anything they want.

Check a generated file by loading it in a scratch copy and confirming the food count and
day totals match what was intended, before handing it over.

## Ideas not built

- Merge-on-import instead of replace
- More than two day types
- Log view: weekly averages vs targets
