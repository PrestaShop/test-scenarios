---
title: "BO - Catalog - Brands & Suppliers : Help card on Suppliers page"
weight: 4
---

# BO - Catalog - Brands & Suppliers : Help card on Suppliers page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7590
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/05_brandsAndSuppliers/suppliers/03_helpCard.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/catalog/brands-and-suppliers/view-supplier

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Catalog > Brands & Suppliers > Suppliers page | The Suppliers page is well displayed |
| Click on Help | The documentation modal is opened in English |
| Close the modal OR Click on the Help button again | The modal is well closed |
