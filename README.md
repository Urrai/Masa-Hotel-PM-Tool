# 🏗️ Masa Hotel – Construction Project Tracker with Automated Weekly Report

A single-file, zero-build web app for tracking schedule, budget and contractor billing on a turnkey civil and interior hotel project, modelled on a real project: **Masa Hotel, Andheri, Mumbai** (₹36.00 Cr budget, 10 Lac Sq.Ft.).

> The app ships with **sample data** inspired by that project. There is no backend. Everything runs in the browser.

**Live demo:** _add your Netlify / GitHub Pages link here_
**Screenshots:** _add 2–3 images to a `/screenshots` folder_

---

## Why I built it

Site teams usually track progress in scattered Excel sheets, MS Project files and WhatsApp updates, and the weekly report is written by hand. This tool pulls those sources into one view, shows whether the project is on time and on budget, and writes the weekly report automatically.

It combines my civil and interior project management experience with AI-assisted development (built with Claude).

## Features

**Multi-source import**
- Excel (`.xlsx`, `.xls`) with sheet picker, or auto-import of all recognised sheets
- CSV (delimiter auto-detected by SheetJS)
- JSON (full project snapshot restore, or array import)
- MS Project XML (`Name`, `Start`, `Finish`, `PercentComplete`, `Critical`, `Cost`, `ActualCost`)
- Column mapper with auto-matching, manual override, row preview, and Replace / Append
- Downloadable Excel template and sample CSV

**On-time schedule engine** (against a configurable As-Of date)
- Expected % vs actual %, days ahead/behind per task
- Duration-weighted **SPI** and **CPI**
- Projected handover date and slippage days
- Flags: Behind, At Risk (Critical Path), Not Started (Past Start), On Track, Ahead, Complete

**Five tabs**
1. **Overview & Analytics:** S-curve, on-time vs delayed donut, budget by package, contractor billing vs retention, watchlist
2. **Schedule & WBS:** search, filters, inline progress slider, add/edit/delete, "Mark On-Track for As-Of Date"
3. **Budget & Cost Control:** sanctioned, spent, committed, variations, forecast, variance, % utilised
4. **Contractors & Billing:** contract value, billed, RA bill status (Draft → Paid), retention
5. **Weekly Report:** auto-generated executive report with copy, Markdown download, print and saved history

**Persistence:** `localStorage`, JSON backup/restore, reset to demo data, start blank project.

## How the numbers are calculated

| Metric | Method |
|---|---|
| Expected % (task) | `(AsOf − PlannedStart) / (PlannedFinish − PlannedStart)`, clamped 0–100 |
| Schedule variance (days) | `(Actual % − Expected %) × task duration` |
| Overall progress / plan | Task % weighted by task duration |
| **SPI** | Weighted actual progress ÷ weighted planned progress |
| **CPI** | `(Total sanctioned × overall progress) ÷ Actual spent` |
| Forecast cost | Spent + Committed + Variation orders |
| Projected finish | `AsOf + (remaining planned days ÷ SPI)` |
| Retention held | Billed to date × retention % |

A task is flagged **Behind** when it is 5 or more percentage points under expected progress, and **At Risk** if it is also on the critical path.

## Tech stack

- HTML, CSS, vanilla JavaScript (no framework, no build step)
- [SheetJS](https://sheetjs.com/) for Excel parsing and export
- Hand-written SVG charts
- Browser `localStorage`

## Run locally

1. Download `masa-hotel-project-tracker.html` (rename to `index.html` for hosting).
2. Open it in Chrome, Edge or Firefox. Internet access is needed once to load SheetJS from the CDN.

**Deploy:** drag the file into Netlify Drop, or push to GitHub and enable Pages.

## Import format

Use **Download Excel template** in the app. Sheets and columns:

| Sheet | Columns |
|---|---|
| Schedule | Task Name, Package / Trade, Planned Start, Planned Finish, Actual %, Critical Path |
| BOQ | BOQ Item, Package, Sanctioned, Spent, Committed, Variation |
| Contractors | Contractor, Trade, Contract Value, Billed to Date, RA Bill Amount, RA Status, Retention % |

Amounts are in **₹ Cr**. Dates are `YYYY-MM-DD` or Excel dates.

## Limitations and roadmap

- Single-user and browser-only; data lives in `localStorage`
- The actual S-curve line is drawn from start to the As-Of point; it does not store progress history
- Planned: Gantt view, weekly baseline snapshots, PDF export, multi-project support

## Author

**Suraj Kumar R Rai**, Civil Engineer and Business Analyst
[LinkedIn](https://linkedin.com/in/suraj-rai-051a70100) · [GitHub](https://github.com/Urrai)
