---
title: "BO - Advanced Parameters - Administration : Check general options"
weight: 1
---

# BO - Advanced Parameters - Administration : Check general options
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7829
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/14_advancedParameters/03_administration/01_general.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/advanced-parameters/administration

## Steps
| Step Description | Expected result |
| ----- | ----- |
| With a fresh install<br><br>BO > Advanced Parameters > Administration > General | The page should display correctly |
| Click on the switch button "Check the cookie's IP address | The switch button must be on No |
| Click to "Save" | "Update successful" notification |
| Click on the switch button "Check the cookie's IP address | The switch button must be on Yes |
| Click to "Save" | "Update successful" notification |
| Modify the Lifetime of front office cookies<br><br>And click to Save | "Update successful" notification<br><br>Lifetime of front office cookies = 500 hours |
| Modify the Lifetime of back office cookies<br><br>And click to Save | "Update successful" notification<br><br>Lifetime of back office cookies = 500 hours |
| Change Cookie SameSite to Strict<br><br>Click to Save | "Update successful"<br><br>Cookie SameSite = Strict |
| Change Cookie SameSite to None<br><br>Click to Save | "The SameSite=None is only available in secure mode"<br><br>Cookie SameSite = Strict |
| Change Cookie SameSite to Lax<br><br>Click to Save | "Update successful"<br><br>Cookie SameSite = Lax |
