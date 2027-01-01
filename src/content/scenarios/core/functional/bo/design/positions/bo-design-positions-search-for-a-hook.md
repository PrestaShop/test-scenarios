---
title: "BO - Design - Positions : Search for a hook"
weight: 5
---

# BO - Design - Positions : Search for a hook
## Details
* **Component** : Core
* **Status** : Automated
* **Automated on** : 1.7.8.x, 8.0.x, 8.1.x, 9.0.x, 9.1.x, 9.2.x, 9.3.x
* **Scenario** : https://prestashop-jira.atlassian.net/browse/TEST-7669
* **Test** : https://github.com/PrestaShop/PrestaShop/tree/develop/tests/UI/campaigns/functional/BO/08_design/05_positions/03_searchHook.ts
* **Specification** : https://docs.prestashop-project.org/functional-documentation/functional-documentation/ux-ui/back-office/improve/design/positions

## Steps
| Step Description | Expected result |
| ----- | ----- |
| Go to BO > Design > Positions | Positions Page is displayed |
| In Search for a hook field > Search for displayAttributeGroupForm | Hook displayAttributeGroupForm is displayed and highlighted |
| In Search for a hook field > Search for displayhelloworld | Nothing is displayed |
| Delete everything in the search hook field | All hooks are displayed |
