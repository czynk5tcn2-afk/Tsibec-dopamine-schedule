# Dopamine Schedule & Quiz (English Edition)

A static, zero-backend semester timetable and interactive medical/CS quiz studio built with pure HTML/CSS/JS, PWA offline caching, and `.ics` calendar export.

![Timetable with the live class indicator, and the Study Studio home page (sample data)](docs/screenshot.png)

**Live demo:** [schedule.tsibec.com](https://schedule.tsibec.com/) runs the Chinese edition with sample classes, exams and questions. Tap **点我** at the top right to start the WebGL experiment mode. This repository is the English edition of the same app; run it locally with the command below.

中文：课程表＋间隔复习刷题，纯静态、能离线、能导出到手机日历。上面是中文版在线演示，数据全是虚构的。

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
