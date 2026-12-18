---
title: "BO - Shop Parameters - Customer Settings : Create, update and delete title in BO"
weight: 1
---

# BO - Shop Parameters - Customer Settings : Create, update and delete title in BO
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7788
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/04_customerSettings/03_titles/02_CRUDTitles.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/customers-settings/customer-settings/titles

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop Parameters > Customer Settings > Titles Tab | Title page is displayed |
| Click on Add new social title | Title creation page is displayed |
| Fill all fields > Click on Save | Alert Successful creation is displayed |
| Click on Edit for the last created Title > Edit the Social Title > Edit the Gender > Click on Save | Alert Successful update is displayed |
| For the last 2 created Social titles : Click On Delete with the dropdown > Yes | Alert Successful deletion is displayed |
