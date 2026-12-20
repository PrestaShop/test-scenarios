---
title: "BO - Catalog - Attributes & Features : Filter features table"
weight: 3
---

# BO - Catalog - Attributes & Features : Filter features table
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7574
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/04_attributesAndFeatures/02_features/features/01_filterFeatures.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/catalog/attributes-and-features/features/features-list-page

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Catalog > Attributes & Features > Features page | The Features page is well displayed |
| Reset all Filters | Number Features = Total Features |
| Filter by ID | Number Features < Total Features and the list contains the searched ID |
| Reset all Filters | Number Features = Total Features |
| Filter by Name | Number Features < Total Features and the list contains the searched Name |
| Reset all Filters | Number Features = Total Features |
| Filter by Position | Number Features < Total Features and the list contains the searched Position |
| Reset all Filters | Number Features = Total Features |
