# Backend Settings and Navigation

**English** · [Deutsch](Backend-Settings-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Products](Products) · [Scanners](Scanners)

The administration panel manages shared data. Dashboard card editors manage presentation and shortcuts for each card. Changing a card's display title or hiding labels is different from changing the shared list or its available definitions.

## Permissions

Normal signed-in Home Assistant users can use the list cards. **Every section of the HA List Manager administration panel requires an administrator**, including read-only management pages. The backend also enforces the restrictions on management requests; hiding a menu item is not the only protection.

| Action | Normal signed-in user | Administrator |
| --- | --- | --- |
| Use the Shopping and To-do cards: add, edit, complete, reopen and remove entries | Yes | Yes |
| Use the Inventory card: add products, book/correct stock, undo, manage groups and manually transfer shortages or reset a replenishment lock | Yes | Yes |
| Save or edit a product through a shopping/inventory card | Yes; this changes the shared product record | Yes |
| Select available categories and labels, or enter a dynamic category in a list | Yes | Yes |
| Use configured chips, task templates, dishes and recipes; save a shortcut/template for the current list | Yes | Yes |
| Rename a browser chip in the Shopping card (1.2.0b1) | Yes, in the current browser | Yes, in the current browser |
| Use the Shopping card's long-press menu to edit, adopt or hide a shared or automatic chip, or show it again in the panel (1.2.0b1) | No | Yes |
| Add a saved shopping/inventory item to another local shopping list through Item actions | Yes; the source entry and stock stay unchanged | Yes |
| Create an exact-name category rule through Item actions | No | Yes; saved categories only, rule belongs to the current list |
| Save a template for all To-do lists, or manage shared shortcut definitions | No | Yes |
| Send a list manually to its assigned, enabled destinations | Yes; destination names are offered without exposing target addresses or configuration | Yes |
| Activate an inventory card as scanner target, switch its mode, resolve offered scans or discard pending scans after confirmation | Yes | Yes |
| Use link lists and open accessible destinations (1.2.0b3) | Yes; Home Assistant permissions apply to internal destinations | Yes |
| Configure the link sidebar, run linked automations/scripts or manually check link availability (1.2.0b3) | No | Yes |
| Open the administration panel; create, configure or delete lists; manage saved category/label definitions | No | Yes |
| Configure scanners, replenishment list defaults, scripts, notification destinations/assignments or central settings | No | Yes |
| Configure Alexa input, review existing Alexa entries, browse recognition rules or use the offline test | No | Yes |
| View/manage database backups, restore data or import from the original card | No | Yes |

An administrator prepares the shared setup; other users can then work in the cards without opening the administration panel. Changes appear in other open cards through live updates. Editing the dashboard itself or its card configuration remains subject to Home Assistant's dashboard permissions.

This overview concerns the **list cards**. The separate entity-history feature follows its [own access rules](Entity-History).

## Find each backend section

