---
title: "BO - International - Languages : Bulk disable, enable and delete languages"
weight: 6
---

# BO - International - Languages : Bulk disable, enable and delete languages
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.7.x, 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7702
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/11_international/01_localization/02_languages/03_bulkActionsLanguages.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/improve/international/localization/languages

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to International -> Localization -> languages page | page title contains 'Languages' |
| Reset filters | Total of products > 0 |
| Go to add new language page | Page title contains 'Add new' |
| Create new language : | Successful message is displayed<br>number of languages = total of languages + 1 |
| Go to add new language page | Page title contains 'Add new' |
| Create new language : | Successful message is displayed<br>number of languages = total of languages + 2 |
| filter languages by name 'languageToDelete' | 2 languages created are in list |
| disable languages by bulk actions | All languages are disabled |
| enable languages by bulk actions | All languages are enabled |
| delete languages by bulk actions | All languages are deleted |
| reset filters | number of languages = total of languages |
