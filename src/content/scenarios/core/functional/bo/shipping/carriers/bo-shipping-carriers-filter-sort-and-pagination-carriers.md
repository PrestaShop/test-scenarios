---
title: "BO - Shipping - Carriers : Filter, sort and pagination carriers"
weight: 8
---

# BO - Shipping - Carriers : Filter, sort and pagination carriers
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7683
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/09_shipping/01_carriers/02_filterSortAndPagination.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/improve/shipping/carrier

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO>Shipping > Carriers | the Carriers  page is displayed |
| Reset all filters | All filters are reset. All carriers are displayed |
| Sort carrier by ID desc | carriers are sorted by ID (4 -> 3 -> ...) |
| Sort carrier by ID asc | carriers are sorted by ID (1 -> 2 -> ...) |
| Filter by ID of carrier created | carriers list is filtered by ID<br><br>the ID of the carrier is well displayed on the top |
| Reset all filters | All filters are reset. All carriers are displayed |
| Sort carrier by name desc | carriers are sorted by name  ( z-> y -> ...) |
| Sort carrier by name asc | carriers are sorted by name  ( a-> b -> ...) |
| Filter by name of carrier | carrier  list is filtered<br>carrier listed have "My cheap carrier" in their carrier name |
| Reset all filters | All filters are reset. All carriers are displayed |
| Filter by delay of carrier | carrier  list is filtered<br>carrier listed have "Pick up in-store" in their carrier  delay |
| Reset all filters | All filters are reset. All carriers are displayed |
| Filter by status of carriers | carrier  list is filtered<br>carrier listed have "enabled status  " in their carrier  status |
| Reset all filters | All filters are reset. All carriers are displayed |
| Filter by Free Shipping of carriers | carrier  list is filtered<br>carrier listed have "enabled" in their carrier  Free Shipping |
| Reset all filters | All filters are reset. All carriers are displayed |
| Sort carriers by position desc | carriers are sorted by postion (4->3 -> ...) |
| Sort carriers by position asc | carriers are sorted by position (1->2 -> ...) |
| Filter by Position of carriers | carrier  list is filtered<br>carrier listed have "1" in  carrier position |
| Reset all filters | All filters are reset. All carriers are displayed |
| Carriers created = 11 | Pagination is possible |
| Change Items per page | You got 2 pages |
| Go to page 2 | page 2 displayed<br><br>Only one carrier is displayed |
| Change Items per page | You got 1 pages<br><br>All carriers are displayed |
