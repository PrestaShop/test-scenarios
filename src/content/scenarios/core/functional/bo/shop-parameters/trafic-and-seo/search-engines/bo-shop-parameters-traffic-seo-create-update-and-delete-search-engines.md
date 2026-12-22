---
title: "BO - Shop Parameters - Traffic & SEO : Create, update and delete search engines"
weight: 2
---

# BO - Shop Parameters - Traffic & SEO : Create, update and delete search engines
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7811
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/06_trafficAndSeo/02_searchEngines/02_CRUDSearchEngines.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/traffic-and-seo

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO - Shop Parameters - Traffic and SEO - Search Engines | Search Engines Page is displayed |
| Click on "Add new search engine" | New search engine Page displayed |
| Fill all information and click on save | Successful creation notification |
| click to Edit | Edit: new test Page displayed |
| Modify all information and click on save | Successful update notification<br><br>ID: 39/Server: new test to delete/GET variable: testx |
| click on "..." > "Delete" | h4. Delete selection<br>Are you sure you want to delete the selected item(s)?<br><br>Modal displayed |
| Click on Delete | Successful deletion notification<br><br>ID 39 deleted |
