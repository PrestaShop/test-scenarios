---
title: "BO - Modules - Alerts : Install/Uninstall module"
weight: 3
---

# BO - Modules - Alerts : Install/Uninstall module
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7637
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/07_modules/01_moduleManager/02_alerts/03_installUninstallModule.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/modules

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to back office -> Modules -> Module manager>Alerts | The module notifications  page should be displayed . |
| Choose one of the modules to configure ->Click on uninstall" and confirm the uninstall message by clicking on "Yes uninstall it " | A message should be displayed in green : "Uninstall action on module ps_checkpayment succeeded." |
