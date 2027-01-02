---
title: "BO - Catalog - Categories : Help card in categories page"
weight: 4
---

# BO - Catalog - Categories : Help card in categories page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7565
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/02_categories/06_helpCard.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/catalog/categories

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to the catalog > "Categories" page | Categories listing is displayed correctly |
| Open the help sidebar | The help sidebar is opened successfully<br>The document language is English |
| Close the help sidebar | The help sidebar is closed successfully |
