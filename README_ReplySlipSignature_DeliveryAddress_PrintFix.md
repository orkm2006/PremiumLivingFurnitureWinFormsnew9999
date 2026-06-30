# Reply Slip Signature + Delivery Address Print Fix

## Fixed

1. Customer Reply Slips
   - SignatureRef is now included in the print data.
   - If SignatureRef points to a valid image file, the signature image is displayed on the printed form.
   - Relative paths are resolved from the application .exe folder.

2. Shipping / Delivery
   - FromAddress and ToAddress are now printed in larger multiline address boxes.
   - Long addresses are wrapped instead of being cut off in small fields.

## Files included

- SelectedRecordPrintFormHelper.cs

## Apply

1. Replace SelectedRecordPrintFormHelper.cs.
2. Clean Solution.
3. Rebuild Solution.
4. Test Customer Reply Slips > select row > Print Form.
5. Test Shipping / Delivery > select row > Print Form.
