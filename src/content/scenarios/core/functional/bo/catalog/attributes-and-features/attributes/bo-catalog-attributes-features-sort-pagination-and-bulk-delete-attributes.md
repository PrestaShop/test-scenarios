---
title: "BO - Catalog - Attributes & Features : Sort, pagination and bulk delete attributes"
weight: 3
---

# BO - Catalog - Attributes & Features : Sort, pagination and bulk delete attributes
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7571
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/03_catalog/04_attributesAndFeatures/01_attributes/attributes/02_sortPaginationAndBulkDelete.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Catalog > Attributes page | The Attributes page well displayed |
| Sort by ID desc | The list is well sorted by id_attribute desc (3->2->1) |
| Sort by name asc | The list is sorted by name asc (a->b->c) |
| Sort by name desc | The list is sorted by name desc (c->b->a) |
| Sort by Position asc | The list is sorted by position asc (1->2->3) |
| Sort by ID asc | The list is sorted by ID asc (1->2->3) |
| Change Display items to 20 | There are two pages |
| Click on Next | The Second page is displayed |
| Click on Previous | The first page is displayed |
| Change Display items to 50 | Pagination = 1 |
| Delete the Created attributes by bulk actions | Attributes are well deleted |
