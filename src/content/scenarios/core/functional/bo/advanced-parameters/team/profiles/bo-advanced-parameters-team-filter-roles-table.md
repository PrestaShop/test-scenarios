---
title: "BO - Advanced Parameters - Team : Filter roles table"
weight: 3
---

# BO - Advanced Parameters - Team : Filter roles table
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7842
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/14_advancedParameters/06_team/roles/01_filterRoles.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/advanced-parameters/team-employees/profiles

## Steps
| Step Description | Expected result |
| ----- | ----- |
| go to 'Advanced parameters > Team > Roles page | title contains 'Role' |
| reset filter | Total of Roles after reset = Total of Roles |
| Filter by id_Role<br>value 4" | Number of Roles < Total of Roles<br>all rows column 'id_role' contains '4' |
| reset filter | Total of Roles after reset = Total of Roles |
| Filter by name<br>value Logistician" | Number of Roles < Total of Roles<br>all rows column 'name' contains 'Logistician' |
| reset filter | Total of Roles after reset = Total of Roles |
