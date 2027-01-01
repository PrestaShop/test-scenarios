---
title: "BO - Catalog - Discounts : Minimum purchase amount (On free shipping)"
weight: 21
---

# BO - Catalog - Discounts : Minimum purchase amount (On free shipping)
## Details
* **Status** : Automated
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-8487
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/07_discounts/03_discountV2/04_minimumPurchaseAmountOnFreeShipping.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| BO > Catalog > Discounts | Discounts page should be displayed<br><br>empty discount list |
| Click to Create discount | Select discount page displayed |
| Choose type and click to "Create discount" | Create cart discount displayed |
| Fill form and save | Discount page displayed<br><br><br>Error Message: The form contains errors. Please fix them and save again.<br>The field names is required at least in your default language. |
| Fill form and save | Discount page displayed<br><br>Error Message: The form contains errors. Please fix them and save again.<br>This value should be greater than 0. |
| Fill form and save | Discount page displayed<br><br>Error Message: The form contains errors. Please fix them and save again.<br>This value should be greater than 0. |
| Fill form and save | Discount page displayed<br><br>Error Message: The form contains errors. Please fix them and save again.<br>Please enter a valid money amount. |
| Fill form and save | Discount page displayed<br><br>Successful Message: Successful update<br>Discount list = 1 |
| Click on “view my store”> Add a product > enter discount code | Error message: The minimum amount to benefit from this promo code is €50.00. |
| Click on “Sign in" | Logged with John DOE account |
| Click on “John DOE" > Addresses | Your addresses page displayed |
| Update "Mon adresse" | * Address successfully updated. |
| Go back to home page > Click on a product > Add to cart > Proceed to checkout> Add promo Code | We have this result :<br>2 items €57.72<br>Discount(s) -€7.00<br>Shipping Free<br>Total (tax incl.) €57.72<br>test : free shipping |
| Go back to BO > Catalog > Discount > Click to edit button discount > Change country | Sucessfull message: Successful update |
| Click on “view my store”> Go to cart > refresh page | We have this result :<br>2 items €57.72<br>Shipping : €7.00<br>Total (tax incl.) €64.72 |
| Add code promo | You cannot use this voucher in your country of delivery |
| Go back to BO > Catalog > Discount > Click to edit button discount > Change minimum amount and discount value | Sucessfull message: Successful update |
| Click on “view my store”> Go to cart > refresh page | We have this result :<br>2 items €57.72<br>Shipping : €7.00<br>Total (tax incl.) €64.72 |
| Add code promo | You cannot use this voucher in your country of delivery |
| Go back to BO > Catalog > Discount > Click to delete button discount | Display of the confirmation modal |
| Click to Delete | Successful deletion notification |
| Go to FO > Go to shopping cart | We have this :<br><br>2 items €69.26<br>Shipping Free<br>Total (tax incl.) €69.26 |
