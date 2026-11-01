# HA List Manager

Shopping lists, household inventory and to-do lists inside Home Assistant.

HA List Manager combines a shared product database, an administration panel and dashboard cards. Keep track of what you need to buy, what you have in stock and what needs doing — with separate workflows for each.

> **Development preview:** This wiki documents the current development version. The code repository is intentionally still empty; there is no public installation package yet. Screenshots and instructions may change before release.

## Start here

| Page | What you will learn |
| --- | --- |
| [Concepts](Concepts) | How products, lists, categories, labels and dynamic categories work together. |
| [Quick Start](Quick-Start) | Create your first lists, add an inventory product and connect dashboard cards. |
| [Products](Products) | Create or reuse products, understand EAN lookup and keep product details separate from stock. |
| [Shopping Lists](Shopping-Lists) | Configure backend options, manage purchases, save products and understand Bring!, sharing and PDF export. |
| [Inventory](Inventory) | Book stock, undo mistakes, group variants and configure automatic or manual replenishment. |
| [To-do Lists](To-do-Lists) | Configure tasks, due dates, repeat actions, filters and reusable templates, including backend options. |
| [Script Connection](Script-Connection) | Select events, pass list data to a Home Assistant script and try notification or speech examples. |
| [Scanners](Scanners) | Configure device routes, switch QR modes, review pending scans and understand simulation. |
| [Notifications](Notifications) | Configure destinations, manual sharing, automatic event batches, delays and delivery formats. |
| [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes) | Manage reusable item shortcuts, task templates, ingredient sets and Tandoor recipes. |
| [Backend Settings](Backend-Settings) | Find every administration section, central settings, per-user favorites and current statistics. |
| [Entity History — Preview](Entity-History) | Add/manage tracked HA entities, import history, correct values, hide originals or delete manual points. |
| [Entity History Card — Preview](Entity-History-Card) | Configure up to five entities, point connections, reference lines, filters and the collapsible legend. |
| [Backup and Restore](Backup-and-Restore) | Create, upload and download database snapshots; understand replacement, safety copies and HA backups. |
| [Categories](Categories) | Choose scopes, resolve equal names and save dynamic categories permanently. |
| [Labels](Labels) | Add several properties to products and entries, with scope, icons and colors. |
| [Worked example](Categories-and-Labels-Example) | Follow Milk through product defaults, inventory, shopping and a one-off dynamic category. |

## One manager, three workflows

- **Shopping:** Add items by name or barcode, organize them into categories, assign labels and mark purchases as complete. Save frequently used free-text items to the product database when needed.
- **Inventory:** Track stock and minimum quantities, book items in or out, group interchangeable products and optionally send replenishment requests to a shopping list.
- **To-do:** Manage tasks, categories, labels, due dates and recurring work. Tasks do not require product records or barcodes.

The administration panel also contains scanner configuration, list-specific script connections and database backups. Bring! can be connected as an external shopping-list provider.

**Also in development:** Long-term entity history/statistics with its own dashboard card, alongside the three list workflows. This feature is not complete yet; the [backend archive guide](Entity-History) and [History Card guide](Entity-History-Card) describe its current controls and limitations.

## Who can use it?

**Normal signed-in Home Assistant users can operate all three list cards:** Shopping, Inventory and To-do. Everyday actions and live updates do not require administrator access.

**The entire administration panel is for administrators only.** Admins create and configure lists, maintain shared definitions, configure scanners and notification destinations, assign scripts and manage backups. See the [permissions overview](Backend-Settings#permissions) for the distinction between card actions and administration.

## Inside Home Assistant

![HA List Manager administration panel showing shopping, inventory and task lists](images/lists-overview-de.png)

*The Lists page in the administration panel. The example installation contains several test lists; your own list names will appear here.*

The **administration panel** manages shared data and settings. The **dashboard cards** provide everyday list and inventory controls. Both use the same backend data, so a product or list does not need to be maintained separately for every dashboard.

## Documentation language

This wiki is written in **English**. Screenshots currently show the **German development interface**, with the relevant German button names included in the instructions. English screenshots will be added when the English interface is available.

The screenshots show the real application, including its icons and colors. A separate German documentation edition can be added later; for now, the English pages are the maintained source.

**Next:** [Understand the concepts](Concepts) or [follow the Quick Start](Quick-Start).

<!-- Screenshot guidelines for future documentation updates:
Exclude Home Assistant's own sidebar, profile/account names and unrelated page content.
Capture dialogs without their backdrop. Cover every field and action; long scrollable
forms are assembled into one continuous, lossless image with overlaps removed and seams
in blank gaps. Do not publish partial screenshots or text between image fragments.
Use overview images separately for navigation.
Prefer neutral documentation examples for future captures; do not modify existing user data.
-->
