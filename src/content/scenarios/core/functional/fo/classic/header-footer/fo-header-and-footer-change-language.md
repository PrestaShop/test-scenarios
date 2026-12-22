---
title: "FO - Header and Footer : Change language"
weight: 1
---

# FO - Header and Footer : Change language
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7878
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/FO/classic/02_headerAndFooter/04_changeLanguage.ts

## Steps
| Step Description | Expected result |
| ----- | ----- |
| *Case 1: Disable french language <br><br>Go to FO | You will not see the link to change language in the header |
| *Case 2: Enable french language<br><br>Go to FO > Change language from EN to XX language from the list in the header | The page changed to XX language<br><br>The url has the /xx/ |
| Switch back to EN | FO is now in English<br><br>URL has /en/ at the end |
