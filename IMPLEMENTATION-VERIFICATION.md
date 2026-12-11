# DCES implementation verification — 10 December 2026

## Included changes

1. Budget Plan and Utilization drafts reset on category changes. Previously saved database entries are not removed. The draft also resets when changing activity and after successful save.
2. Category-specific fields and labels are applied to both forms; PS-only salary fields are shown only for PS.
3. Dashboard summary aggregates saved records across Draft, Submitted, Returned and Approved workflow states. Encoded totals are shown separately from approved-only totals.
4. Summary refresh is requested after activity and line saves, line edits/deletes, and workflow decisions.
5. Excel Utilization Breakdown uses January–December names.
6. DCES Export Data summarizes each activity with Budget Plan and Utilization totals per category; detailed sheets remain separate.
7. Excel and PDF continue to include Utilization Breakdown.

## Checks completed in this environment

- `node --check backend/server.js`: passed.
- TypeScript JSX parser/transpiler check for `frontend/src/App.jsx`: passed.
- JSX parse check for `frontend/src/main.jsx`: passed.
- SQLite summary-query smoke test using sample Draft, Submitted, Approved records: passed; unapproved values were included in encoded totals and excluded from approved-only totals.
- Static inspection confirms English month names are written to the Excel Utilization Breakdown.

## Checks not completed here

A full `npm run install:all` / Vite production build could not run because the package registry was unreachable from this environment (`EAI_AGAIN` while resolving registry.npmjs.org). Therefore the ZIP is source-checked, but a full dependency-backed build and end-to-end browser/export test still must pass in Render or a connected local environment before treating deployment as production-verified.

## Deployment notes

- Keep Node.js 22.x (the Render configuration pins Node 22.23.5).
- Do not commit `.env`, `node_modules`, `frontend/dist`, or local SQLite database files.
- Back up/export any existing demo data before redeployment; the current Render Free demo configuration uses ephemeral `/tmp` storage.
- After updating the GitHub repository, verify the Render build log, sign in, save test entries in each category, confirm dashboard totals before submitting, export Excel and PDF, and inspect the DCES Export Data, Budget Breakdown, and Utilization Breakdown sheets/pages.

## Follow-up visual/export update (2026-12-11)

- Dashboard activity table now exposes `UTILIZATION TOTAL` per activity; the activities API already provided `utilization_total` from the saved utilization lines.
- Excel `DCES Export Data` retains the consolidated activity rows and now includes a second filterable itemized table that mirrors all Budget Breakdown and Utilization Breakdown rows.
- Local static checks for this follow-up: `node --check backend/server.js` passed; frontend `App.jsx` parsed successfully as JSX using the installed TypeScript parser.
- A full Vite build and end-to-end ExcelJS workbook generation were not run in this environment; those still need to be confirmed locally after dependencies are installed.


## Follow-up correction — 11 December 2026

- Added a per-activity `NEP BUDGET TOTAL` column beside PS, MOOE, and Utilization totals on the dashboard activity table. The overall NEP Budget summary card remains present.
- Reworked Excel `DCES Export Data` to remain one row per activity. Removed the appended itemized-detail table below the summary.
- Budget line details now populate the existing NEP/GAA Cost Breakdown cells as wrapped multiline text; utilization line details populate the GPB-standard Actual Cost Breakdown field. Each detail line retains its month/category/item formula/amount where applicable.
- Kept the separate Budget Breakdown and Utilization Breakdown tabs for full row-by-row detail.
- Updated activities CSV to include itemized budget and utilization details in its existing Cost Breakdown fields, keeping one CSV record per activity.
- Backend syntax passed with Node 22. A dependency-backed Vite build and real ExcelJS workbook-generation test were not run in this isolated build environment; verify those locally before Render deployment.

## Follow-up correction — automatic NEP/GAA formula (11 December 2026)

- Per-activity NEP Budget and GAA Budget are now calculated as `PS Budget + MOOE Budget`; both fields are read-only in activity creation/editing.
- Backend create/update ignores manually submitted NEP/GAA values and stores the derived total. Saving, editing, or deleting an itemized budget line recalculates PS, MOOE, NEP, and GAA together.
- Activity list/detail APIs and export payloads derive NEP/GAA the same way for legacy records, so old records display consistently without requiring users to edit them.
- Dashboard overview NEP and GAA cards sum the derived total across all activities in the selected reporting year. PS and MOOE overview cards now sum per-activity PS/MOOE values, while approved itemized totals remain approval-gated.
- CSV and Excel `DCES Export Data` now put the complete activity budget itemization in both existing NEP and GAA cost-breakdown cells. Utilization detail remains in the existing Actual Cost Breakdown cell on the same activity row. No extra item rows are appended to the DCES Export Data sheet.
- Validation performed: backend `node --check` passed; frontend JSX transpilation passed using TypeScript; SQLite summary SQL smoke test passed with Draft, Submitted, and Approved sample activities; package integrity check passed after archiving.
- Not performed: full dependency-backed Vite build, authenticated HTTP end-to-end tests, and actual ExcelJS workbook runtime generation. These must be verified locally before Render deployment.
