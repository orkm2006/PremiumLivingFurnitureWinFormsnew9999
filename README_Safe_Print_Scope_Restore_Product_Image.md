# Safe Print Scope + Restore Product Image Update

This update fixes the scope problem:

- Only these four modules use selected-row print forms:
  - Shipping / Delivery
  - Customer Reply Slips
  - Customer Invoices
  - Payment Records
- Products does NOT use the four-module selected-row helper.
- Products > Add New uses ProductForm, so image upload/preview/save is restored.
- Products > Print Form uses ProductPrintFormHelper, so product image can display again.
- Other modules keep the original PrintFormHelper.PrintGrid behavior.

Apply:
1. Replace MainForm.cs.
2. Add/replace ProductForm.cs.
3. Add/replace ProductPrintFormHelper.cs.
4. Keep SelectedRecordPrintFormHelper.cs only for the four modules.
5. Clean Solution.
6. Rebuild Solution.
