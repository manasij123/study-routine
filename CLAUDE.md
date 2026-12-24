# Notes for Claude

Read `README.md` first for what the app does and how time is divided.

The user writes in Bengali, often in Latin letters. Reply in the same way, briefly.

## Where it runs

- The live copy is a Claude artifact: https://claude.ai/artifact/Dy7egUscEpzfi1SCWeHus7 (private to its owner).
- Pushing to this repo does **not** update the artifact. After a change, the artifact has to be updated separately with the new `index.html`.
- The artifact declares `db: {}` and `sample: {images: true, webSearch: true}`.

## Code layout (`index.html`, one script at the end)

- `S`: known subjects. The key is the Bengali name and is also the saved id, so do not rename keys. Values: English name, amount per hour, unit, topics. `"bn|en"` holds both languages.
- `P`: preset exams with approximate marks.
- `weights(d)` and `plan(d)`: the scheduler. It plans a whole week from Monday, so results are the same each time it is drawn.
- `V`: the four views; `today` is the calendar with the picked day (`V.sel`, empty means today) under it, built from `calendar()` and `row()`. `act`: button actions, matched by `data-a`.
- `tick()`: runs each second and finishes a timer that has reached the slot length. `studied()`, `hours()`, `streak()`: the Progress numbers.
- `gExam()`, `gSlot()`: Google Calendar event links. No API or sign-in, so nothing is synced.
- `ask()`: the AI flow. `readPdf()`: PDF text through pdf.js, with page images for scanned files.
- `L(bn, en)`: every visible string goes through this. Add both languages.

## Saved data

- `exams/{id}`: `name`, `nen` (English name), `date` (YYYY-MM-DD or empty), `pr` (1 to 3), `note`, `subs` [{`n`, `m`, `en?`, `tb?`, `te?`}], `links` [{`t`, `u`, `ok`}], `sum`, `sume`, `off`
- `days/{YYYY-MM-DD}`: `items` {slotId: {`sub`, `txt`, `te`, `done`, `own`, `sec?`, `run?`, `min?`}}. `sec`: seconds timed before the current run, `run`: start time in ms, only while running, `min`: slot length in minutes. Items saved before the timer have none of the three
- `mocks/{id}`: `exam` (exam id or empty), `name`, `nen`, `date`, `got` (can be a decimal or negative), `total`, `note`
- `config/main`: `slots` [{`id`, `s`, `e`, `k` (study, rev, mock), `d` (weekdays, 0 is Sunday)}]
- `localStorage`: `routine` (copy of the above), `routine-lang`, `routine-cal` (`month` or `week`)

Keep these fields working for data that is already saved.

## Rules

- Escape AI and saved text with `esc()` before it goes into HTML. Links must pass `okUrl()`.
- Do not commit personal data: admit cards, roll numbers, application forms or API keys.
- Dates are local dates. Do not use `toISOString()`.
- Check at 390px wide, in light and dark, in both languages.

## Not done yet

- The AI search was tested with sample answers only, not with a live search.
- Preset marks are approximate and need checking against each notice.
- No reminders of its own (Google Calendar links cover that), so the timer makes no sound when it ends.
