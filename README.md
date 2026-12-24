# Study routine

A study planner for government job exams, in Bengali and English. Add the exams you are preparing for, and the app divides your daily study slots between their subjects.

The whole app is one file, `index.html`. There is no build step.

## What it does

- **Calendar**: a month (or one week) with today always highlighted. Tap any date, past or future, to see its routine below: the day's slots with subject, topic and target. Fill the bubble when a slot is done, or tap the text to change it. Each slot has a timer: start, pause, and the bubble fills itself when the slot's time is up.
- **Progress**: days studied in a row, hours per subject this week and last week, and mock test scores compared with the one before.
- **Exams**: name, date, priority, subjects with marks, notes, and links to past papers.
- **Times**: the study slots, the days each one runs, and its type (study, revision or mock test).
- **Fill with AI**: from an exam name, pasted notice, PDF or photo, it searches the web for the pattern, syllabus, date and past papers, then fills in the form for you to check.
- **Google Calendar**: a link on each upcoming exam and study time opens a filled-in event to save there; study times repeat. It is one way: later changes here do not reach Google Calendar.
- **Language**: one button switches between Bengali and English.

## How time is divided

- Each exam shares its weight between its subjects by marks. A subject in several exams adds up.
- Nearer exams weigh more: 60 for 3 days or fewer, 8 for 14, 4 for 45, 2 for 120, otherwise 1. This is multiplied by the priority (1 to 3).
- With 3 days or fewer left, only that exam is scheduled.
- Nothing is scheduled on the exam day, and past exams drop out.

## How progress is counted

- The timer keeps its start time, so it stays right when the phone is locked or the page is closed. It stops at the slot's length. Only one runs at a time.
- A timed slot counts its timed minutes. A bubble filled without the timer (or with under a minute timed) counts the whole slot.
- A day counts for the streak when at least one slot is done. Today does not break it, and exam days and weekdays without slots are passed over.

## Running it

Open `index.html` in a browser. What works depends on where it runs:

| | As a Claude artifact | Local file or GitHub Pages |
|---|---|---|
| Routine, exams, languages | Yes | Yes |
| Saved data | Artifact database, on all your devices | This browser only |
| Fill with AI | Yes, uses your Claude limits | No |

For AI outside Claude, the page would need a small server that holds an API key. Never put a key in `index.html`.
