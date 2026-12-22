---
title: "BO - Shop Parameters - Product Settings : Display available quantities on the product page"
weight: 5
---

# BO - Shop Parameters - Product Settings : Display available quantities on the product page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7767
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/03_productSettings/02_productPage/01_displayAvailableQuantities.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/product-settings

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop parameters > Product Settings | Product Settings is displayed |
| Display available quantities on the product page > NO > Save | Update successful alert is displayed |
| View my shop and go to first product page | Quantity is not displayed in product page |
| enable display available quantities on the product page | Success message is displayed |
| View my shop and go to first product page | Quantity is displayed in product page |
