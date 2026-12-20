---
title: "FO - Header and Footer : Check links in footer page"
weight: 1
---

# FO - Header and Footer : Check links in footer page
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7881
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/FO/classic/02_headerAndFooter/02_checkLinksInFooter.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to FO > Go to footer | * See 4 blocks :<br> ** Products<br> ** Our company<br> ** Your account<br> ** Store Information<br> * See also Copyright link at the bottom of the footer: "© XXXX - Ecommerce software by PrestaShop™ " link" |
| Go to footer >  Products block > click on all links | * "Prices drop" link redirects to "Prices drop" category page<br> * "New products" link redirects to "New products" category page<br> * "Best sales" link redirects to "Best sellers" category page |
| Go to footer > Our company block > click on all links | * "Delivery" link redirects to "Delivery" page<br> * "Legal notice" link redirects to "Legal notice" page<br> * "Terms and conditions of use" link redirects to "Terms and conditions of use" page<br> * "About us" link redirects to "About us" page<br> * "Secure payment" link redirects to "Secure payment" page<br> * "Contact us" link redirects to "Contact us" page<br> * "Sitemap" link redirects to "Sitemap" page<br> * "Stores" link redirects to "Stores" page |
| *Case 1: you are logged into your customer account created from the pre-condition step*<br><br>Go to footer > Our your account block > click on all links | * "Information" link redirects to "Your personal information" page<br> * "Add first address" link redirects to "New address" page<br> * "Orders" link redirects to "Order history" page<br> * "Credit slips" link redirects to "Credit slips" page<br> * "Wishlist" link redirects to "My wishlists" page<br> * "My alerts" link redirects to "My alerts" page<br> * "Sign out" link logged out of your customer account created from the pre-condition step & redirect to "Log in your account" page |
| *Case 2: you are not logged in*<br><br>Go to footer > Our your account block > click on all links | * "Order tracking" link redirects to "Guest order tracking" page<br> * "Sign in" link redirects to "Log in to your account" page<br> * "Create account" link redirects to "Create an account" page<br> * "My alerts" link redirects to "Log in to your account" page |
| *Case 3: you are logged in a customer account with saved addresses into your account*<br><br>Go to footer > Our your account block > click on all links | * "Information" link redirects to "Your personal information" page<br> * "Addresses" link redirects to "New address" page<br> * "Orders" link redirects to "Order history" page<br> * "Credit slips" link redirects to "Credit slips" page<br> * "Wishlist" link redirects to "My wishlists" page<br> * "My alerts" link redirects to "My alerts" page<br> * "Sign out" link logged out of your customer account created from the pre-condition step & redirect to "Log in your account" page |
| Go to footer > Store information block > Click on the email address | You will be able to send a direct email |
| Click on the copyright "© XXXX - Ecommerce software by PrestaShop™ " link | A new tab is displayed with home page of prestashop.com website |
| Go to BO > Customers list page & delete the customer created in the pre-condition | The alert "Successful deletion." is well displayed |
