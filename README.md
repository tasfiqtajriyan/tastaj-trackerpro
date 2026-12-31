# TasTaj Planner — January Design Planner (v2)

A premium single-page productivity app for the January 2027 design plan,
evolved from the original single-file planner. No backend, no build step:
open `january-design-planner.html` in a browser.

## Run

Open `january-design-planner.html` (file:// works). Data lives in the
browser's localStorage under `tastaj-v2`; the legacy key `tastaj-jan27`
from the original planner is migrated once and never modified or deleted.

## Structure

- `january-design-planner.html` — shell, SVG icon sprite, sidebar/topbar
- `assets/base.css`, `dashboard.css`, `tasks.css`, `calendar-settings.css`, `overlays.css`, `responsive.css`, `yearly.css`
- `assets/core.js` — state, dates, migration, sanitising, stats, 2027 events, subject catalog, working-day rules
- `assets/ui.js` — toasts, focus-trapped modals, menus, search-everything palette
- `assets/views.js`, `views-tasks.js`, `views-pages.js` — pages & dashboard, calendar (month/week/day/year)
- `assets/views-insights.js` — Notice Board, Statistics, Archive, Notification centre, Printable Planner
- `assets/views-library.js` — Design Subject Library
- `assets/editor.js` — task editor (weekend/workload warnings, templates), quick add, focus picker, shortcuts dialog
- `assets/actions.js` — task operations, bulk actions, calendar navigation, yearly plan generator
- `assets/data.js` — theme, settings, key dates, tags, projects, trash, backup/import/reset, print, notification settings
- `assets/focus.js` — focus mode timer (seconds logged per day)

Routes: `#/overview` `#/tasks` `#/inbox` `#/today` `#/upcoming` `#/important`
`#/completed` `#/calendar` `#/notices` `#/library` `#/projects` `#/project/:id`
`#/stats` `#/print` `#/archive` `#/notifications` `#/settings`.
Working week is Sunday–Thursday; Fri/Sat are holidays and generated plan
tasks shift to the nearest working day (manual dates always allowed).

## Tests (Chrome via CDP, PowerShell)

```
powershell -NoProfile -ExecutionPolicy Bypass -File tests\e2e.ps1            # 29 suites in-page
powershell -NoProfile -ExecutionPolicy Bypass -File tests\e2e.ps1 -Only dashboard,calendar,yearCal,library
powershell -NoProfile -ExecutionPolicy Bypass -File tests\scenarios.ps1      # reload/profile/migration/download/responsive
powershell -NoProfile -ExecutionPolicy Bypass -File tests\shots-final.ps1    # component screenshots
powershell -NoProfile -ExecutionPolicy Bypass -File tests\shots-yearly.ps1   # yearly-system screenshots
```

Screenshots land in `tests/screens/`. Known limitations: the focus timer
does not survive a page reload mid-session (already-logged seconds do),
cross-tab sync was verified with synthetic storage events plus the
deferred-while-modal path, and automated coverage is Chrome-only.
