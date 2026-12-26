# SQL for beginners

An installable web app to learn SQL: 15 short lessons and 32 exercises checked automatically. Queries run on a real SQLite database inside the browser, and the app works offline after the first visit.

## Open the app

https://bvie2971-ship-it.github.io/sql-for-beginners/

## Run it on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly also works, but without installation or offline mode.

## Files

- `index.html`: the lessons, exercises, design and code
- `sw.js`: offline mode (change the version number after each update)
- `manifest.webmanifest` and `icons/`: name and icon of the installed app
- `lib/sql-asm.js`: [sql.js](https://github.com/sql-js/sql.js) 1.10.3, SQLite for the browser (its licence is in `lib/sql.js-LICENSE`)

## Lessons

Tables, SELECT, WHERE, AND/OR/LIKE, ORDER BY, DISTINCT and NULL, COUNT/SUM/AVG, GROUP BY, HAVING, JOIN, LEFT JOIN, CASE and dates, subqueries and WITH, changing data, final project.

The shop, its customers and its orders are invented.
