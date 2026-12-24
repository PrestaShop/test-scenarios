---
title: "FO - Login : Login in FO"
weight: 4
---

# FO - Login : Login in FO
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-8205
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/FO/hummingbird/01_login/02_login.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Click on "Sign In" link button > Enter a wrong email + password combination > Click on "Sign In" button | * An error message "Authentication failed". is displayed<br> * You can't log in |
| Enter your email + password with demo account > Click on "Show" | Password is displayed clearly |
| Click on "Sign in" button | * You are now logged into your customer account<br> * Home page is displayed |
