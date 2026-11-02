# Import from the Original Card

**English** · [Deutsch](Data-Import-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Backup and Restore](Backup-and-Restore) · [Inventory](Inventory)

Use **HA List Manager → Backup → Import old card** to copy data from `custom:ha-shopping-list-improved` into **new local HA List Manager lists**. Importing requires a Home Assistant administrator.

The old card YAML supplies categories, configured chips and supported display settings. A selected **source to-do entity** supplies the actual entries. The source is read only: importing neither deletes its entries nor turns it into a HA List Manager list. There is no ongoing synchronization afterwards.

You can also import **without entries**. That creates empty lists with the categories and configured chips from the YAML; no source entity is required or read.

The screenshots show complete import sections in English, with neutral examples and without the Home Assistant sidebar or account name.

## 1. Choose what to bring across

| Target | Imported data | Product database |
| --- | --- | --- |
| Shopping list | Names, quantities, completion states, descriptions, categories and the old “offer only” marking where present. | No products are created or automatically linked. |
| To-do list | Tasks, completion states, descriptions, categories, due dates and supported repeat intervals. | No products are created. Tasks remain tasks. |
| Inventory (simple) | Names, stock including zero, categories and hidden states. Same-name entries in the same category are combined. | Creates new basic products without EANs. Existing products are not reused or edited automatically. |
| Any supported type, without entries | Empty list with YAML categories, assignment rules, configured chips and supported card settings. | No products or stock records are created. |

Configured shopping/inventory chips become list-specific quick entries. To-do chips become task templates, retaining supported category and repeat information. Browser-only chips are excluded. The notes identify chip metadata that cannot be carried across.

The simplified inventory import deliberately leaves out **EAN databases and EAN assignments, variant groups, minimum stock and replenishment rules**. It does not fetch Open Food Facts data. Free-form inventory descriptions are not copied. Old transfer queues and their rules are excluded for every import type.

## 2. Supply the old card configuration

1. Copy the old card's YAML from its dashboard editor, or save it as a `.yaml`/`.yml` file.
2. Open **Import old card** in the Backup section.
3. Paste the YAML or choose **Select YAML file**.
4. If it uses `category_file` or `chip_file`, use **Add files** to supply those referenced text files explicitly.
5. Choose **Check configuration**. No lists or products have been created at this stage.

![Complete English import setup with YAML input, optional category/chip files and Check configuration](images/en/import-setup.png)

You can supply one card or a YAML list of cards. Referenced file paths and URLs are **not fetched automatically**. Match the uploaded filename to the referenced file; review a missing-file note before continuing, otherwise those file definitions are absent from the import.

Remove old access tokens before sharing a configuration with anyone. The importer discards credential settings rather than copying them into the new card. Public documentation examples should never contain a real token.

### A minimal inventory example

```yaml
type: custom:ha-shopping-list-improved
entity: todo.pantry
mode: inventory
title: Pantry
chips: Milk, Water
categories:
  - name: Drinks
    icon: mdi:bottle-soda
    bgcolor: darkblue
    items:
      - Milk
      - Water
```

The entries and their stock come from `todo.pantry`, not from the `items` list below the category. That category list contains **assignment rules**, as explained below.

## 3. Confirm sources, names and list type

With **Include entries from to-do lists**, choose the source entity for each card and review **New list name**. The source suggested by the YAML can be replaced with an available source entity in this HA installation.

![Complete English source selection with import mode, target type, source entity and new list name](images/en/import-sources.png)

A card with `mode: todo` remains To-do. A card with `mode: inventory` is recognized as **Inventory (simple)**. A shopping card, including one without a `mode`, offers **Import as list type**: Shopping list or Inventory (simple).

For example, an old freezer card may have been used as stock without actually declaring inventory mode. Select Inventory (simple) explicitly if its quantities should become stock. Otherwise it is imported as a shopping list. The importer does not guess from its title.

Several cards using the same original source are combined into **one new list**. Give them the same new name and target type. Separate source lists become separate new lists. Existing HA List Manager lists are not merged with or replaced; new names must be unique.

### Without entries

Choose **Without entries – categories and chips only** to skip source reading. The source selector is hidden and even an old source entity that no longer exists is unnecessary. Keep the desired target type and new list name.

![Complete English source confirmation with Without entries selected and no source selector](images/en/import-empty.png)

This option creates no list entries, products or inventory stock. Categories and configured chips still come across. Cards referring to the same original entity still share a target; cards without an original entity receive separate targets.

## 4. Understand categories, colors and assignment rules

Categories from the YAML become saved categories belonging to **this new list**. Their supported icons and background colors are copied. CSS names such as `red`, `green` and `darkblue` are converted to the supported RGB color format. Transparency is not supported; an affected color uses the standard color and produces a note.

A category's old `items` become **name assignment rules**. For example:

```yaml
- name: Drinks
  items:
    - Milk
    - Water
```

This places matching entries under Drinks and lets the new list assign that category to matching future additions. It **does not create Milk or Water products or entries**. An explicit category encoded on a source entry takes precedence over the name rule during import. Unsupported wildcard rules are reported rather than silently converted to a different matching rule.

