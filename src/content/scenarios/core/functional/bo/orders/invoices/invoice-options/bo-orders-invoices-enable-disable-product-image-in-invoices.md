---
title: "BO - Orders - Invoices : Enable/Disable product image in invoices"
weight: 2
---

# BO - Orders - Invoices : Enable/Disable product image in invoices
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7533
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/02_orders/02_invoices/03_invoiceOptions/03_enableDisableProductImage.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/orders/invoices

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to Orders > "Invoices" page | Invoices page is displayed successfully |
| Enable product image and save the form | The product image is enabled successfully<br><br>The validation message is displayed successfully<br>"Update successful" |
| Open the FO page | The home page is opened successfully |
| Add the first product to the cart | There is one product in the cart |
| Click on "Proceed to checkout" button | The purchase form is displayed correctly |
| Sign in with the default account "pub@prestashop.com" | The customer is logged successfully |
| Go to delivery step | The delivery step is displayed correctly |
| Go to the payment step | The payment step is displayed correctly |
| Choose the payment method and confirm the order | The confirmation page is displayed correctly |
| Go to BO > Orders > "Orders" page | Orders list is displayed successfully |
| Go to the first order page | The order page is displayed successfully |
| Change the order status to "Shipped" | The order status is updated successfully<br>The invoice is created successfully |
| Download the invoice | The invoice is downloaded successfully<br>There are 2 images in the invoice |
| Delete the invoice from the disk | The invoice is deleted successfully |
| Go to BO > Orders > Invoices page | The invoices page is well displayed |
| Disable product image and click on save | An alert "Update successful" is displayed and the product image is disabled |
| Open the FO page | The home page is opened successfully |
| Add the first product to the cart | There is one product in the cart |
| Click on "Proceed to checkout" button | The purchase form is displayed correctly |
| Sign in with the default account "pub@prestashop.com" | The customer is logged successfully |
| Go to delivery step | The delivery step is displayed correctly |
| Go to the payment step | The payment step is displayed correctly |
| Choose the payment method and confirm the order | The confirmation page is displayed correctly |
| Go to BO > Orders > "Orders" page | Orders list is displayed successfully |
| Go to the first order page | The order page is displayed successfully |
| Change the order status to "Payment accepted" | The order status is updated successfully<br>The invoice is created successfully |
| Download the invoice | The invoice is downloaded successfully<br>There is only one image in the invoice |
| Delete the invoice from the disk | The invoice is deleted successfully |
