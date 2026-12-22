# Status Filter and Approved GAA Summary Fix

## Activity and budget status filters
- Split the former generic Status filter into two explicit filters:
  - Activity Status: Not Started, On Process, Finished.
  - Budget Status: No expenditure, With expenditure, Budget exhausted.
- Budget Status is derived from saved utilization compared with the activity budget and uses the same helper as the table's Budget Status badge.
- When a positive utilization exists and the budget is positive, the status is Budget exhausted if utilization is greater than or equal to the budget; otherwise it is With expenditure. With zero utilization, it is No expenditure. If utilization exists while the budget is zero, it remains With expenditure rather than falsely showing Budget exhausted.
- Clear Filters resets both filters.

## Approved GAA total
- Approved GAA Total now derives from itemized budget line amounts for activities whose workflow status is `approved`.
- For legacy approved activities that have no itemized budget lines, the calculation falls back to saved PS + MOOE.
- The approval gate remains in place: Draft, Submitted/Pending, and Returned activities do not contribute to Approved GAA Total. This preserves reviewer requirement #8.
- Approved Itemized Budget remains an itemized-line-only total for approved activities.

## Validation
- Backend JavaScript syntax check.
- Frontend JSX transpilation/parser check.
- SQLite sample calculation for approved itemized budget and legacy fallback.
- Budget Status helper sample checks.
