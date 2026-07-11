# EngDaily — Daily Engineering Quiz

A daily review app for engineers. Pick your specialty, answer a 10-question
multiple-choice quiz every day, and let the app track the concepts you miss
until you master them.

**Zero dependencies. One file. Works offline.** Just open `index.html` in any
modern browser — all progress is stored locally in your browser
(`localStorage`), nothing ever leaves your machine.

## Features

- **7 specialties**, each with its own question bank and categories:
  Software, Mechanical, Electrical, Civil, Chemical, Industrial, and
  Aerospace engineering — 352 questions total, every one with an explanation.
- **Daily quiz** — 10 questions per day, deterministically mixed from the
  date, blended with your weak spots.
- **Mistake tracking** — every wrong answer is recorded per concept. Missed
  concepts resurface in the daily mix and only clear once you've answered
  them correctly more times than you've missed them.
- **Practice mode** — drill only your open mistakes, without affecting the
  daily streak.
- **Dashboard** — streak, all-time accuracy, per-category accuracy bars, and
  a weakest-topic callout.
- **Per-specialty profiles** — switch specialty anytime; streaks, stats and
  mistakes are kept separately for each.
- Keyboard shortcuts: **1–4** to answer, **Enter** for the next question.

## Running

Open `index.html` in a browser. That's it.

To serve it over HTTP instead (optional):

```
python -m http.server 8123
# then open http://localhost:8123
```

## Adding questions

Question banks live in the `BANKS` object near the top of the `<script>`
section in `index.html`. Each question is:

```js
{ id: "unique-id", cat: "Category Name",
  q: "The question?",
  opts: ["A", "B", "C", "D"], a: 1,   // a = index of the correct option
  exp: "Why the answer is correct." }
```

Add entries to an existing bank (new categories appear automatically), or add
a whole new specialty by extending both `SPECIALTIES` and `BANKS`.

## License

[MIT](LICENSE)
