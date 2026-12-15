# Import from the Original Card

**English** · [Deutsch](Data-Import-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Backup and Restore](Backup-and-Restore) · [Inventory](Inventory)

Use **HA List Manager → Backup → Import old card** to copy data from `custom:ha-shopping-list-improved` into **new local HA List Manager lists**. Importing requires a Home Assistant administrator.

The old card YAML supplies categories, configured chips and supported display settings. A selected **source to-do entity** supplies the actual entries. The source is read only: importing neither deletes its entries nor turns it into a HA List Manager list. There is no ongoing synchronization afterwards.

You can also import **without list entries**. That creates empty lists with the categories and configured chips from the YAML; the stock/task source is not required or read. An optionally selected EAN database can still be imported separately into the central product database.

The screenshots show complete import sections in English, with neutral examples and without the Home Assistant sidebar or account name.

## 1. Choose what to bring across

| Target | Imported data | Product database |
| --- | --- | --- |
| Shopping list | Names, quantities, completion states, descriptions, categories and the old “offer only” marking where present. | No products are created or automatically linked. |
| To-do list | Tasks, completion states, descriptions, categories, due dates and supported repeat intervals. | No products are created. Tasks remain tasks. |
| Inventory, without EAN import | Names, stock including zero, categories and hidden states. Same-name entries in the same category are combined. | Creates new basic products without EANs. Existing products are not reused or edited automatically. |
| Inventory, with EAN import | Stock is linked by an explicit EAN or a unique matching name. Ambiguous matches require a choice in the preview. | Copies the selected old EAN catalog into the shared product database; existing EAN products are reused without overwriting their details. |
| Any supported type, without list entries | Empty list with YAML categories, assignment rules, configured chips and supported card settings. | No stock records are created. An inventory import can still copy an explicitly selected EAN catalog. |

Configured shopping/inventory chips become list-specific quick entries. To-do chips become task templates, retaining supported category and repeat information. Browser-only chips are excluded. The notes identify chip metadata that cannot be carried across.

EAN data is optional: the basic inventory import remains available when **Import EAN database** is off. **Variant groups, minimum stock and replenishment rules** are not restored in either mode. Free-form inventory descriptions, browser chips, local EAN files and old transfer queues are excluded. Importing does not fetch Open Food Facts data.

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

A card with `mode: todo` remains To-do. A card with `mode: inventory` is recognized as **Inventory**. A shopping card, including one without a `mode`, offers **Import as list type**: Shopping list or Inventory. The optional EAN controls appear only when Inventory is selected.

For example, an old freezer card may have been used as stock without actually declaring inventory mode. Select Inventory explicitly if its quantities should become stock. Otherwise it is imported as a shopping list. The importer does not guess from its title.

Several cards using the same original source are combined into **one new list**. Give them the same new name and target type. Separate source lists become separate new lists. Existing HA List Manager lists are not merged with or replaced; new names must be unique.

### Optional EAN database

For an inventory target, enable **Import EAN database** and choose the **Previous EAN To-do database**. The normal Home Assistant entity selector lists available To-do entities. If the YAML contains `ean_database_entity`, that source is preselected; the import option itself stays **off until you enable it**. Choose the dedicated old EAN database, not the inventory list or transfer queue.

![Complete English inventory source section with the optional EAN database enabled and its source selected](images/en/legacy-ean-import-source.png)

The importer copies EAN, own/original product name, brand, package quantity and image URL from the saved product records. It imports **the whole selected catalog**, including products with no current stock. Those products become available under [Products](Products) and in shopping-list searches; they do not receive invented inventory records.

Products are reused by **identical EAN**, not merely by name. Existing product names, brands, package quantities and other details remain unchanged. The product preview shows the existing details that will actually be used. Products without a matching existing EAN are created once in the central catalog.

Category names from the EAN catalog become saved definitions and product defaults for **this imported inventory list**. They do not create global defaults or alter categories in existing lists. The product itself remains shared by all lists.

### Without entries

Choose **Without list entries** to skip reading the stock/task source. Its selector is hidden and even an old source entity that no longer exists is unnecessary. Keep the desired target type and new list name.

![Complete English source confirmation with Without entries selected and no source selector](images/en/import-empty.png)

This option creates no list entries or inventory stock. Categories and configured chips still come across. If **Import EAN database** is enabled for an inventory target, that separate source is still read and its products are imported into the central database. Cards referring to the same original entity still share a target; cards without an original entity receive separate targets.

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

