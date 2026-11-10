# HA List Manager

**English** · [Deutsch](Home-DE)

Shopping lists, household inventory and to-do lists inside Home Assistant.

HA List Manager combines a shared product database, an administration panel and dashboard cards. Keep track of what you need to buy, what you have in stock and what needs doing, with a separate workflow for each.

> **Beta:** HA List Manager is available for testing before the stable 1.0.0 release. Follow the [HACS installation guide](https://github.com/Nisbo/ha-list-manager#install-with-hacs). Use the HACS version picker when choosing a specific beta. Back up Home Assistant and important data before testing. Features marked with a version number apply from that version; screenshots and instructions may evolve during the beta.

## One manager, three workflows

![Complete Inventory, Shopping and To-do cards with neutral English example data](images/en/home-cards.png)

*Pantry stores stock, Groceries records purchases, and Household tasks contains work to do. The examples use Milk, Bread and Clean the fridge.*

- **Shopping:** Add products or free-text items, select categories and labels, change quantities and mark purchases complete. Save frequently used items to the product database when needed.
- **Inventory:** Track stock and minimum quantities, book items in or out, undo mistakes, group interchangeable products and optionally transfer replenishment requests to a shopping list.
- **To-do:** Manage tasks, categories, labels, due dates and repeat intervals. Tasks do not require product records or barcodes.

The administration panel also provides scanner configuration, list-specific script connections, notifications and database backups. Bring! can be connected as an external shopping-list provider.

**Alexa lists (extended in 1.0.0b11):** Connect an existing Alexa Devices list to one local shopping list. **One Way – recommended** imports entries and deletes their Alexa sources after success by default. The optional **Linked lists – experimental** mode synchronizes linked items, with explicit completion/deletion rules and optional quantity consolidation. Number/unit recognition and exact product matching can be tested without Amazon. See [Alexa Shopping Input](Alexa).

**Free item names (from 1.0.0b11):** An optional backend-list setting capitalizes the first letter when creating or editing free shopping/task names. It is off by default; enabling it does not retroactively rename entries or alter linked product names. See [list options](Shopping-Lists#capitalize-free-item-names).

**Label grouping (from 1.0.0b4):** Optionally switch any list card between category and label sections. An entry can appear under several labels while its quantity, completion and edits stay shared. See the [label guide](Labels#group-by-labels) and [worked example](Categories-and-Labels-Example).

**Category/label pickers and messages (from 1.0.0b7):** Open a drop-down or a searchable chip popup directly from the field. Select one category or several labels, then save the form. Card feedback can be closed with its X. See [Categories](Categories#select-a-category-on-an-entry), [Labels](Labels#assign-labels) and [Messages](Concepts#dismiss-a-message).

**Entity history:** Long-term entity history with its own dashboard card, separate from the three list workflows. See the [backend archive guide](Entity-History) and [History Card guide](Entity-History-Card) for its controls and limitations.

## Who can use it?

**Normal signed-in Home Assistant users can operate all three list cards**, including everyday actions and live updates.

**The entire administration panel is for administrators only.** Admins create and configure lists, maintain shared definitions, configure scanners and notification destinations, assign scripts and manage backups. See [Permissions](Backend-Settings#permissions).

Cards and administration use the same backend data. Adding a second card for Groceries does not create another shopping list. Buying Milk does not automatically book it into Pantry, and deleting a shopping entry does not delete its product record.

## Start here

| Page | What you will learn |
| --- | --- |
| [Quick Start](Quick-Start) | Create your first lists, add an inventory product and connect dashboard cards. |
| [Concepts](Concepts) | How products, lists, categories, labels and dynamic categories work together. |
| [Products](Products) | Create or reuse products, understand EAN lookup and keep product details separate from stock. |
| [Shopping Lists](Shopping-Lists) | Configure backend options, manage purchases, save products and use Bring!, sharing and PDF export. |
| [Alexa Shopping Input](Alexa) | Choose recommended One Way or experimental linked lists, recognize counts/units, optionally match products and test without changing data. |
| [Inventory](Inventory) | Book stock, undo mistakes, group variants and configure automatic or manual replenishment. |
| [To-do Lists](To-do-Lists) | Manage tasks, due dates, repeat actions, filters and reusable templates, including backend options. |
| [Script Connection](Script-Connection) | Select events, pass list data to a Home Assistant script and try notification or speech examples. |
| [Scanners](Scanners) | Configure device routes, switch QR modes, review pending scans and understand simulation. |
| [Notifications](Notifications) | Configure destinations, manual sharing, automatic event batches, delays and delivery formats. |
| [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes) | Manage item shortcuts, task templates, ingredient sets and Tandoor recipes. |
| [Backend Settings](Backend-Settings) | Find administration sections, permissions, central settings, favorites and statistics. |
| [Entity History](Entity-History) | Track HA entities, import history and correct, hide or delete measurements. |
| [Entity History Card](Entity-History-Card) | Configure up to five entities, point connections, reference lines, filters and the legend. |
| [Backup and Restore](Backup-and-Restore) | Create, upload and download snapshots; understand restoration, safety copies and HA backups. |
| [Import from the Original Card](Data-Import) | Copy shopping, To-do or inventory data into new lists, optionally import inventory EAN products, and review categories, chips and import notes. |
| [Categories](Categories) | Choose scopes, resolve equal names and save dynamic categories permanently. |
| [Labels](Labels) | Add properties to products and entries, with scope, icons and colors. |
| [Worked example](Categories-and-Labels-Example) | Follow Milk through product defaults, inventory, shopping and a dynamic category. |

## Documentation languages

All guides are available in **English and German**, each with screenshots from the matching interface language. Use the language links at the top to switch to the same topic. List and product names are neutral example data, not automatically translated interface text.

**Next:** [Follow the Quick Start](Quick-Start) or [understand the concepts](Concepts).
