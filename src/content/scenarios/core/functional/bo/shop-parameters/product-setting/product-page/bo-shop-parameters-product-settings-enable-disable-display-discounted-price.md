---
title: "BO - Shop Parameters - Product Settings : Enable/Disable display discounted price"
weight: 4
---

# BO - Shop Parameters - Product Settings : Enable/Disable display discounted price
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7771
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/03_productSettings/02_productPage/05_displayDiscountedPrice.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/product-settings

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop parameters > Product Settings > Scroll down to Product page block | See that the option "Display the discounted unit price" is disabled |
| Create a standard product > Use following data > Put in online > Save | Message Successful update is displayed |
| Preview the product | FO is displayed with your Test product page. <br><br>The following table is displayed:<br><br>Volume discount<br>||Quantity||Unit discount||You Save||<br>|3|€2.00|€6.00| |
| Go to BO > Shop parameters > Product Settings > Scroll down to Product page block > Enable "Display the discounted unit price" option > Save | Message Successful update is displayed |
| Go to FO > Refresh the product page | FO is displayed with your Test product page. <br><br>The following table is displayed:<br><br>Volume discount<br>||Quantity||Unit price||You Save||<br>|3|€8.00|€6.00| |
