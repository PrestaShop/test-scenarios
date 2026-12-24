---
title: "BO - Shop Parameters - Contact : Enable/Disable/Delete with Bulk Actions store"
weight: 2
---

# BO - Shop Parameters - Contact : Enable/Disable/Delete with Bulk Actions store
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7797
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/05_contact/02_stores/03_bulkActionsStores.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/contacts/add-or-edit-stores

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop parameters > Contacts > Stores Tab | Stores page is well displayed |
| Create 2 Stores using the following test | Number of stores after creation = total of stores + 2 |
| Check the 2 newly created Stores > Bulk actions > Disable  selection | Message The status has been successfully updated.<br><br>Number of stores after creation = total of stores + 2 |
| Check the 2 newly created Stores > Bulk actions > Enable  selection | Message The status has been successfully updated.<br><br>Number of stores after creation = total of stores + 2 |
| Check the 2 newly created Stores > Bulk actions > Delete  selected | Message The selection has been successfully deleted is displayed<br><br>Number of stores after deletion = original total of stores |
