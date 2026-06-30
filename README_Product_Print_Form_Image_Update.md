# Product Print Form With Image Update

## What changed

- Products > Print Form now uses `ProductPrintFormHelper.PrintProductForm(...)`.
- A selected product prints as a designed product specification sheet.
- Product image is displayed if the selected product row has `ImagePath` and the file exists.
- Other modules still use the original `PrintFormHelper.PrintGrid(...)`.

## Files included

- MainForm.cs
- ProductPrintFormHelper.cs

## Apply

1. Replace `MainForm.cs`.
2. Add `ProductPrintFormHelper.cs` to the Visual Studio project.
3. Make sure your existing `PrintFormHelper.cs` remains in the project.
4. Clean Solution.
5. Rebuild Solution.
6. Go to Products, select one product row, click Print Form.

## Notes

The image path should be stored in `Products.ImagePath`, for example:

`ProductImages/P001_20260630150000.png`

The helper resolves relative paths from the application `.exe` folder.
