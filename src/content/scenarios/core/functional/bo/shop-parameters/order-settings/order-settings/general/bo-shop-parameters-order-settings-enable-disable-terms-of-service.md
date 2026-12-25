---
title: "BO - Shop Parameters - Order Settings : Enable/Disable terms of service"
weight: 6
---

# BO - Shop Parameters - Order Settings : Enable/Disable terms of service
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7756
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/13_shopParameters/02_orderSettings/01_orderSettings/general/07_termsOfService.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/configure/shop-paramaters/order-settings/order-settings

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Shop Parameters > Order Settings > Disable "Terms of service" > Save | Terms of service = NO<br><br>Page for terms and conditions = None<br><br>Alert "Update successful" appears |
| Go to FO > Add product to cart > Proceed to checkout | Step 4 : no terms & conditions is requested to pursue order<br><br>Place order button can be clicked |
| Go to BO > Shop Parameters > Enable Terms of service > Save | Alert "Assign a valid page if you want it to be read." is displayed |
| Enable Terms of service > Choose Page for terms and conditions to display > Save | Message "Update successful" appears |
| Go to FO > Add product to cart > Proceed to checkout | At Step 4, a check need to be done in order to place the order<br><br>"I agree to the [terms of service|http://ps178:8888/en/content/3-terms-and-conditions-of-use] and will adhere to them unconditionally." |
| Click button Place Order | The button is grayed out and can't be clicked |
| Go to BO > Design > Pages > Add a new page > Fill fields > Save | New page is created<br><br>Message "Successful creation." |
| Go to BO > Shop Parameters > Order Settings > in dropdown of Page for terms and conditions, choose newly created page > Save | Message "Update successful" appears |
| Go to FO > Add a product to cart > Checkout until step 4 - Payment > Click link "Terms of service" | Popup opens with content of page "terms" |
| Close the popup > Tick the bock > Click Place Order button | Order is now confirmed |
