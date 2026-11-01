# Backend Settings and Navigation

[Home](Home) · [Quick Start](Quick-Start) · [Products](Products) · [Scanners](Scanners)

The administration panel manages shared data. Dashboard card editors manage presentation and shortcuts for each card. Changing a card's display title or hiding labels is different from changing the shared list or its available definitions.

## Permissions

Normal signed-in Home Assistant users can use the three list cards. **Every section of the HA List Manager administration panel requires an administrator**, including read-only management pages. The backend also enforces the restrictions on management requests; hiding a menu item is not the only protection.

| Action | Normal signed-in user | Administrator |
| --- | --- | --- |
| Use the Shopping and To-do cards: add, edit, complete, reopen and remove entries | Yes | Yes |
| Use the Inventory card: add products, book/correct stock, undo, manage groups and manually transfer shortages or reset a replenishment lock | Yes | Yes |
| Save or edit a product through a shopping/inventory card | Yes; this changes the shared product record | Yes |
| Select available categories and labels, or enter a dynamic category in a list | Yes | Yes |
| Use configured chips, task templates, dishes and recipes; save a shortcut/template for the current list | Yes | Yes |
| Save a template for all To-do lists, or manage shared shortcut definitions | No | Yes |
| Send a list manually to its assigned, enabled destinations | Yes; destination names are offered without exposing target addresses or configuration | Yes |
| Activate an inventory card as scanner target, switch its mode and resolve offered scans | Yes | Yes |
| Open the administration panel; create, configure or delete lists; manage saved category/label definitions | No | Yes |
| Configure scanners, replenishment list defaults, scripts, notification destinations/assignments or central settings | No | Yes |
| View or manage database backups and restore data | No | Yes |

An administrator prepares the shared setup; other users can then work in the cards without opening the administration panel. Changes appear in other open cards through live updates. Editing the dashboard itself or its card configuration remains subject to Home Assistant's dashboard permissions.

This overview concerns the **three list cards**. The separate entity-history feature follows its [own access rules](Entity-History).

## Find each backend section

