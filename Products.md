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

Normal signed-in users can create and edit products through the shopping and inventory cards. The **Products** and **Inventory** pages in the administration panel require an administrator. Product edits made through a card still change the shared product record. See [Permissions](Backend-Settings#permissions).

You can start in any of these places:

| Starting point | What to do |
| --- | --- |
| Administration panel → Products (`Produkte`) | Choose **Create product** (`Produkt anlegen`) and save its details. Assign it to an inventory separately when needed. |
| Administration panel → Inventory (`Inventar`) | Choose **Add product** (`Produkt hinzufügen`). Search for an existing product, or use **Register new product** (`Neues Produkt erfassen`) first. Then save its stock and inventory settings. |
| Inventory card → Stock in / Register | Select an existing product or review and save a new product and its inventory assignment. |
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

When **creating or editing a product** from a shopping item, the selected saved category retains its scope. A Global category creates or replaces the global product assignment; a shopping-type category updates that type's assignment; a category belonging to this list updates its list-specific assignment. Other contexts are retained. Review the scope shown in the picker; a global default is not automatically restricted to the current list.

The checkbox controls **only the current shopping item**, both when first saving a free-text item as a product and when editing an already linked product:

- **Unchecked:** save the product default without moving existing shopping entries.
- **Checked:** additionally move this one shopping item to the selected category. Other entries of the same product, in this or another list, stay where they are.

Clearing a list-specific product assignment does not remove broader defaults; those can still apply to future additions. Use the backend's full Category assignments editor to review all contexts.

The backend's **Category → Product assignments** manager deliberately keeps its different behavior: a fixed list-specific reassignment there synchronizes linked entries in that list. That bulk reassignment is not used by the shopping-card product dialog.

**Dynamic categories cannot be used as saved product defaults.** In the shopping-card transfer dialog, an unsaved category name produces a warning and prevents saving until you choose a saved category, clear the category, or save the category permanently first. See [Categories and dynamic categories](Categories#dynamic-categories).

## What to edit where

- Edit shared product details in the shopping/inventory card's product dialog, or under **Products** in the admin-only panel. They belong to the reusable product record.
- Edit stock, minimum stock and replenishment settings on the **inventory entry** in the appropriate inventory list.
- Edit shopping quantity and entry-specific details on the **shopping item**.

Changing the product record is not a stock booking. Completing a purchase is not a stock booking either: use the inventory workflow when putting it away.

## Backend search and name options

The Products page searches own/original name, EAN, brand, category and labels, with an additional label filter and paginated results. This is separate from the 100-result inventory assignment picker. An image can be opened larger from the product row.

The product dialog's **Brand** (`Marke`) and **Quantity** (`Menge`) buttons can append those components to the own product name. Central [Settings](Backend-Settings#product-name-defaults) provide defaults for new Open Food Facts results; card display options separately control appended display details. Original product name in the backend is read-only lookup data. An optional EAN must contain 4–32 digits; review any duplicate-EAN warning before saving.

Inventory labels are product properties: editing them in the inventory product dialog changes the shared product. Shopping/to-do entry labels are separate assignments; see [Labels](Labels#assign-labels).

## Remove an assignment or delete the product?

Removing an inventory assignment keeps the product. Deleting the **product itself** under Products removes its inventory records and product assignments; linked shopping entries lose the product link rather than becoming product records of their own. Saved item chips can retain their names while losing the deleted product link. Read the confirmation and use a [backup](Backup-and-Restore) before a cleanup that needs to be reversible.

**Next:** [Shopping Lists](Shopping-Lists) · [Inventory](Inventory) · [Categories](Categories) · [Labels](Labels) · [Worked example](Categories-and-Labels-Example).
