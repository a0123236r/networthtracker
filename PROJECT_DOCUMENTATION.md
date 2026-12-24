# Family Net Worth Tracker — Project Documentation

**Version:** 1.1
**Last updated:** 24 December 2026

---

## 1. Overview

The Family Net Worth Tracker is a single-file, browser-based web application that lets a household record assets and liabilities, visualise asset allocation and liquidity, filter by family member, and save periodic snapshots to observe net-worth changes over time. It is tailored for Singapore households — amounts are displayed in Singapore dollars (`S$`) and asset categories include CPF with `OA`/`SA`/`MA`/`RA` sub-accounts.

The entire application lives in `index.html` with inline CSS and JavaScript. There is no server, no build step, and no account system. All user data lives in the browser's `localStorage` and can be exported to / imported from a JSON file.

### 1.1 Key features

- Tabbed interface: **Dashboard**, **Assets**, **Liabilities**, and **History**
- Four Dashboard summary cards: Total Assets, Total Liabilities, Net Worth, and **Liquid Net Worth** (Bank + Investments minus short-term debt)
- **Family Member filter** on the Dashboard to inspect individual vs. household asset positions
- Asset Breakdown donut chart and Net Worth Over Time line chart (with a toggle for **Assets vs. Debt** split view)
- CPF sub-account types (`OA`, `SA`, `MA`, `RA`, `Combined`)
- Multi-currency support for Investments with customizable FX rates to `S$`
- Backdatable snapshots with per-category breakdown and period-over-period change (`S$` and `%`)
- One-click **Privacy Mode** toggle to blur monetary amounts and mask chart values
- Full-dataset JSON export and import with schema normalization

## 2. File layout

| File | Purpose |
|---|---|
| `index.html` | The complete application — HTML, CSS, and JavaScript in a single file. |
| `net-worth.html` | Compatibility redirect to `index.html` for legacy bookmarks or local shortcuts. |
| `README.md` | Project overview, features, and live link. |
| `PROJECT_DOCUMENTATION.md` | Technical architecture, data model, and function reference (this file). |
| `User Manual.docx` | End-user manual (companion document). |

## 3. Technology stack

The frontend uses plain HTML5, CSS3, and vanilla JavaScript — no framework, no bundler. Charts are rendered with Chart.js 4.4.0 from the jsDelivr CDN (with an offline fallback message if the CDN is unreachable). Persistence uses `localStorage` under `sg-family-net-worth` (data) and `sg-family-net-worth-privacy` (privacy toggle). Currency formatting uses `Number.toLocaleString('en-SG')`.

## 4. Running the app

Open `index.html` directly in any modern browser, or serve the directory with any static file server (such as Vercel):

- macOS: `open index.html`
- Windows: double-click `index.html`
- Any OS: drag `index.html` into a browser tab

## 5. Application architecture

### 5.1 UI structure

The page has a responsive top navigation bar (wrapping cleanly into two rows on mobile) and four tab panels. Only one tab panel is visible at a time; `renderAll()` refreshes every panel. Add and edit flows use a single modal generated from the declarative `FORMS` configuration object, with validation for required fields, non-negative amounts, and positive FX rates.

### 5.2 Data model

All application state lives on a single top-level `data` object JSON-serialised into `localStorage`:

```js
data = {
  assets: {
    cpf:         [ { id, name, sub, member, accountType, amount } ],
    bank:        [ { id, name, sub, member, bank, amount } ],
    property:    [ { id, name, sub, amount } ],
    investments: [ { id, name, sub, member, itype, currency, fxRate, originalAmount, amount } ],
    insurance:   [ { id, name, sub, member, itype, amount } ],
    car:         [ { id, name, sub, amount } ]
  },
  liabilities:   [ { id, name, sub, ltype, amount } ],
  snapshots:     [ { id, date, assets, liabilities, netWorth, breakdown } ],
  fxRates:       { SGD: 1, USD: 1.35, HKD: 0.17, EUR: 1.45, GBP: 1.70, AUD: 0.88, MYR: 0.30, JPY: 0.0088 }
}
```

- `amount` is always stored as a number in SGD so all aggregations remain consistent.
- Legacy items (e.g. CPF entries without `accountType`, investments without `currency`/`originalAmount`, or older backups missing newer categories) are normalized safely by `normalizeData()`.
- All dates use local calendar dates via `localToday()` rather than UTC `toISOString()`.

### 5.3 Rendering pipeline

`renderAll()` refreshes the Dashboard (`renderDashboard()`, `renderMemberFilterBar()`, `renderDonut()`, `renderLine()`), Assets (`renderAssets()`), Liabilities (`renderLiabilities()`), and History (`renderHistory()`). Item edit/delete and snapshot delete actions use delegated click listeners (`data-action`, `data-cat`, `data-id`) rather than inline `onclick` string interpolation.

## 6. Function reference

| Function | Responsibility |
|---|---|
| `createEmptyData()`, `normalizeData(raw)` | Create default state and backfill missing keys/categories for backward compatibility. |
| `loadData()`, `saveData()` | Read / write the full `data` object to `localStorage`. |
| `localToday()` | Return `YYYY-MM-DD` in the user's local timezone. |
| `fmt(n)`, `fmtCurrency(n, currency)` | Format SGD and foreign-currency display strings. |
| `uid()`, `esc(s)` | Generate unique record IDs and HTML-escape strings safely. |
| `getMembers()`, `filterByMember(items, member)` | Discover and filter assets by family member. |
| `totalAssets(member?)`, `totalLiabilities()`, `shortTermLiabilities()`, `catTotal(cat, member?)`, `currentBreakdown()` | Aggregation helpers for summary cards, charts, and snapshots. |
| `togglePrivacy()`, `applyPrivacyUI()` | Toggle and persist Privacy Mode. |
| `renderDashboard()`, `renderDonut()`, `renderLine()` | Update Dashboard cards, member filter bar, and Chart.js visualizations. |
| `renderAssets()`, `renderSection()`, `renderLiabilities()` | Render asset and liability lists. |
| `renderHistory()`, `saveSnapshot()`, `deleteSnapshot(id)` | Render snapshot table with period-over-period change and manage snapshots. |
| `openModal(type, id?)`, `closeModal()`, `submitModal()` | Drive validated add/edit modal forms (including investment FX conversion). |
| `exportData()`, `importData(event)` | Full-dataset JSON backup and validated restore. |
| `renderAll()` | Composite render called after every state mutation. |

## 7. Backup and restore

All data lives in browser `localStorage`. **Clearing site data or switching browsers will wipe the tracker.** Use **Export** regularly to download `net-worth-backup-YYYY-MM-DD.json`, and **Import** to restore it on any device.

## 8. Known limits and future work

- There is no user authentication, encryption, or automatic multi-device cloud sync; moving data between devices uses manual JSON export/import.
- FX rates for foreign-currency investments are user-editable and saved locally rather than fetched from a live FX API.
