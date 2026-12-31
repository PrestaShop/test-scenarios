---
title: "BO - Shop Parameters - Customer Settings : Enable/Disable ask for birth date"
weight: 4
---

# BO - Shop Parameters - Customer Settings : Enable/Disable ask for birth date
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7783
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/04_customerSettings/01_customers/05_askForBirthDate.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/customers-settings/customer-settings

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop Parameters > Customer Settings | See that Ask for birth date option is enabled by default |
| Click View my store > Add any product to your cart > Proceed to checkout | See in Step 1 - Personal Information : Birthdate field is displayed as optional. |
| Add a birthdate > Continue checkout | Message YOUR ORDER IS CONFIRMED |
| Go to BO > Orders > Last order made > Click on view full details in customer card | See the Age element is like : <br>Age<br>XX years old (birth date: 01/01/2000) |
| Go back to BO > Shop Parameters > Customer Settings > Disabled Ask for birth date option > Save | Message Update successful is displayed |
| Click View my store > Add any product to your cart > Proceed to checkout | See checkout process that the Birthdate field is not displayed anymore in Step 1 |
| Continue checkout | Message YOUR ORDER IS CONFIRMED |
| Go to BO > Orders > Last order made > Click on view full details in customer card | See Age element is Unknown |
