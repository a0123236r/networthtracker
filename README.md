# Family Net Worth Tracker

A lightweight, single-file browser web application for Singapore households to track assets, liabilities, liquid net worth, and net worth history over time — with no server, no build step, and full local privacy.

**Live demo:** https://networthtracker-sigma.vercel.app

## Features

- **Dashboard Summary & Charts**: View Total Assets, Total Liabilities, Net Worth, and **Liquid Net Worth** (Cash + Investments minus short-term debt), paired with an Asset Breakdown donut chart and a **Net Worth / Assets vs. Debt** trend chart.
- **Singapore-Focused Categories**:
  - **CPF** with sub-account types (`OA`, `SA`, `MA`, `RA`, `Combined`)
  - **Bank Accounts**, **Property**, **Investments**, **Insurance**, and **Car**
  - **Debts & Liabilities** (Mortgage, Car Loan, Credit Card, Personal Loan, Student Loan, Other)
- **Family Member Filter**: Filter the Dashboard by household member (e.g., Dad, Mum, Joint) or view the full household.
- **Multi-Currency Investments**: Record foreign-currency holdings (USD, HKD, EUR, GBP, AUD, MYR, JPY) with editable FX rates converted automatically to `S$`.
- **Snapshots & History**: Save snapshots for today or backdate past dates, store per-category breakdowns, and track period-over-period change (`S$` and `%`).
- **Privacy Mode**: One-click **Hide / Show** toggle in the navigation bar to blur dollar amounts and mask chart values.
- **JSON Backup & Restore**: Export and import your full dataset as a plain JSON file.

## Usage

Open [index.html](index.html) directly in any modern browser (or visit the deployed Vercel URL). All data is stored locally in your browser's `localStorage` under `sg-family-net-worth`.

> **Tip:** Because data is stored in browser `localStorage`, use the **Export** button periodically to keep a backup file.

## Documentation

- [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) — Architecture, data schema, and function reference
- [User Manual.docx](User%20Manual.docx) — End-user guide
