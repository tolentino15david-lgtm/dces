# Latest dashboard and Excel/CSV export correction — 11 December 2026

## Dashboard
- The dashboard activity table now shows a `NEP BUDGET TOTAL` column next to PS Total, MOOE Total, and Utilization Total for quick comparison while horizontally scrolling the financial summary.
- The overall `NEP Budget Total` summary card remains present and is populated from the sum of activity `budget_nep` values, including unsubmitted records.
- The per-activity `UTILIZATION TOTAL` column remains visible beside the other financial totals.

## Excel `DCES Export Data`
- The sheet is one row per activity.
- Removed the appended `ITEMIZED BUDGET & UTILIZATION DETAILS` table that previously created a second block of rows below the activity data.
- Itemized Budget entries are now written as wrapped, line-separated details into the existing `Cost Breakdown (NEP)` or `Cost Breakdown (GAA)` cells according to the activity's budget source. Each line includes category, item-specific calculation, and amount.
- Itemized Utilization entries are now written as wrapped, line-separated details into the GPB-standard `Actual Cost Breakdown` field. Each line includes month name, category, item-specific calculation, and actual amount.
- Category subtotals and total utilization remain in the existing summary columns.
- Separate `Budget Breakdown` and `Utilization Breakdown` tabs remain available for detailed row-by-row review.
- All breakdown text is placed within the activity's own row; no second detail table is appended below the activity list.

## CSV
- The activities CSV also keeps one row per activity and populates the existing NEP/GAA/Actual Cost Breakdown fields with line-separated itemized data.
- The CSV includes the total actual utilization amount in the existing `Actual Cost / Expenditure` field.

## Verification status
- Backend JavaScript syntax check: passed.
- Dashboard table static alignment check: 36 headers and 36 corresponding cells (including the NEP Budget Total column).
- Static source review confirms the old appended Excel details table code has been removed.
- A dependency-backed Vite build and end-to-end ExcelJS export test were not available in this environment. The updated source must be tested locally with the project's Node 22 dependencies before deployment.
