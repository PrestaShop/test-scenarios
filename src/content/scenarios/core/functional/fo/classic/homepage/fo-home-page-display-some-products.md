---
title: "FO - Home Page : Display some products"
weight: 4
---

# FO - Home Page : Display some products
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7906
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/FO/classic/06_homePage/02_displaySomeProducts.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to FO > Go below the slider | * "Popular products" block is displayed with 8 products<br> * "All products" link is displayed to go to "Home category" |
| Scroll down after the "Custom text block" | * "On sale" block is displayed with 2 products<br> * "All sale products" link is displayed to go to "Prices drop category" |
| Scroll down after the "On sale block" | * "New products" block is displayed with 8 products<br> * "All new products" link is displayed to go to "New products category" |
| Scroll down after the "New products block" | * "Best sellers" block is displayed with 1 product<br> * "All best sellers" link is displayed to go to "Best sales category" |
