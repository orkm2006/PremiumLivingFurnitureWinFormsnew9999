# Selected Row Print Form Update

## What changed

The top `Print Form` button now prints the currently selected row only.

This means modules such as:

- Shipping / Delivery
- Customer Reply Slips
- Customer Invoices
- Payment Records

no longer require the user to find a page or choose page numbers. Select the row you want, then click `Print Form`.

## Files included

- MainForm.cs
- SelectedRecordPrintFormHelper.cs

## Apply

1. Replace `MainForm.cs`.
2. Add `SelectedRecordPrintFormHelper.cs` to the Visual Studio project.
3. Keep your existing `PrintFormHelper.cs` if other old features still reference it.
4. Clean Solution.
5. Rebuild Solution.

## How to use

1. Open any module.
2. Click/select one row in the grid.
3. Click `Print Form`.
4. The print preview will show only the selected record.
