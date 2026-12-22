---
title: "BO - Shipping"
weight: 12
---

# BO - Shipping
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-8424
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/audit/BO/09_shipping.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Dashboard page | The dashboard page is displayed<br><br>No JS errors are triggered |
| Go to Shipping > Carriers | The Carriers page is displayed<br><br>No JS errors are triggered |
| Click on Add new carrier | The Add new Carriers page is displayed<br><br>No JS errors are triggered |
| Go back to Shipping > Carriers page<br><br>Click to the first row on Edit button | The Edit Carriers page is displayed<br><br>No JS errors are triggered |
| Go to Shipping > Preferences page | The Carriers Preferences page is displayed<br><br>No JS errors are triggered |
