---
title: "BO - Payment - Preferences : Configure currency restrictions"
weight: 2
---

# BO - Payment - Preferences : Configure currency restrictions
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7689
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/10_payment/02_preferences/01_currencyRestrictions.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/improve/payment/preferences

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > International > Localization > Currencies > Add new currency > Select an existing currency (Azerbaijani Manat (AZN)) > Save | Successful creation message is displayed |
| Go to BO > Payment > Preferences > Block Currency restrictions | Currency restrictions block is displayed<br><br>Currency Euro is checked<br><br>See Azerbaijani Manat (AZN) is available and not checked |
| Go to FO > Change Currency to Azerbaijani Manat (AZN) > Add product to cart > Proceed to checkout | In Step 4 - Payment, See alert : Unfortunately, there is no payment method available. |
| Go back to BO > Payment > Preferences > Check Bank Transfer for Azerbaijani Manat (AZN) > Save | Message Successful update is displayed |
| Go back to FO > Refresh > Check Pay by bank wire | Order can be placed |
| Go back to BO > Payment > Preferences > Uncheck Bank Transfer and COD for Euro | Message Successful update is displayed |
| Go back to Homepage FO > Change currency to Euro > Add product to cart > Proceed to checkout Until Step 4 | In step 4, only Payment by check is available |
| Go back to BO > Check all boxed to make all currency available for every payment > Save | Message Successful update is displayed |
