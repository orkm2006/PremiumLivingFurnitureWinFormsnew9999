# ProductPrintFormHelper CS1503 Full Fix

This fixes:
CS1503: Argument 1 cannot convert from System.Drawing.Color to System.Drawing.Brush

Cause:
Graphics.FillRectangle requires a Brush. The previous helper passed Color.FromArgb(...) directly in two places.

Fix:
ProductPrintFormHelper.cs now uses a reusable SolidBrush named lightPanelBrush.

Apply:
1. Replace ProductPrintFormHelper.cs.
2. Clean Solution.
3. Rebuild Solution.
