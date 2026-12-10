# DCES Final Change Batch

This package is based on the latest `DCES-GPB-Final-Review-Update.zip` source and includes the final requested UI, encoding, export, and accomplishment-report changes.

## Included

- Activity ID format: department code + department reference number + sequence, e.g. `ANE01-1`.
- Responsible Unit is assigned from the signed-in user's department and enforced by the server.
- Department-scoped activity, budget, and utilization access for encoder accounts.
- Itemized Budget and Utilization forms and export worksheets/pages.
- Patient Expense type dropdown; patient expense total uses patient count × quantity per patient × unit price.
- Export menu with PDF/Excel choice, activity selection, preview, selected totals, and expandable itemized preview.
- GAAD Activity masterlist/export separated from Accomplishment Report.
- Accomplishment Report has its own page/editor and CSV export; PDF and Excel include it as a separate page/sheet.
- Status indicator: justification = Finished/green; On Process or progress without justification = yellow; blank = Not Started/gray.
- Accomplishment actual cost is synchronized with itemized utilization.

## Build / deployment

Run from the `DCES-Local` folder:

```bash
npm run install:all
npm run build
npm start
```

The `.env`, `node_modules`, and `dist` folders are intentionally not included in this source package.


## Additional correction batch — 10 December 2026

- Budget and Utilization category switching now resets unsaved form values so PS values cannot appear under other categories. Saved database entries remain intact. Changing the selected activity also resets unsaved form values.
- Saving a Budget/Utilization line clears the entry form for the next record while retaining the selected category and (for utilization) month.
- Materials labels are Item Description, Quantity of Item, Price per Unit, and calculated Total Cost. Venue/Food labels are Item Description, Quantity of Pack, Price per Pack, and calculated Total Cost. Honoraria uses Rate per Hour, No. of Hours, and calculated Total Honoraria.
- Dashboard totals now include all saved records regardless of workflow status: PS, MOOE, NEP, GAA/GAAD, and Utilization. Separate approved-only GAA and itemized budget totals preserve the approval requirement.
- Summary totals refresh after activity save, budget-line save/edit/delete, and workflow approval/return actions.
- Excel Utilization Breakdown now spells out month names. DCES Export Data now contains one summary row per activity with NEP/GAA values, category-level Budget Plan totals, category-level Utilization totals, and approved itemized budget total. Detailed entries remain in Budget Breakdown and Utilization Breakdown sheets.
- The PDF continues to include a separate Utilization Breakdown page with month names.
