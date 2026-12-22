---
title: "BO - Modules - Module Manager : Enable/Disable module"
weight: 10
---

# BO - Modules - Module Manager : Enable/Disable module
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7630
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/07_modules/01_moduleManager/01_modules/04_enableDisableModule.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/modules

## Steps
| Step Description | Expected result |
| ----- | ----- |
| If the searched module is already *Enabled* > click on the button Disable > confirm the displayed pop-up | A success message contains "Disable action"  should be appear |
| If the searched module is  already *Disabled* > click on the button Enable | A success message contains "Enable action"  should be appear |
| Click on the drop-down button | A list of action should be available |
| Choose the action Disable Mobile | A success message contain "Disable mobile"  should be appear |
| Click on the drop-down button > click on the action Enable mobile | A success message contains "Enable mobile"  should be appear |
| Login in BO | Dashboarb page should be displayed |
| Go to modules manager page | The page title should contains 'Module manager' |
| Set the name of a module in the search bar > click on the search button | The searched module should be displayed  ( only one result should be exist contains the searched module name  ) |
