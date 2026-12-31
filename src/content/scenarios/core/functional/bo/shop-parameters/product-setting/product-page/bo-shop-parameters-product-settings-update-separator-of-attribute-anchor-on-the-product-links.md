---
title: "BO - Shop Parameters - Product Settings : Update separator of attribute anchor on the product links"
weight: 6
---

# BO - Shop Parameters - Product Settings : Update separator of attribute anchor on the product links
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7770
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/03_productSettings/02_productPage/04_separatorOfAttributeAnchor.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/product-settings

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to FO > Open the product HUMMINGBIRD PRINTED T-SHIRT | Check the URL > See that it is like the following : my_shop.com/en/men/1-1-hummingbird-printed-t-shirt.html#/1-size-s/8-color-white |
| Go to BO > Shop Parameters > Product Settings > Change Separator of attribute anchor on the product links to "," > Save | Message Update successful is displayed |
| Go back to FO > Refresh the page of product HUMMINGBIRD PRINTED T-SHIRT | Check the URL > See that it is like the following : my_shop.com/en/men/1-1-hummingbird-printed-t-shirt.html#/1,size,s/8,color,white |
