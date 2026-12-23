---
title: "BO - Shop Parameters - Product Settings : Update max size of short description"
weight: 2
---

# BO - Shop Parameters - Product Settings : Update max size of short description
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7763
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/03_productSettings/01_productsGeneral/03_maxSizeShortDescription.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/product-settings

## Steps
| Step Description | Expected result |
| ----- | ----- |
| go to 'Shop parameters > Product Settings' page | page title contains 'Product Settings' |
| Update max size of short description to 5 | Successful update message is displayed |
| Should go to products page | page title contains 'Products' |
| Try to create product with description > 5 | Error messages are displayed<br>1. 'Unable to update settings.'<br>2. 'This value is too long. It should have 5 characters or less.' |
| go to 'Shop parameters > Product Settings' page | page title contains 'Product Settings' |
| Update max size of short description to default value : 800 | Successful update message is displayed |
| Should go to products page | page title contains 'Products' |
| create product with description 800 | Successful update setting message is displayed |
| delete product | Product should be deleted |
