---
title: "Mail alerts module - Enable/Disable send a verification email after subscription"
weight: 14
---

# Mail alerts module - Enable/Disable send a verification email after subscription
## Details
* **Component** : ps_emailsubscription
* **Status** : Automated
* **Automated on** : 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7433
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/modules/21_ps_emailsubscription/02_configuration/01_checkVerificationEmail.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Modules > Search ps_emailsubscription > Configure | Configure page of ps_emailsubscription module is displayed |
| Enable option _Would you like to send a verification email after subscription?_ > Save | Message Settings updated is displayed |
| Click View my store > Scroll down to Get our latest news and special sales > Add your email address > Click Subscribe | Alert _A verification email has been sent. Please check your inbox._ is displayed<br><br>An email is sent to test@prestashop.com with title "Email verification" |
| Go back to BO > ps_emailsubscription Configure page > Disable the first option _Would you like to send a verification email after subscription?_ > Save | Message Settings updated is displayed |
| Click View my store > Scroll down to Get our latest news and special sales > Add your email address > Click Subscribe | Alert _A verification email has been sent. Please check your inbox._ is displayed<br><br>No verification email is sent. |
