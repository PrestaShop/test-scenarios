---
title: "BO - Shop Parameters - General : Enable/Disable display suppliers"
weight: 1
---

# BO - Shop Parameters - General : Enable/Disable display suppliers
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7740
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/01_general/general/08_enableDisableSuppliers.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/general/general

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop Parameters -> General | Page title contains 'Preferences' |
| Enable Display suppliers > Save | Message Successful update is displayed |
| Go to BO > Catalog > Brands & Suppliers > Tab Suppliers | Page title contains 'Suppliers'<br><br>Blue alert is displayed : "The display of your suppliers is enabled on your store. Go to [Shop Parameters > General|http://develop:8888/admin-dev/index.php/configure/shop/preferences/preferences?_token=UypSSVWK9eBBg2AxKgciu-VKCtumCmAl_0o4KRg2ygU] to edit settings." |
| Go to FO > Scroll down to the footer > Click on Sitemap > Click on Suppliers | Suppliers page is displayed |
| Go to BO > Shop Parameters > General > Disable option Display suppliers > Save | Message Successful update is displayed |
| Go to BO > Catalog > Brands & Suppliers > Tab Suppliers | Page title contains 'Suppliers'<br><br>Blue alert is displayed : "The display of your suppliers is disabled on your store. Go to [Shop Parameters > General|http://develop:8888/admin-dev/index.php/configure/shop/preferences/preferences?_token=UypSSVWK9eBBg2AxKgciu-VKCtumCmAl_0o4KRg2ygU] to edit settings." |
| Go to FO > Scroll down to the footer > Click on Sitemap | See that Suppliers link is not displayed |
