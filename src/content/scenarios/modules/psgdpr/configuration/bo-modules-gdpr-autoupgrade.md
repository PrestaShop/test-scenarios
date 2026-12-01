---
title: "BO - Modules - GDPR - Autoupgrade"
weight: 5
---

# BO - Modules - GDPR - Autoupgrade
## Details
* **Status** : To be automated
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-8339

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Install PS 8.1.1 | PS 8.1.1 in installed |
| Go to BO > Modules > Modules manager > Search psgdpr > Configure | psgdpr module configuration page is displayed |
| Tab 2 Personal data management > Search customer | customer displayed |
| Download invoices | Invoices have been successfully downloaded. |
| Upgrade your shop to PS 8.1.2 with autoupgrade module | Upgrade successful |
| Go to BO > Modules > Modules manager > Search psgdpr > Configure | See that the configuration has not been reset |
| Tab 2 Personal data management > Search customer | customer displayed |
| Download invoices | Invoices have been successfully downloaded. |
| Check both invoices | They are the same |
| Go back to your autoupgrade module > Rollback to previous version | PS 8.1.1 is back |
| Go to BO > Modules > Modules manager > Search psgdpr > Configure | See that the configuration has not been reset |
