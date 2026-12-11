# DCES GPB Update — 2026-11-17

- Kept `encoder` as the database role and labelled it Program Implementer in the UI.
- Added `technical` (viewer) and `finance` (reviewer) roles with server-side permission checks.
- Added Program Implementer submission, Finance feedback, and Admin approve/send-back workflow.
- Added Org Focus, Client Focus Activity, Attributable Programs, PS Budget, MOOE Budget, and GAD Agenda Subgoals fields.
- Expanded the activity masterlist into a wide spreadsheet-style table with mobile horizontal scrolling and frozen identifiers.
- Added PS/MOOE totals based on budget line categories.
- Added Admin-managed, effectivity-dated salary schedule versions and rate audit records.
- Added a safe SQLite users-table migration to preserve existing account details while allowing the new roles.


## November 2026 — Reviewer comments
- Added required department assignment to user accounts and automatic department-coded Activity IDs.
- Added department display, direct dashboard editing, simplified Activity Type filtering, and approved-only dashboard budget totals.
- Separated Budget Plan and Monthly Utilization views and added category-specific calculations.
- Added budget allocation edit/delete actions and prominent save confirmations.
- Added PDF and XLSX export using the official GPB/AR workbook as the print-form reference.

## Final reviewer-comment pass (November 2026)

- Added explicit `activity_type` storage with a migration/backfill for existing demo records. Dashboard type filtering now uses the stored value, and department filtering uses the assigned department.
- Added consolidated year-wide Budget Plan and Monthly Utilization read APIs and tables, with category filtering and row-level edit availability for authorized users.
- Budget-line updates now recalculate category amounts server-side, including PS schedule calculations.
- Dashboard activity table now passes its Edit handler, so authorized users can edit directly from the dashboard.
- Added a confirmation dialog for activity and budget/utilization create, update, and delete actions.
- Updated PDF export to use the official GPB section order and the main NEP, GAA, and accomplishment-report fields in an A3 landscape form-style table.
- Updated XLSX export to clear the official template's sample rows, populate the accomplishment-report columns, and retain overflow records in a continuation sheet as well as the complete data sheet.

## DCES final change batch — 2026-11-26

- Activity IDs now use the department code + reference number + per-unit sequence (example: `ANE01-1`). Existing IDs remain unchanged when editing.
- Responsible Unit is sourced from the logged-in account and is not editable in activity encoding; the server enforces the assignment.
- Encoder activity, budget, and utilization visibility/editing is scoped to the assigned department rather than only the account that originally created the activity.
- Budget and utilization exports include itemized line sheets/pages. Venue/Food labels use packs and price per pack; Patient Expense includes an expense-type selector and preserves its type in the item description.
- Export menu is consolidated to one Export action with PDF/Excel choice, activity selection, a preview list, selected budget/utilization totals, and an expandable itemized preview.
- Accomplishment Report is separated from the GAAD activity encoder/masterlist and exported as a distinct report section/page/sheet. Accomplishment status is calculated: justification = Finished (green); On Process/progress without justification = On Process (yellow); blank = Not Started (gray).
- Accomplishment report can be edited from its own module and exported separately as CSV.
- Patient Expense amount now calculates as patients × quantity per patient × unit price (when a patient count is entered); the patient expense type is retained in the saved line description.
- Accomplishment Report actual cost is synchronized from the activity's itemized utilization total to avoid duplicate manual entry.


## 10 December 2026 — category isolation, live totals, and export summary

- Reset only unsaved Budget/Utilization form state when changing category or selected activity; persisted records are not deleted.
- Clear the entry form after a successful line save while retaining category/month.
- Corrected Materials and Venue/Food labels and Honoraria hours label to match the requested fields.
- Changed report summary aggregation to include all saved activity workflow states for encoded totals; added separate approved-only totals.
- Added dashboard cards for PS, MOOE, NEP, GAA/GAAD, approved budget and utilization totals.
- Recompute dashboard summary after saves, edits, deletions and workflow updates.
- Spell out month names in Excel Utilization Breakdown.
- Populate DCES Export Data with per-activity Budget and Utilization category totals so it is the summary view while detailed sheets remain available.

## 2026-12-11 — Dashboard utilization and consolidated export details

- Added a per-activity **UTILIZATION TOTAL** column beside PS TOTAL and MOOE TOTAL in the dashboard activity list. It uses the existing `utilization_total` value already returned by `/api/activities`.
- Kept the dashboard-wide Utilization Total summary card; the new activity-list column makes each activity's utilization visible without opening the activity.
- Expanded the Excel `DCES Export Data` worksheet with a second filterable table titled **ITEMIZED BUDGET & UTILIZATION DETAILS**.
- The new table automatically duplicates each row from the `Budget Breakdown` and `Utilization Breakdown` worksheets, identifying each record as Budget or Utilization and including activity ID, responsible unit, GAAD activity, month (month name for utilization), category, item description, category-specific breakdown, amount, and notes.
- This keeps the existing one-row-per-activity summary at the top of `DCES Export Data` and adds all itemized entries below it, avoiding copy/paste and avoiding mixing detail amounts into the activity summary totals.


## Follow-up: Budget Total Formula and Export Detail Mapping
- Per-activity NEP Budget and GAA Budget are derived automatically as PS Budget + MOOE Budget; users no longer enter those two totals manually.
- Budget line create/edit/delete operations update PS, MOOE, NEP, and GAA totals together.
- Dashboard overview NEP and GAA totals sum the derived per-activity PS + MOOE amounts across the selected reporting year; approved totals retain the approval condition.
- Activity list, detail, preview, CSV, Excel, and PDF export payloads expose the same derived per-activity amounts, including older saved activities.
- CSV and the DCES Export Data sheet place all budget category expense details in both NEP and GAA breakdown cells; utilization details remain in Actual Cost Breakdown on the same activity row.
