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

## Intake log

The **Log** tab keeps one row per date: kcal, protein, carbs and fat. Type the numbers, or
fill them from a day type's totals, then *Add to this day* or *Replace this day*. Only the
daily totals are kept, never the items. **Export log (CSV)** downloads
`macro-log-YYYY-MM-DD.csv` (`date,kcal,protein_g,carbs_g,fat_g`); *Copy as text* puts the
same text on the clipboard. The log is also part of the full export below, under `log`.

## Import / export

**Data → Export to file** downloads `macro-data-YYYY-MM-DD.json`. **Import from file** reads
the same format on another browser or device and replaces what is there. The file is plain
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
