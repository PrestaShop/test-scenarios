---
title: "FO - User Account - Order History - Order details : Reorder from order detail"
weight: 2
---

# FO - User Account - Order History - Order details : Reorder from order detail
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7896
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/FO/classic/03_userAccount/02_orderHistory/01_orderDetails/01_reorderFromOrderDetails.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to FO |  |
| Login with a customer account |  |
| Buy a product |  |
| Go to " account" page |  |
| Go to "Order history and details" | See the last order |
| Go to details |  |
| Click on "reorder" | Redirect to payement section |
| Paid the order |  |
| Go to "Order history and details" | The reorder order is displayed |
| Check if the product is the same about the first order | Same product are order for the first order and the reorder |
