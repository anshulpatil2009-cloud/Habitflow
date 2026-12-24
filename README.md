# HabitFlow

A mobile-first, installable habit-tracking PWA. Built with vanilla HTML/CSS/JavaScript; no framework or paid service required.

## Run locally

A service worker requires HTTP(S), so serve this folder rather than opening `index.html` directly:

```bash
python -m http.server 8000
```

Then open http://localhost:8000. For installation on a phone, deploy the folder to any static HTTPS host (for example GitHub Pages) and open the deployed URL in Chrome. Choose **Install app** or **Add to Home screen**.

## Features

- Year selector and year-at-a-glance monthly cards
- Daily habit checklist with streaks and completion ring
- Habit categories, colors, daily / weekday / weekly schedules
- Month-by-month daily grid; tap a date to check it off
- Monthly goals with editable targets and progress controls
- Monthly completion chart and per-habit consistency analytics
- Local autosave using browser localStorage
- JSON export/import backup and offline shell caching
- Responsive layout for mobile and desktop

## Data and privacy

All habit data stays in the browser's localStorage. There is no account, server sync, telemetry, or cloud backup. Clearing browser storage or using a different browser/device will not carry your data over. Export backups regularly.

## Notes

- The year defaults to the current year. Use the year selector to review or track another year.
- Future days are disabled. Past check-ins remain editable.
- Weekly target is stored as a habit setting; the current interface tracks daily check-ins and reports their consistency.
