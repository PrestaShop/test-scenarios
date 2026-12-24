---
title: "BO - Advanced Parameters - Team : Help card in Employee page"
weight: 3
---

# BO - Advanced Parameters - Team : Help card in Employee page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7843
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/14_advancedParameters/06_team/employees/04_helpCard.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/advanced-parameters/team-employees

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Advanced Parameters > Team > Employee page | The employee page is well displayed |
| Click on the Help button | The help side bar is well displayed and the document is displayed in the English language |
| Close the panel by clicking the Help button again | Help Panel is closed |
