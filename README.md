# StudySprint — Smart Study Planner (IAIB 2026)

A mobile-first, browser-based personal study tracker that turns daily study logs into visual progress insights, confidence tracking, and smart revision alerts—with zero login or backend required.

## Live Demo
- **Live App Link:** https://paulsumi367-star.github.io/studysprint-planner/

## Features Implemented
- **F1 — Add Study Session with Validation:** Log Date, Subject, Topic, Minutes Studied, and Confidence (1–5) with validation against empty fields, future dates, and non-positive numbers.
- **F2 — Persistent Saved History:** Displays records newest-first and persists automatically in `localStorage` across page reloads.
- **F3 — Edit & Delete:** Update or remove any log entry with instant recalculation of stats, charts, progress bars, and alerts.
- **F4 — Filter & Search:** Filter logs by Subject, Date Range (`From` / `To`), or keyword search.
- **F5 — Weekly Goal & Dashboard:** Set a weekly study-hours target, track total hours studied in the last 7 days, view a subject-wise bar chart, and identify the weakest subject by lowest confidence.
- **F6 — Smart Date & Goal Alerts:** Dynamic alerts detecting subjects neglected for 3+ days and calculating remaining weekly target hours.
- **Bonus Features:** Built-in Pomodoro Focus Timer, Exam Countdown widget, and rule-based AI Study Coach recommendations.

## Tools, Libraries & AI Used
- **Core Stack:** HTML5, CSS3, Vanilla JavaScript (`localStorage` API)
- **Charting Library:** Chart.js (via jsDelivr CDN)
- **Hosting & Version Control:** GitHub & GitHub Pages
- **AI Assistance:** Google Gemini (used for UI structure, validation logic, and documentation drafting)
