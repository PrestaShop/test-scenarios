---
title: "BO - Catalog - Files : Help card on files page"
weight: 3
---

# BO - Catalog - Files : Help card on files page
## Details
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-8037
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/06_files/04_helpCard.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/catalog/files

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Catalog > Files page | The Files page is well displayed |
| Click on Help | The documentation modal is opened in English |
| Close the modal | The modal is well closed |
