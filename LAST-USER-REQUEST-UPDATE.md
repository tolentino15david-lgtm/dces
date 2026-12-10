# Latest dashboard and Excel export update

## Dashboard
- The activity list now shows `UTILIZATION TOTAL` beside `PS TOTAL` and `MOOE TOTAL` for every activity.
- This uses the existing `utilization_total` field from the activities API. The overall dashboard `Utilization Total` summary card remains in place.

## Excel export
- `DCES Export Data` retains its existing consolidated, one-row-per-activity summary table.
- A second filterable table, `ITEMIZED BUDGET & UTILIZATION DETAILS`, is added below the summary.
- The second table includes every saved line from `Budget Breakdown` and `Utilization Breakdown`, marked as `Budget` or `Utilization` and containing activity, unit, activity title, month, category, item description, the same category-specific breakdown text, amount, and notes.
- The detail rows are not added into the activity-summary rows, so summary totals are not duplicated.

## Verification note
- Backend JavaScript syntax and frontend JSX parsing should be checked with the project's installed Node 22 toolchain after extraction.
- This package was not run against a live user database or a complete ExcelJS runtime in this build environment. Verify an Excel export locally before deploying to Render.
