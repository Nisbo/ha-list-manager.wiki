# Products

[Home](Home) · [Concepts](Concepts) · [Quick Start](Quick-Start)

A product is a reusable record shared by shopping and inventory workflows. It describes **what an item is**, not how many you own or want to buy. To-do tasks do not use the product database.

## Three separate values

| Where | Example | Meaning |
| --- | --- | --- |
| Products (`Produkte`) | Milk, 1 l | Reusable name, barcode and other product details. |
| Inventory (`Inventar`) → Pantry | Stock 3, minimum 2 | Stock and settings in this inventory list. |
| Shopping card → Groceries | 2 × Milk | Quantity requested on this shopping list. |

Deleting the shopping item leaves the product available for later searches. Saving a product alone does not book stock or place an order.

## Create or select a product

You can start in any of these places:

| Starting point | What to do |
| --- | --- |
| Administration panel → Products (`Produkte`) | Choose **Create product** (`Produkt anlegen`) and save its details. Assign it to an inventory separately when needed. |
| Administration panel → Inventory (`Inventar`) | Choose **Add product** (`Produkt hinzufügen`). Search for an existing product, or use **Register new product** (`Neues Produkt erfassen`) first. Then save its stock and inventory settings. |
| Shopping card → Edit item (`Artikel bearbeiten`) | Choose **Save to product DB** (`In Produkt-DB übernehmen`). Review the product details and choose **Create and link product** (`Produkt anlegen und verknüpfen`). |

![Complete inventory assignment dialog with product search and stock settings](images/add-inventory-product-de.png)

*The inventory dialog links a product to one inventory list. The product search shows at most 100 matches; narrow the search when needed. The button inside the field opens the choices.*

Search by name, brand or EAN before creating another product. Products with the same name can represent different brands or package sizes; review those details before selecting one. The shopping-card workflow offers matching existing products so you can link one instead of creating a duplicate.

## Product details

| Field | Purpose |
| --- | --- |
| Own product name (`Eigener Produktname`) | The name you want to use. |
| Original product name (`Originaler Produktname`) | The original name supplied by Open Food Facts where available. |
| EAN | Optional barcode. A product such as bananas or homemade food can be saved without one. |
| Brand (`Marke`) | Optional separate brand value. |
| Package quantity (`Packungsmenge`) | The size of one unit, for example 1 l or 500 g. This is separate from stock and shopping count. |
| Image URL (`Bild-URL`) | Optional product image. |
| Category assignments (`Kategoriezuordnung`) | Saved category defaults for the relevant scopes and lists. |
| Labels | Additional properties such as Breakfast or Organic. |

In the administration product dialog, **Fetch** (`Abrufen`) checks the EAN for an existing product and retrieves product data from Open Food Facts. Review the result; fetching does not save the form. Missing external data does not prevent you from entering the product manually.

Dashboard display options can append brand and package size. For example, **Pepsi Lemon Zero – 1,25 l** does not need an extra “Pepsi” appended from the brand field when that brand is already in its name.

## Product category defaults

A product can use different category defaults in different contexts. Open **Category assignments** (`Kategoriezuordnung`) in its administration dialog. **Global** provides a broad default; expand **Different assignments** (`Abweichende Zuordnungen`) for more specific choices.

**Global → List type → This list** — priority increases to the right, among scopes enabled for the selected list.

For example, Milk can use **Drinks** globally and **Chilled products** specifically in Pantry. The inventory dialog's **Use product default** (`Produktvorgabe verwenden`) uses the effective default for Pantry. An explicit category chosen on that inventory record overrides it only there.

When saving a shopping item to the product database, the chosen saved category becomes a product default for **that shopping list**. If it differs from the item's current category, the dialog offers a separate checkbox to move the shopping item as well. Review that choice before saving.

**Dynamic categories cannot be used as saved product defaults.** In the shopping-card transfer dialog, an unsaved category name produces a warning and prevents saving until you choose a saved category, clear the category, or save the category permanently first. See [Categories and dynamic categories](Categories#dynamic-categories).

## What to edit where

- Edit shared product details under **Products**. They belong to the reusable product record.
- Edit stock, minimum stock and replenishment settings on the **inventory entry** in the appropriate inventory list.
- Edit shopping quantity and entry-specific details on the **shopping item**.

Changing the product record is not a stock booking. Completing a purchase is not a stock booking either: use the inventory workflow when putting it away.

**Next:** [Shopping Lists](Shopping-Lists) · [Inventory](Inventory) · [Categories](Categories) · [Labels](Labels) · [Worked example](Categories-and-Labels-Example).
