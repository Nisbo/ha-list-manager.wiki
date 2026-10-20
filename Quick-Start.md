# Quick Start

[Home](Home) · [Concepts](Concepts)

This guide assumes **HA List Manager is already installed** in your Home Assistant development setup. A public installation guide will follow when the integration is released. The code repository currently has no installation package.

Screenshots use the German interface. Relevant button names are shown in parentheses so you can follow along.

## 1. Create your lists

Open **HA List Manager** in the Home Assistant sidebar, then **Lists** (`Listen`) → **Create list** (`Liste anlegen`).

Start with a shopping list called **Groceries**. Select the shopping-list type (`Einkaufsliste`), keep the desired shared categories and labels enabled, and choose **Save** (`Speichern`) at the bottom of the dialog.

![Create-list dialog showing name, list type and shared-category settings](images/create-list-de.png)

*Part 1 of 4: name, list type, icon and category availability. The following screenshots continue through the complete dialog, with overlap between sections.*

![Create-list dialog continued: category and label availability](images/create-list-options-de.png)

*Part 2 of 4: shared category and label settings.*

![Create-list dialog continued: labels, item chips, dishes and Tandoor integration](images/create-list-recipes-de.png)

*Part 3 of 4: item chips, dishes and the optional Tandoor connection.*

![Create-list dialog continued: recipe options and Save and Cancel buttons](images/create-list-save-de.png)

*Part 4 of 4: recipe search defaults and the Save (`Speichern`) and Cancel (`Abbrechen`) buttons. For your first list, the optional recipe features can remain disabled.*

Repeat for an inventory list called **Pantry** (`Inventarliste`) and, if needed, a task list (`Aufgabenliste`). The list type determines which workflows and settings are available.

You can start without categories or labels and add them later. For a simple shared setup, create **Drinks** under **Categories** (`Kategorien`) → **Global**, and **Breakfast** under **Labels** → **Global**. See [Concepts](Concepts) for scopes and priority.

## 2. Add a product to your inventory

Open **Inventory** (`Inventar`) in the administration panel and select **Pantry**. Choose **Add product** (`Produkt hinzufügen`).

![Add-to-inventory dialog with product search, stock, minimum stock, replenishment rule and category](images/add-inventory-product-de.png)

*This dialog links a product to the selected inventory list. `Bestand` is stock; `Mindestbestand` is minimum stock.*

- Search for an existing product by name, brand or EAN. Use the button at the right of the search field to open the available choices; the search displays at most **100 matches**. Products already in this inventory are marked accordingly.
- If the product does not exist, choose **Register new product** (`Neues Produkt erfassen`). Enter its name, optionally add barcode and other product details, then save it. The product is selected for the inventory assignment.
- Set an initial **stock**, for example **3**. An optional **minimum stock** of **2** marks when replenishment is needed. Leave the minimum empty to disable that threshold.
- Review **Replenishment rule** (`Nachbestellregel`). The inherited list standard is shown in the choice. For a first experiment without automatic shopping transfers, choose **No automatic replenishment** (`Keine automatische Nachbestellung`).
- Keep **Use product default** (`Produktvorgabe verwenden`) or choose a category for this inventory record. The information below the field explains the effective category once a product is selected.
- Choose **Save** (`Speichern`).

The product now exists in the shared product database, and its stock exists in **Pantry**. This does not add it to a shopping list.

## 3. Add the dashboard cards

Edit a Home Assistant dashboard and open the card picker. Search for **HA List Manager**, then add the card matching your list:

| Card in the current German interface | Select your list |
| --- | --- |
| HA List Manager – Einkaufsliste | Groceries |
| HA List Manager – Inventar | Pantry |
| HA List Manager – To-do-Liste | Your task list |

Select the corresponding backend list in the card editor and save the card. The cards display the existing backend lists; adding another card does not create another copy of the data.

## 4. Try the everyday workflow

**Shopping:** In the shopping card, enter **Milk**, choose a known product or add a free-text item, and set the desired count. Add it with **Add** (`Hinzufügen`). Tick its checkbox after buying it. Removing the shopping item later does not remove its saved product.

**Inventory:** Use **Stock in** (`Einlagern`) or the quantity controls to record stock changes. For a mistaken booking, the card offers **Undo** (`Rückgängig`) for **60 seconds**, with a countdown. The pending undo remains available after reloading the same browser tab during that period; after expiry, the button disappears.

**To-do:** Add a task such as **Clean the fridge** in the to-do card. You can assign categories, labels and dates without creating any product.

Buying something on a shopping list and booking it into inventory are separate actions. Record the stock when the purchase is actually put away.

## What to explore next

Once the basic workflow feels familiar, try inventory replenishment, barcode scanners or a list-specific Home Assistant script. These can be configured in the administration panel. Replenishment rules should be reviewed before testing stock removals that could send items to a shopping list.

For categories, product defaults, labels and one-off category names, continue with [Concepts](Concepts).