| Section | Purpose and guide |
| --- | --- |
| Overview | Saved navigation favorites for your HA user. |
| Lists | Create or configure lists, manage entries and assign scripts. Since 1.2.0b3, tabs separate shopping, To-do, inventory, link and Bring! lists. The Link lists tab contains sidebar and certificate settings. [Shopping](Shopping-Lists), [To-do](To-do-Lists), [Inventory](Inventory), [Link Lists](Link-Lists). |
| Products | Shared product identity, EAN, name, package size, categories and labels. [Products](Products). |
| Categories | Definitions, dynamic names, automatic name rules, fixed product assignments and ordering. [Categories](Categories). |
| Labels | Saved additional properties with scope, color and icon. [Labels](Labels). |
| Chips & templates | Product/free-text quick entries and separate task templates. [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes). |
| Dishes | Central ingredient sets for local shopping lists. [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes#dishes). |
| Inventory | Product assignments, stock, groups with separate member overview/search, and replenishment. [Inventory](Inventory). |
| Entity inventory | Add/manage tracked entities, fill older history, correct/hide/delete measurements. [Entity History backend](Entity-History) and separate [History Card](Entity-History-Card). |
| Scanners | Devices, pending scans, history, simulation and script QR codes. [Scanners](Scanners). |
| Notifications | Destinations and list-specific manual/automatic delivery. [Notifications](Notifications). |
| Alexa | Three modes for one fixed local shopping target, aliases, optional quantities/units and products, status/review and read-only testing. [Alexa](Alexa). |
| Watchlist | TMDB, streaming region, progress settings, updates and TV scripts. [Watchlist](Watchlist). |
| TV Guide | XMLTV feeds, daily refresh, station order, TV destinations, station mappings, and scripts. [TV Guide](TV-Guide) · [TV Remote](TV-Remote). |
| Settings | Product names and source, scanner fallback, Tandoor connection and interface reload. See below. |
| Backup | Backups tab: snapshot archive, downloads and confirmed restoration. Import old card tab: copy shopping, To-do or inventory into new lists, optionally including inventory EAN products. [Backup and Restore](Backup-and-Restore) · [Data import](Data-Import). |
| Statistics | Current database counts; see below. |

## Category and label fields

The applicable category and label search fields contain two buttons: the **tap/hand symbol** opens the regular drop-down, and the **grid symbol** opens a searchable chip popup. They are available on the corresponding product, list-entry, inventory-entry, group and task-template forms.

A category is a single choice. Label chips support multiple selection followed by **Apply selection**. **Cancel** leaves the form's previous selection intact; the parent form still needs **Save**. The fields continue to use their own scopes and choices: a product's Global category field offers global categories, while an inventory-entry category field can offer **Use product default**. These UI shortcuts do not change permissions or create category/label definitions.

![Complete product editor showing category assignment and label search with both field buttons](images/en/backend-product-editor-b7.jpg)

See [Categories](Categories#select-a-category-on-an-entry) and [Labels](Labels#assign-labels) for the popup examples, priority and dynamic-category rules.

## Central settings

Open Settings, review the sections and use **Save settings** at the bottom. Merely filling a field or testing a connection does not save the settings.

![Complete Settings page with product name defaults, scanner fallback, Tandoor connection and Save settings](images/en/backend-settings.png)

*The recipe address is an unsaved documentation example, not a usable service. The token field is blank; an already stored token is not displayed. No settings were saved for this picture.*

### Product name defaults

| Option | Behavior |
| --- | --- |
| Append brand | Presets appending the separate brand to a new Open Food Facts product name, only if it is not already present. |
| Append package quantity | Presets appending the package size, for example 1,25 l. |

These are defaults for new lookup results, not a bulk rename of existing products. The product dialog's Brand/Quantity buttons can change the individual choice. A card's separate brand/package display options control its rendering; they do not remove words already saved in the product name.

### Scanner fallback

Choose **Default inventory list** and **Default action**. The fallback applies when there is no shared active inventory target. Fixed-route devices ignore it. See [scanner routing](Scanners#route-a-active-target-otherwise-the-default).

Deactivating a card target does not disable the fallback or the physical scanner. Review the route before scanning.

### Tandoor connection

Enter your Tandoor address and API token. Leaving the token field blank retains an already stored token; it does not clear it. **Test connection** contacts the recipe server using the supplied/stored credentials but is not Save settings.

After saving, enable Tandoor separately on each desired **local shopping list**. Its list options control result limit, initial ingredient search and initially excluded small/custom units. Recipe selection happens in the card. See [Tandoor recipes](Chips-Dishes-and-Recipes#tandoor-recipes).

The central Tandoor address/token and scanner fallback are integration options stored by Home Assistant. Keep a Home Assistant configuration backup for these options; the standalone [database snapshot](Backup-and-Restore) covers the integration database, not all HA configuration.

### Product data source

Since **1.1.0**, **Settings → Product data source** can point to a server compatible with the Open Food Facts v3 product lookup API. Enter the server's base URL and an API key if the server requires one. The list manager adds the request path. Test the connection, then save the settings.

The integration checks local products first. Unknown barcodes and explicit product refreshes use the selected source. You can enable fallback to Open Food Facts for missing products and for server errors separately. Both fallbacks are off by default. The key belongs to the configured server, so changing the server URL removes the stored key.

### Reload the interface

Since **1.1.0**, open dashboards show a reload notice when updated frontend files are available. An administrator can also select **Settings → Interface → Reload interface** to renew the resource URLs. Saved filters and browser preferences are retained. Save any open forms before reloading.

## Free-name formatting by list

**Lists → Create list / Edit list** offers **Capitalize the first letter of free items** for shopping, To-do and Bring! lists, off by default. It applies when creating or editing free names, including backend/Alexa processing without an open card. Enabling it does not retroactively rename existing entries; linked product names stay unchanged. This is separate from the Open Food Facts defaults above. See [Shopping list options](Shopping-Lists#capitalize-free-item-names) and [To-do lists](To-do-Lists).

## Alexa input settings

**Alexa** has six tabs: **Status**, **Connection**, **Quantities**, **Units**, **Aliases** and **Test**. Status opens first: availability and outgoing requests appear above **Import and Alexa list**, which contains existing-entry review, retry and the last maximum 20 imports. The connection uses one Alexa Devices source and a fixed local shopping target. No card needs to stay open.

**Alexa input – recommended** imports and deletes successful sources. **Sync linked items** synchronizes existing links. **Sync including new local items** additionally sends future newly created open local items, never existing items merely on a mode switch. **Advanced settings** contains source cleanup or the Alexa check-off rule and quantity sync. Quantity sync is on by default and can be disabled in either sync mode; the recommended Alexa check-off effect is permanent deletion on both sides.

Save Connection, Quantities and Units separately. Aliases are saved directly in their own editor. Flow examples and **Test** include unsaved configuration drafts; neither saves anything. Test recognizes names, quantities, aliases and products without Amazon or a target. Selecting a target adds only a possible list-action preview; **it still changes no items**. See [Alexa](Alexa) and its [flow diagrams](Alexa-Flow).

## Overview favorites and dashboard usage

Use the **star** on a backend page to add or remove a quick-access favorite. Overview shows saved pages, tabs and supported list/category details. Favorites belong to the signed-in **administrator**, not just the current browser. Removing a favorite does not delete the target data. A missing target can be removed from the favorites overview.

A list's **Used on** section shows dashboard usage known to the integration. It helps locate cards showing the list; adding another card does not create another backend list.

Deleting a local backend list deletes its stored entries/stock assignments, not the shared product database. Removing a Bring! link removes the local connection/metadata rather than the remote Bring! list. Use the specific confirmation and [backup guide](Backup-and-Restore) before deleting data you may need again.

## Entity inventory: recording versus display

**Entity inventory** has two tabs: **Add** selects a source, while **Manage** searches and maintains existing archives. Starting recording offers **Complete / Selection / No** for older history. The row's **Fill** action opens the import settings in a popup rather than showing a permanent form below the list.

**Do not record unknown and unavailable** is enabled by default per source and applies to new live reports and history imports. It does not hide previously saved values. Under **Measurements**, use **Hide existing unknown/unavailable values** and confirm to hide those originals together; the button appears when matching visible values exist. HA startup itself adds no points, while separate genuine reports with identical values remain separate measurements.

**Measurements** opens saved points for inspection and correction. Original HA/Recorder/statistics points can be hidden and shown again; manually added points can be permanently deleted after confirmation. Hidden originals stay excluded when their timestamps are reimported. Pausing retains the archive; deleting an entire archive does not delete its HA entity.

Recording is independent of dashboard cards. Configure chart/list appearance, per-entity connections, references and legend behavior in the [History Card editor](Entity-History-Card). The complete backend workflow and its limits are in [Entity History](Entity-History).

## Statistics versus long-term history

Statistics shows current database totals: lists by type, open/completed entries, inventory records and combined stock, below-minimum counts, products with/without EAN, assignments, saved/dynamic categories, labels, scanners, pending/history counts and notification destinations/assignments.

These are current summaries, not a time series or the separate [entity history archive](Entity-History). A combined stock total counts product units; it does not convert mixed packages into a common weight or volume.

## Scope and limitations

The [README explains installation through Marketplace](https://github.com/Nisbo/ha-list-manager#installation). [Import from the original card](Data-Import) supports shopping, To-do and inventory; inventory import can optionally include the old EAN product database. Native HA automation actions and interactive offline export are not available in 1.0.0. The existing WebSocket backend and script connection do not provide these features.

The interface is available in English and German through native HA translations. Backend-generated script messages follow HA’s system language, independently of an individual user’s profile language. See [Home](Home) for the maintained feature overview.
