---
title: "BO - Shipping - Preferences : Update \'sort carriers by\' and \'Order carriers by\'"
weight: 1
---

# BO - Shipping - Preferences : Update \'sort carriers by\' and \'Order carriers by\'
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7686
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/09_shipping/02_preferences/02_carrierOptions/02_updateCarriersSortOption.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/improve/shipping/preference

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO>Shipping > Preferences | the Preferences  page is displayed |
| Go to  Carrier options> change the sort by and order by<br><br>> click save | An alert "Update successful." is displayed. |
| Go to FO>Cart>shipping method | The order of shipping method is :<br> * Click and collect<br> * My carrier<br> * My cheap carrier<br> * My light carrier |
| Go to  Carrier options> change the sort by and order by<br><br>> click save | An alert "Update successful." is displayed. |
| Go to FO>Cart>shipping method | The order of shipping method is :<br> * My light carrier<br> * My cheap carrier<br> * My carrier<br> * Click and collect |
| Go to  Carrier options> change the sort by and order by<br><br>> click save | An alert "Update successful." is displayed. |
| Go to FO>Cart>shipping method | The order of shipping method is :<br> * My carrier<br> * My cheap carrier<br> * My light carrier<br> * Click and collect |
| Go to  Carrier options> change the sort by and order by<br><br>> click save | An alert "Update successful." is displayed. |
| Go to FO>Cart>shipping method | The order of shipping method is :<br> * Click and collect<br> * My light carrier<br> * My cheap carrier<br> * My carrier |
