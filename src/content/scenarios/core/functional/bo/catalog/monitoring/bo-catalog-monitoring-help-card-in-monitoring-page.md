---
title: "BO - Catalog - Monitoring : Help card in monitoring page"
weight: 4
---

# BO - Catalog - Monitoring : Help card in monitoring page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7570
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/03_monitoring/03_helpCard.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/catalog/monitoring

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Catalog > Monitoring page | The monitoring page is displayed |
| Open the help sidebar | The help sidebar is opened successfully<br>The document language is English |
| Close the help sidebar | The help sidebar is closed successfully |
