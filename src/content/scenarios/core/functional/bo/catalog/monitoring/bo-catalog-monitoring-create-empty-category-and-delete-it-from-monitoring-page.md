---
title: "BO - Catalog - Monitoring : Create empty category and delete it from monitoring page"
weight: 4
---

# BO - Catalog - Monitoring : Create empty category and delete it from monitoring page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7566
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/03_monitoring/01_deleteEmptyCategory.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/catalog/monitoring

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Catalog > Monitoring page] | Page title contains 'Monitoring' |
| Filter category grid by name of created category | Category created is displayed in top of the grid |
| Reset categories grid in monitoring page | At least 1 category is displayed in grid |
| Filter category grid by name of created category | Category created is displayed in top of the grid |
| Delete "category created" from monitoring page | Redirection to categories page<br>Successful delete message is displayed |
| Reset filter in categories page | Number of categories after reset = total of categories |
