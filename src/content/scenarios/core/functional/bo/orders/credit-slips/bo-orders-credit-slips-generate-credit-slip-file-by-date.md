---
title: "BO - Orders - Credit slips : Generate Credit slip file by date"
weight: 2
---

# BO - Orders - Credit slips : Generate Credit slip file by date
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7540
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/02_orders/03_creditSlips/03_generateCreditSlipsByDate.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/orders/credit-slips

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Orders > "Orders" page | Orders list is displayed successfully |
| Open the first order page (created in the pre-condition) | Order page is displayed successfully |
| Change the order status to "Shipped" | The order status is updated successfully<br>The invoice is created successfully |
| Add a partial refund product | the credit slip document is created successfully |
| Go to Orders > "Credit slips" page | Credit slips page is displayed successfully |
| Generate PDF file by date | The file exists in the disk |
| Put a future date in From and To field | An error message is displayed<br>"No invoice has been found for this period." |