| Section | Purpose and guide |
| --- | --- |
| Overview (`Übersicht`) | Saved navigation favorites for your HA user. |
| Lists (`Listen`) | Create/edit list configuration, available content, entries and per-list scripts. [Shopping](Shopping-Lists), [To-do](To-do-Lists), [Inventory](Inventory). |
| Products (`Produkte`) | Shared product identity, EAN, name, package size, categories and labels. [Products](Products). |
| Categories (`Kategorien`) | Definitions, dynamic names, automatic name rules, fixed product assignments and ordering. [Categories](Categories). |
| Labels | Saved additional properties with scope, color and icon. [Labels](Labels). |
| Chips & templates (`Chips & Vorlagen`) | Product/free-text quick entries and separate task templates. [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes). |
| Dishes (`Gerichte`) | Central ingredient sets for local shopping lists. [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes#dishes). |
| Inventory (`Inventar`) | Product assignments, stock, groups and replenishment. [Inventory](Inventory). |
| Entity inventory (`Entity-Inventar`) | Add/manage tracked entities, fill older history, correct/hide/delete measurements. [Entity History backend](Entity-History) and separate [History Card](Entity-History-Card); still in development. |
| Scanners (`Scanner`) | Devices, pending requests, history and simulation. [Scanners](Scanners). |
| Notifications (`Benachrichtigungen`) | Destinations and list-specific manual/automatic delivery. [Notifications](Notifications). |
| Settings (`Einstellungen`) | New-product name defaults, scanner fallback and central Tandoor connection. See below. |
| Data backup (`Datensicherung`) | Snapshot archive, downloads and confirmed restoration. [Backup and Restore](Backup-and-Restore). |
| Statistics (`Statistiken`) | Current database counts; see below. |

## Central settings

Open Settings, review the sections and use **Save settings** (`Einstellungen speichern`) at the bottom. Merely filling a field or testing a connection does not save the settings.

![Complete Settings page with product name defaults, scanner fallback, Tandoor connection and Save settings](images/backend-settings-complete-de.png)

*The recipe address is an unsaved documentation example, not a usable service. The token field is blank; an already stored token is not displayed. No settings were saved for this picture.*

### Product name defaults

| Option | Behavior |
| --- | --- |
| Append brand (`Marke anhängen`) | Presets appending the separate brand to a new Open Food Facts product name, only if it is not already present. |
| Append package quantity (`Packungsmenge anhängen`) | Presets appending the package size, for example 1,25 l. |

These are defaults for new lookup results, not a bulk rename of existing products. The product dialog's Brand/Quantity buttons can change the individual choice. A card's separate brand/package display options control its rendering; they do not remove words already saved in the product name.

### Scanner fallback

Choose **Default inventory list** and **Default action**. The fallback applies when there is no shared active inventory target. Fixed-route devices ignore it. See [scanner routing](Scanners#route-a-active-target-otherwise-the-default).

Deactivating a card target does not disable the fallback or the physical scanner. Review the route before scanning.

### Tandoor connection

Enter your Tandoor address and API token. Leaving the token field blank retains an already stored token; it does not clear it. **Test connection** (`Verbindung testen`) contacts the recipe server using the supplied/stored credentials but is not Save settings.

After saving, enable Tandoor separately on each desired **local shopping list**. Its list options control result limit, initial ingredient search and initially excluded small/custom units. Recipe selection happens in the card. See [Tandoor recipes](Chips-Dishes-and-Recipes#tandoor-recipes).

Credentials are stored in the backend database and can therefore be present in a [database backup](Backup-and-Restore).

## Overview favorites and dashboard usage

Use the **star** on a backend page to add or remove a quick-access favorite. Overview shows saved pages, tabs and supported list/category details. Favorites belong to the signed-in **administrator**, not just the current browser. Removing a favorite does not delete the target data. A missing target can be removed from the favorites overview.

A list's **Used on** (`Verwendet auf`) section shows dashboard usage known to the integration. It helps locate cards showing the list; adding another card does not create another backend list.

Deleting a local backend list deletes its stored entries/stock assignments, not the shared product database. Removing a Bring! link removes the local connection/metadata rather than the remote Bring! list. Use the specific confirmation and [backup guide](Backup-and-Restore) before deleting data you may need again.

## Entity inventory: recording versus display

**Entity inventory** (`Entity-Inventar`) has two tabs: **Add** selects a source, while **Manage** searches and maintains existing archives. Starting recording offers **Complete / Selection / No** for older history. The row's **Fill** action opens the import settings in a popup rather than showing a permanent form below the list.

**Measurements** opens saved points for inspection and correction. Original HA/Recorder/statistics points can be hidden and shown again; manually added points can be permanently deleted after confirmation. Hidden originals stay excluded when their timestamps are reimported. Pausing retains the archive; deleting an entire archive does not delete its HA entity.

Recording is independent of dashboard cards. Configure chart/list appearance, per-entity connections, references and legend behavior in the [History Card editor](Entity-History-Card). The complete backend workflow and its limits are in [Entity History](Entity-History).

## Statistics versus long-term history

Statistics shows current database totals: lists by type, open/completed entries, inventory records and combined stock, below-minimum counts, products with/without EAN, assignments, saved/dynamic categories, labels, scanners, pending/history counts and notification destinations/assignments.

These are current summaries, not a time series or the separate [entity history archive](Entity-History). A combined stock total counts product units; it does not convert mixed packages into a common weight or volume.

## Development boundaries

The public code repository remains a placeholder while development continues. This wiki does not yet provide a released installation package. Old-card data migration, final installation/HACS or Marketplace instructions and additional UI languages are deferred. Native HA automation actions and interactive offline export are also deferred; do not infer their availability from the existing WebSocket backend or script connection.

The interface and generated script messages are currently German. The entity-history feature has its own card but is still unfinished. See [Home](Home) for the maintained feature overview.