A source entry can also have a category name absent from both the YAML and any selected EAN catalog. That name remains a **dynamic category**, rather than becoming a saved definition or a product default. EAN-catalog categories have the separate list-specific behavior described above. See [Categories](Categories#dynamic-categories).

Starting with **1.2.0b1**, imported exact-name rules such as `Milk` and `Water` can appear as item suggestions and optionally as category chips in the Shopping card. Existing imports already contain these rules. [Category rules as quick entries](Chips-Dishes-and-Recipes#category-rules-as-quick-entries)

New imported lists initially use their own imported definitions. Global and list-type categories, labels and chips are initially disabled for those lists so unrelated definitions do not change the result. Enable the desired scopes later in the list's backend settings.

## 5. Review the preview

Choose **Preview import** and inspect each new list. Expand Categories, Chips & templates and Entries to check their contents. The headings show full counts. To keep a large preview manageable, each section displays at most **20 examples per list**; this is a display limit, not a limit of 20 imported entries. Import notes display at most 100 individual notes.

![Complete English import preview with inventory counts, categories, chips, entries and confirmation controls](images/en/import-preview.png)

### Basic inventory example: EAN import off

| Old entries | New inventory |
| --- | --- |
| Milk, Drinks, stock 3 and Milk, Drinks, stock 2 | One new Milk product in Drinks, stock **5**. |
| Water, Drinks, stock 0, hidden | Water remains at **0** and hidden. |
| Milk in another category | Remains a separate inventory item and receives a separate new product. |

Name comparison ignores case and repeated spaces. Category must match too. Existing products with the same name are left alone; the import deliberately makes new generic products. This avoids guessing which former EAN variant belongs to an existing product. The category is stored on the imported inventory entry; the import does not create shared product category defaults.

The old card used the to-do **completed** state to hide inventory entries. If all combined variants were hidden, the result stays hidden. If visible and hidden variants are combined, the result is **visible**, includes all their stock and shows a review note. Zero stock is retained in either case.

### Inventory with EAN data

The preview separates the new inventory list from the **Central product database** section. The latter shows how many EAN products are new or already present. It displays at most 20 product examples, while the complete selected catalog is imported.

![Complete English EAN preview with inventory product selection and central product counts](images/en/legacy-ean-import-preview.png)

Stock is linked in this order:

1. An EAN stored on an old inventory variant identifies the product directly.
2. Otherwise, one unambiguous matching product name can identify it. Name matching normalizes case and whitespace.
3. If the same name belongs to several EANs, choose the intended product under **Assign inventory products**, or choose **Keep as generic product (without EAN)**. Then use **Check EAN assignments** to generate a new preview.

For example, two old Milk entries explicitly assigned to different EANs keep their own stock records. Entries assigned to the same EAN are combined into one stock record. A generic Milk entry with stock 3 and two possible EANs is **not** copied with stock 3 onto both products: select which product owns the stock, or keep one generic record. No quantity is guessed or distributed automatically.

Unresolved choices block import. At most **20 ambiguous entries** are presented at once, with unresolved ones first. For a larger import, resolve the visible entries and check again to reach the next batch. Earlier selections are retained. An invalid catalog record is reported with its source, entry and field; correct it before trying again.

Minimum stocks, variant groups and automatic replenishment settings still need to be configured in the new backend after import.


## 6. Read the grouped import notes

The notes explain **why** an option is changed or omitted and what to do next. Open only the relevant groups. Related options share one explanation, followed by the readable card name and affected setting names. The number counts notes/settings, not necessarily separate errors or lost entries.

![Complete English grouped import notes with an expanded reason and its affected options](images/en/import-warnings.png)

| Group | Meaning and example |
| --- | --- |
| Review required | Check a conflict or incomplete input, such as mixed visible/hidden inventory variants or a missing referenced file. |
| Credentials discarded | Old tokens are deliberately not retained. The integration uses the signed-in HA session. |
| Inventory import | Explains basic or EAN-linked products, combined stock and deliberately excluded inventory settings. |
| Configure in the backend | Notifications, scanner targets and per-list scripts use central settings. Import does not create or enable those connections. |
| Review appearance in the card editor | The new layout uses its own controls; old pixel sizes, HTML subtitles and similar options are not transferred directly. |
| Adjusted automatically | A compatible value is converted, for example chip position `auto_panel` becomes `auto`. |
| Intentionally excluded | Data or features outside the chosen import, such as browser chips, local EAN files and transfer queues. An old EAN To-do source is read only when explicitly selected for inventory. |
| No automatic mapping yet | The importer cannot yet translate this setting. The new default applies; it does **not** automatically mean the feature is missing. |

For example, PDF export exists in the new cards, but its old option name is not mapped automatically. Configure it in the new card editor. The former interactive HTML/offline export is currently absent from the new cards, so its note explains a different limitation. “Not imported” therefore does not mean the same thing for every old option.

## 7. Create the new lists and add their cards

1. Check the preview and notes.
2. Tick the confirmation to create the listed lists and import their data, including any selected EAN products.
3. Choose **Create lists and import** and wait for **Import complete**.
4. Use **Open list** to inspect the result in the backend.
5. Choose **Copy YAML** and add the generated card configuration to your dashboard. It contains the new card type and list reference; internal IDs do not need to be entered manually.

![Complete English import result with created list, backup reference and generated card YAML](images/en/import-result.png)

A **Backup before data import** is created before the database changes. It remains under Backups and can be downloaded, restored or deleted there. A restore replaces the whole integration database, not only the imported list; see [Backup and Restore](Backup-and-Restore).

Importing does not trigger scripts, notifications or automatic replenishment. After review, configure [scanners](Scanners), [script connections](Script-Connection), [notifications](Notifications) and [inventory replenishment](Inventory#4-configure-automatic-replenishment) as needed. These are not enabled from the old YAML.

Supported display options are included in the generated card YAML; review the new editor for appearance options that were omitted or adjusted. Your old dashboard cards are not replaced automatically. Keep the old source until you have checked the new lists, then decide yourself when to remove old cards and sources.

## 8. Expiry, changed sources and retrying

The prepared configuration and preview expire after **20 minutes**. A Home Assistant restart or a browser reload also requires reading the YAML again. This only discards the unfinished preparation; it does not remove a completed import or its backup.

If the stock/task entries or selected EAN catalog change between preview and import, apply is rejected. Both sources are checked again before the backup and database write. Generate a fresh preview and check it again. If an apply request is retried with the **same still-valid preview**, an already completed import is returned rather than creating duplicate lists. Starting a completely new import is separate and can create another copy under a different name.

A validation or source-read error is not a partial import. Correct the reported problem and preview again. Limits include **20 cards**, **256 KiB of YAML**, **256 KiB per additional file** and **20,000 source entries in total**. The actual full counts are checked, not just the visible preview sample.

**Next:** [Inventory](Inventory) · [Shopping Lists](Shopping-Lists) · [To-do Lists](To-do-Lists) · [Backup and Restore](Backup-and-Restore).
