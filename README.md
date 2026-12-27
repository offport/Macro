# Macro

**Live → https://offport.github.io/Macro/**

A single-page, static meal planner. Two day types, three meals each. You build your own
food list with macros, set portions with − / +, and the page totals calories, protein,
carbs and fat against your daily targets. A Week tab assigns a day type to each weekday
and adds up the groceries.

## Privacy model

The page is static: no backend, no account, no sign-in. This repository holds only the
app. It ships **no food data** - the app starts empty. Everything you enter (foods, meals,
targets, week, intake log) is saved in your browser's localStorage under `macro-data-v1` and never
leaves it.

## Set up with an AI chat

**Data → Set up with an AI chat** has a prompt to copy into Claude, ChatGPT, Gemini or
another AI chat. The AI starts by asking which of three people you are: you already have
a meal plan or exact targets, you know your goal and have counted calories before, or
you are new and want to be guided. It then asks the questions for that path, a few at a
time: your goal, your body measurements and activity, a short health check, how you eat,
what you like and refuse, and how you cook. It works out the targets, shows both day
menus with their totals, makes your changes and ends with one block of JSON. Paste that
block, or the whole answer, into the box on the same tab and tap **Import**. It replaces
your foods, both day plans, your targets and your week, and keeps the intake log.

What you type into the AI chat goes to that service, not to this app.

An AI chat does not always keep to a format, so the import is forgiving:

- It finds the JSON inside the chat text around it, and takes the last block if there
  are several.
- It reads typographic quotes, single quotes, comments, trailing commas and other key
  names and shapes (`name`, `unit`, `calories`, a meal item written with the food's name).
- Snacks beyond the three meals are put into the meal before them.
- The app adds the plan up itself. The message after the import gives each day type's
  calories against the target. If a day is more than 5 % off the calories or 15 g off the
  protein, the message says by how much and gives a sentence to send back to the AI, so
  that it corrects the plan; a button copies that sentence. An AI can get this arithmetic
  wrong, a small model more often than a large one; the app does not.
- The message also names a meal item whose food is missing, and a food whose calories
  cannot come from its protein, carbs and fat.
- A cut-off answer, an answer shortened with "...", and the prompt's own example are
  refused. The message says what to send back to the AI, and a button copies that
  sentence.

The questions follow what a dietitian's intake covers (a recall of a usual day, food
preferences and restrictions, activity) and the topics of the SCOFF eating-disorder
screen. Targets use the Mifflin-St Jeor equation and the usual sports-nutrition ranges
for protein. All of it is an estimate and none of it is medical advice. The prompt tells
the AI to say so, to plan no weight loss for certain answers, and to send you to a doctor
or a registered dietitian.

The numbers an AI gives for a food are typical values. Compare packaged foods with their
labels and correct them in the Foods tab.

## Intake log

The **Log** tab keeps one row per date: kcal, protein, carbs and fat. Type the numbers, or
fill them from a day type's totals, then *Add to this day* or *Replace this day*. Only the
daily totals are kept, never the items. **Export log (CSV)** downloads
`macro-log-YYYY-MM-DD.csv` (`date,kcal,protein_g,carbs_g,fat_g`); *Copy as text* puts the
same text on the clipboard. The log is also part of the full export below, under `log`.

## Import / export

**Data → Export to file** downloads `macro-data-YYYY-MM-DD.json`. **Import from file** reads
the same format on another browser or device and replaces your foods, day plans, targets
and week. A file made by Export also replaces the intake log; any other file, such as a
saved AI answer or a plan written by hand without `log`, keeps it. The file is plain
JSON:

```json
{
  "v": 1,
  "foods": [{ "id": "f1", "n": "name", "d": "note", "u": "g", "per": 100, "st": 25, "m": [0, 0, 0, 0] }],
  "days": [{ "name": "Day A", "meals": [{ "t": "Breakfast", "n": "", "i": [["f1", 100]] }] }],
  "tg": [2000, 150, 200, 70],
  "week": [0, 1, 0, 1, 0, 1, 0],
  "log": { "2026-01-31": [2100, 155, 230, 62] }
}
```

`m` is `[kcal, protein, carbs, fat]` for `per` units of `u`; `st` is the − / + step; each
meal item is `[food id, quantity]`. `.gitignore` excludes `macro-data*.json` and `macro-log*.csv` so an export
dropped in this folder is not committed.

## Themes

Light by default; the button in the top-right corner switches to dark and the choice is
remembered in that browser.

## Running it

Open `index.html`, or serve the folder statically:

```bash
python -m http.server 8898
```
