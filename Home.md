# HA List Manager

**English** · [Deutsch](Home-DE)

Shopping lists, household inventory, to-do lists and link lists inside Home Assistant.

HA List Manager combines a shared product database, an administration panel and dashboard cards. Keep track of what you need to buy, what you have in stock and what needs doing, with a separate workflow for each.

This wiki covers **HA List Manager 1.1.0** and marks features that require a **1.2.0 beta**. Follow the [Marketplace installation guide](https://github.com/Nisbo/ha-list-manager#installation), then continue with [Quick Start](Quick-Start).

## List workflows

![Complete Inventory, Shopping and To-do cards with neutral English example data](images/en/home-cards.png)

*Pantry stores stock, Groceries records purchases, and Household tasks contains work to do. The examples use Milk, Bread and Clean the fridge.*

- **Shopping:** Add products or free-text items, select categories and labels, change quantities and mark purchases complete. Save frequently used items to the product database when needed.
- **Inventory:** Track stock and minimum quantities, book items in or out, undo mistakes, group interchangeable products and optionally transfer replenishment requests to a shopping list.
- **To-do:** Manage tasks, categories, labels, due dates and repeat intervals. Tasks do not require product records or barcodes.

- **Link lists (1.2.0b3):** Keep website and Home Assistant shortcuts in a dashboard card or the HA sidebar. See [Link Lists](Link-Lists).

The administration panel also provides scanner configuration, list-specific script connections, notifications and database backups. Bring! can be connected as an external shopping-list provider.

**Alexa lists:** Start with **Alexa input – recommended** to import and delete successful source entries. **Sync linked items** synchronizes linked status/deletion and optional quantities; **Sync including new local items** also sends future new local items to Alexa. Aliases map several full expressions to a product or replacement name. Status, recognition rules and a read-only Test have their own tabs. See [Alexa](Alexa) and its [flow diagrams](Alexa-Flow).

**Free item names:** An optional backend-list setting capitalizes the first letter when creating or editing free shopping/task names. It is off by default; enabling it does not retroactively rename entries or alter linked product names. See [list options](Shopping-Lists#capitalize-free-item-names).

**Label grouping:** Optionally switch any list card between category and label sections. An entry can appear under several labels while its quantity, completion and edits stay shared. See the [label guide](Labels#group-by-labels) and [worked example](Categories-and-Labels-Example).

**Category/label pickers and messages:** Open a drop-down or a searchable chip popup directly from the field. Select one category or several labels, then save the form. Card feedback can be closed with its X. See [Categories](Categories#select-a-category-on-an-entry), [Labels](Labels#assign-labels) and [Messages](Concepts#dismiss-a-message).

**Entity history:** Long-term entity history with its own dashboard card, separate from the list workflows. See the [backend archive guide](Entity-History) and [History Card guide](Entity-History-Card) for its controls and limitations.

## Who can use it?

**Normal signed-in Home Assistant users can operate the list cards**, including everyday actions and live updates.

**The entire administration panel is for administrators only.** Admins create and configure lists, maintain shared definitions, configure scanners and notification destinations, assign scripts and manage backups. See [Permissions](Backend-Settings#permissions).

Cards and administration use the same backend data. Adding a second card for Groceries does not create another shopping list. Buying Milk does not automatically book it into Pantry, and deleting a shopping entry does not delete its product record.

## Start here

| Page | What you will learn |
| --- | --- |
| [Quick Start](Quick-Start) | Create your first lists, add an inventory product and connect dashboard cards. |
| [Concepts](Concepts) | How products, lists, categories, labels and dynamic categories work together. |
| [Products](Products) | Create or reuse products, understand EAN lookup and keep product details separate from stock. |
| [Shopping Lists](Shopping-Lists) | Configure backend options, manage purchases, save products and use Bring!, sharing and PDF export. |
| [Alexa Shopping Input](Alexa) | Three modes, aliases, counts/units, optional products, status/review and read-only testing; [flow diagrams](Alexa-Flow). |
| [Inventory](Inventory) | Book stock, undo mistakes, group variants and configure automatic or manual replenishment. |
| [To-do Lists](To-do-Lists) | Manage tasks, due dates, repeat actions, filters and reusable templates, including backend options. |
| [Link Lists](Link-Lists) | Save websites and HA shortcuts, create search links and configure the sidebar and manual checks. |
| [Script Connection](Script-Connection) | Select events, pass list data to a Home Assistant script and try notification or speech examples. |
| [Scanners](Scanners) | Configure device routes, switch QR modes, review pending scans and understand simulation. |
| [Notifications](Notifications) | Configure destinations, manual sharing, automatic event batches, delays and delivery formats. |
| [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes) | Manage item shortcuts, task templates, ingredient sets and Tandoor recipes. |
| [Backend Settings](Backend-Settings) | Find administration sections, permissions, central settings, favorites and statistics. |
| [Entity History](Entity-History) | Track HA entities, import history and correct, hide or delete measurements. |
| [Entity History Card](Entity-History-Card) | Configure up to five entities, point connections, reference lines, filters and the legend. |
| [Watchlist](Watchlist) | Manage movies and TV shows, find streaming offers, and run TV scripts. |
| [TV Guide](TV-Guide) | XMLTV feeds, station order, search, favorites, TV destinations, and station mappings. |
| [TV Remote](TV-Remote) | Switch stations from the dashboard, control power, and use extra buttons. |
| [Backup and Restore](Backup-and-Restore) | Create, upload and download snapshots; understand restoration, safety copies and HA backups. |
| [Import from the Original Card](Data-Import) | Copy shopping, To-do or inventory data into new lists, optionally import inventory EAN products, and review categories, chips and import notes. |
| [Categories](Categories) | Choose scopes, resolve equal names and save dynamic categories permanently. |
| [Labels](Labels) | Add properties to products and entries, with scope, icons and colors. |
| [Worked example](Categories-and-Labels-Example) | Follow Milk through product defaults, inventory, shopping and a dynamic category. |

## Documentation languages

All guides are available in **English and German**. Use the language links at the top to switch to the same topic. Screenshots are localized where both versions are available.

**Next:** [Follow the Quick Start](Quick-Start) or [understand the concepts](Concepts).
