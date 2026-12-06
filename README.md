# Dopamine Schedule & Quiz (English Edition)

A static, zero-backend semester timetable and interactive medical/CS quiz studio built with pure HTML/CSS/JS, PWA offline caching, and `.ics` calendar export.

## Features

- **Timetable (`index.html`)**: Week-grid & agenda views, live "happening now" indicator, exam countdowns, and one-click `.ics` calendar subscription (`calendar.ics`).
- **Quiz Studio (`study.html`)**: Multiple-choice, short-answer, flashcards, spaced-repetition review queue, and interactive knowledge graph (`study-data/`).
- **Zero-backend PWA**: Works completely offline after first load (`sw.js`, `pwa-v4.js`).

## Local Preview

```bash
python3 -m http.server 8080 --directory site
```

## License

MIT License (see `LICENSE`).
