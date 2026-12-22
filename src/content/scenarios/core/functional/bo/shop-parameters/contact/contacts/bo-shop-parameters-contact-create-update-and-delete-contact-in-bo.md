---
title: "BO - Shop Parameters - Contact : Create, Update and Delete contact in BO"
weight: 3
---

# BO - Shop Parameters - Contact : Create, Update and Delete contact in BO
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7793
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/05_contact/01_contacts/02_CRUDContact.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/contacts/add-edit-contact

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop parameters > Contacts > Contacts tab | Contacts page is well displayed |
| Click Add new contact button | Page title contains 'Add new:' |
| Create contact<br>(faker data) | Message Successful creation is displayed<br><br>Number of contacts after creation = total of contacts + 1 |
| Filter list by email with latest email of created contact | Contact is displayed in list |
| Click on the pen to edit the contact | Page title contains 'Edit:' |
| Update contact<br>(faker data) | Message Successful update is displayed<br><br>Number of contacts after creation = total of contacts + 1<br><br>Filtered contact in list is still displayed with updated data |
| Click 3-dot button > Delete > Delete | Message Successful deletion is displayed<br><br>No records found is displayed in list |
| Click on Reset | All original contacts are displayed |
