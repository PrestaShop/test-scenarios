---
title: "FO - Product page - Product page : Add to cart"
weight: 13
---

# FO - Product page - Product page : Add to cart
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-8281
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/FO/hummingbird/09_productPage/02_productPage/01_addToCart.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to FO > Open an existing product | The page of the product is well displayed |
| Set quantity to 5 | The quantity value is updated |
| Click on the button "Add to cart" | The modal is well displayed.<br><br>You will see :<br> * "Product successfully added to your shopping cart" message<br> * Recap of your cart (Quantity, subtotal, shipping, Total(tax incl.) |
| Click on Continue Shopping button | The modal is gone and the product page is displayed |
| Go to your Homepage > Click on the Quick view button for another product | The pop-up of the product is well displayed |
| Set quantity to 300 > Click Add to cart | The modal is well displayed when adding a product to cart and a successful message "Product successfully added to your shopping cart" is displayed with the quantity chosen. |
| Close the modal > Click on the button with the icon Add to cart for the product Hummingbird printed sweater | The modal is well displayed.<br><br>You will see :<br><br>"Product successfully added to your shopping cart" message<br>Recap of your cart (Quantity, subtotal, shipping, Total(tax incl.) |
| Click on the button Proceed to checkout | The Shopping cart page is well displayed |
| Click on Remove action button | The product is deleted from the cart. |
