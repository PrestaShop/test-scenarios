---
title: "BO - Customers - Addresses - Help card on addresses page"
weight: 3
---

# BO - Customers - Addresses - Help card on addresses page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7621
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/04_customers/02_addresses/05_helpCard.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/sell/customers/adresses

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Customers > Addresses page | The Addresses page is well displayed |
| Click on Help | The documentation modal is opened in English |
| Close the modal | The modal is well closed |
