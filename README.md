# YovelApp: case study

A multi-module web platform for a religious community (Kehilat Yovel, Bogotá): event ticketing with a live seat map, a lending library, ministries with QR attendance, and a Torah reading roster. One Laravel application, one MongoDB database, running in production at `app.somosyovel.com`.

**This repository is a showcase.** The source code is private. What is here: what the system does, how it is built, the decisions behind it, and a few short code excerpts. Full read access to the code can be given on request for a hiring process or a commercial conversation.

Versión en español: [README.es.md](README.es.md)

![Library catalogue](screenshots/library-catalogue.png)

## My role

Lead developer (Jeisson Rincon, [@jalejor](https://github.com/jalejor)): architecture, backend, frontend, data model, deployment, QA and operations. About 445 of the 499 commits are mine; a second developer contributed to the first version.

## In numbers

| | |
|---|---|
| Timeline | February to November 2026 |
| Commits | 499 |
| Backend | 94,000 lines of PHP (app, tests, config, routes) |
| Frontend | 40,000 lines of React, 98 pages |
| Routes | 311 |
| Automated tests | 1,735 PHPUnit, 170 Vitest, plus browser flows in Playwright |
| Access control | 17 roles, 38 actions, 128 scopes, across 8 modules |
| Languages | Spanish and English, enforced by a test |
| Hosting cost | USD 0 (free tier, tuned for cold starts) |

## Modules

| Module | What it does |
|---|---|
| **Ticketing (Pesaj)** | An 810-seat floor plan drawn on a canvas. Buyers pick seats, fill in attendees, and pay online. Seats are held while the payment is in progress. Paid purchases issue PDF tickets with a QR code, scanned at the door. Coupons, desk sales, attendance and revenue reports in XLSX. |
| **Library (Pumbedita)** | Public catalogue, loan requests, renewals, overdue fines, study room bookings, QR labels for books, library cards, bulk import from Excel. |
| **Ministries** | Academies grouped by age, class sessions with QR attendance, guardians who answer for their children, teacher and speaker profiles. |
| **Gabaim** | The Torah reading roster: who reads what and when, built on the Hebrew calendar (Hebcal), with WhatsApp reminders and import from the community's existing spreadsheet. |
| **Accounts** | Sign up with approval, Google login, per-module role grants, access log, login throttling. |
| **Legal** | Versioned terms, recorded consent for online and desk sales. |

| Seat map | Ticketing dashboard |
|---|---|
| ![Seat map](screenshots/seat-map.png) | ![Ticketing dashboard](screenshots/ticketing-dashboard.png) |

| Loans desk | Mobile |
|---|---|
| ![Loans desk](screenshots/library-loans-desk.png) | <img src="screenshots/mobile-catalogue.png" width="260" alt="Mobile catalogue"> |

All screenshots use QA accounts and demo data.

## Stack

- **Backend:** Laravel 12, PHP 8.3
- **Frontend:** React + Inertia.js, Vite, Tailwind CSS, react-konva for the seat map
- **Database:** MongoDB only (documents, sessions and cache). No SQL.
- **Runtime:** a single container (nginx + php-fpm), built from a pinned, hardened Dockerfile
- **Payments:** Bold checkout with webhook confirmation
- **Tests:** PHPUnit, Vitest + Testing Library, Playwright
- **Hosting:** Render, MongoDB Atlas, weekly database backups

## Engineering highlights

The details are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). The short version:

1. **Two people cannot buy the same seat.** Each seat claim is one atomic `findOneAndUpdate` whose filter repeats the availability test, so the loser of a race gets nothing back instead of a stale read. Holds expire by date, with no cron job.
2. **Nothing asks "is this user an admin".** Code asks for a scope such as `books:write`. Roles map to actions, actions to scopes, and the whole catalogue lives in a versioned JSON file that is synced to the database on every boot. A role can be renamed or split without touching a single middleware.
3. **Fast wake on a free host.** The free plan sleeps after 15 minutes. The boot computes a fingerprint of the commit and of every environment variable the code can read, and skips migrations and syncs when nothing changed.
4. **Translations cannot rot.** A test fails the suite when a translated screen contains hardcoded text or a Spanish key has no English counterpart.
5. **Tests refuse to run against a real database.** The suite only starts when the database name ends in `_test`.
6. **QA by role in production.** A browser suite walks each role through its flows, checks that forbidden screens redirect, and checks the 390 px mobile layout.

## Looking at the code

The code is not open source and is not published. If you are evaluating me for a role, or you are interested in the product, open an issue in this repository or reach me through my GitHub profile and I will arrange read access or a walkthrough.

## License

Copyright © 2026 Jeisson Rincon. All rights reserved. See [LICENSE](LICENSE).

The Kehilat Yovel name and logo belong to their owner and appear here only to identify the project.