A source entry can also have a category name that is absent from the YAML. That name remains a **dynamic category**, rather than becoming a saved definition or a product default. See [Categories](Categories#dynamic-categories).

New imported lists initially use their own imported definitions. Global and list-type categories, labels and chips are initially disabled for those lists so unrelated definitions do not change the result. Enable the desired scopes later in the list's backend settings.

## 5. Review the preview

Choose **Preview import** and inspect each new list. Expand Categories, Chips & templates and Entries to check their contents. The headings show full counts. To keep a large preview manageable, each section displays at most **20 examples per list**; this is a display limit, not a limit of 20 imported entries. Import notes display at most 100 individual notes.

![Complete English import preview with inventory counts, categories, chips, entries and confirmation controls](images/en/import-preview.png)

### Inventory example: two variants become one stock

| Old entries | New inventory |
| --- | --- |
| Milk, Drinks, stock 3 and Milk, Drinks, stock 2 | One new Milk product in Drinks, stock **5**. |
| Water, Drinks, stock 0, hidden | Water remains at **0** and hidden. |
| Milk in another category | Remains a separate inventory item and receives a separate new product. |

Name comparison ignores case and repeated spaces. Category must match too. Existing products with the same name are left alone; the import deliberately makes new generic products. This avoids guessing which former EAN variant belongs to an existing product. The category is stored on the imported inventory entry; the import does not create shared product category defaults.

The old card used the to-do **completed** state to hide inventory entries. If all combined variants were hidden, the result stays hidden. If visible and hidden variants are combined, the result is **visible**, includes all their stock and shows a review note. Zero stock is retained in either case.

## 6. Read the grouped import notes

The notes explain **why** an option is changed or omitted and what to do next. Open only the relevant groups. Related options share one explanation, followed by the readable card name and affected setting names. The number counts notes/settings, not necessarily separate errors or lost entries.

![Complete English grouped import notes with an expanded reason and its affected options](images/en/import-warnings.png)

| Group | Meaning and example |
| --- | --- |
| Review required | Check a conflict or incomplete input, such as mixed visible/hidden inventory variants or a missing referenced file. |
| Credentials discarded | Old tokens are deliberately not retained. The integration uses the signed-in HA session. |
| Simplified inventory import | Explains new products without EANs, combined stock and deliberately excluded inventory data. |
| Configure in the backend | Notifications, scanner targets and per-list scripts use central settings. Import does not create or enable those connections. |
| Review appearance in the card editor | The new layout uses its own controls; old pixel sizes, HTML subtitles and similar options are not transferred directly. |
| Adjusted automatically | A compatible value is converted, for example chip position `auto_panel` becomes `auto`. |
| Intentionally excluded | Data or features outside this import, such as EAN sources, browser chips and transfer queues. |
| No automatic mapping yet | The importer cannot yet translate this setting. The new default applies; it does **not** automatically mean the feature is missing. |

For example, PDF export exists in the new cards, but its old option name is not mapped automatically. Configure it in the new card editor. The former interactive HTML/offline export is currently absent from the new cards, so its note explains a different limitation. “Not imported” therefore does not mean the same thing for every old option.

## 7. Create the new lists and add their cards

1. Check the preview and notes.
2. Tick **Create the listed new lists and import their data**.
3. Choose **Create lists and import** and wait for **Import complete**.
4. Use **Open list** to inspect the result in the backend.
5. Choose **Copy YAML** and add the generated card configuration to your dashboard. It contains the new card type and list reference; internal IDs do not need to be entered manually.

![Complete English import result with created list, backup reference and generated card YAML](images/en/import-result.png)

A **Backup before data import** is created before the database changes. It remains under Backups and can be downloaded, restored or deleted there. A restore replaces the whole integration database, not only the imported list; see [Backup and Restore](Backup-and-Restore).

Importing does not trigger scripts, notifications or automatic replenishment. After review, configure [scanners](Scanners), [script connections](Script-Connection), [notifications](Notifications) and [inventory replenishment](Inventory#4-configure-automatic-replenishment) as needed. These are not enabled from the old YAML.

Supported display options are included in the generated card YAML; review the new editor for appearance options that were omitted or adjusted. Your old dashboard cards are not replaced automatically. Keep the old source until you have checked the new lists, then decide yourself when to remove old cards and sources.

## 8. Expiry, changed sources and retrying

The prepared configuration and preview expire after **20 minutes**. A Home Assistant restart or a browser reload also requires reading the YAML again. This only discards the unfinished preparation; it does not remove a completed import or its backup.

If the source entries change between preview and import, apply is rejected. Generate a fresh preview and check it again. If an apply request is retried with the **same still-valid preview**, an already completed import is returned rather than creating duplicate lists. Starting a completely new import is separate and can create another copy under a different name.

A validation or source-read error is not a partial import. Correct the reported problem and preview again. Limits include **20 cards**, **256 KiB of YAML**, **256 KiB per additional file** and **20,000 source entries in total**. The actual full counts are checked, not just the visible preview sample.

**Next:** [Inventory](Inventory) · [Shopping Lists](Shopping-Lists) · [To-do Lists](To-do-Lists) · [Backup and Restore](Backup-and-Restore).
