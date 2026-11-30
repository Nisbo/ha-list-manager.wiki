# Products

**English** · [Deutsch](Products-DE)

[Home](Home) · [Concepts](Concepts) · [Quick Start](Quick-Start)

A product is a reusable record shared by shopping and inventory workflows. It describes **what an item is**, not how many you own or want to buy. To-do tasks do not use the product database.

Optional [Alexa product matching](Alexa#optional-match-to-the-shared-product-database) can also reuse an exact, unique product name for shopping. It preserves the product's fixed package size. Recognized measurement orders remain free items; the offline Alexa Test can inspect product matching without a target list or an Amazon connection. [Aliases](Alexa#5-aliases-for-products-and-names) can explicitly assign several spoken names to a product even with automatic name matching off. Recognized units still stay free items. A name-replacement alias instead follows the optional normal product match.

## Three separate values

| Where | Example | Meaning |
| --- | --- | --- |
| Products | Milk, 1 l | Reusable name, barcode and other product details. |
| Inventory → Pantry | Stock 3, minimum 2 | Stock and settings in this inventory list. |
| Shopping card → Groceries | 2 × Milk | Quantity requested on this shopping list. |

Deleting the shopping item leaves the product available for later searches. Saving a product alone does not book stock or place an order.

## Create or select a product

Normal signed-in users can create and edit products through the shopping and inventory cards. The **Products** and **Inventory** pages in the administration panel require an administrator. Product edits made through a card still change the shared product record. See [Permissions](Backend-Settings#permissions).

You can start in any of these places:

| Starting point | What to do |
| --- | --- |
| Administration panel → Products | Choose **Create product** and save its details. Assign it to an inventory separately when needed. |
| Administration panel → Inventory | Choose **Add product**. Search for an existing product, or use **Record new product** first. Then save its stock and inventory settings. |
| Inventory card → Add stock / Record | Select an existing product or review and save a new product and its inventory assignment. |
| Shopping card → Edit item | Choose **Save to product DB**. Review the product details and choose **Create and link product**. |

![Complete inventory assignment dialog with product search and stock settings](images/en/backend-inventory-add-b7.jpg)

*The inventory dialog links a product to one inventory list. The product search shows at most 100 matches; narrow the search when needed. The button inside the field opens the choices.*

The Inventory card also offers a new-product form through **Record**:

![Complete Inventory card new-product form with Oat drink, initial stock 1 and no minimum](images/en/inventory-add-b7.jpg)

*This form creates a product and its inventory assignment together. It differs from the backend product-search form above, which assigns a selected product. The unsaved Oat drink example uses initial stock 1 and no minimum.*

Search by name, brand or EAN before creating another product. Products with the same name can represent different brands or package sizes; review those details before selecting one. The shopping-card workflow offers matching existing products so you can link one instead of creating a duplicate.

### Scan into the product database

Since **1.1.0 Beta 2**, open **HA List Manager → Products** and use the camera button or select the product database as the target for an enabled scanner. A scan opens the product editor. Confirm the name and other details, then save. Pending scans can be reopened if you close the editor. HA List Manager reserves each pending scan for one editor at a time.

You can use the [configured product data source](Backend-Settings#product-data-source) for lookups when a barcode is unknown locally. An administrator can select a compatible private server in **1.1.0 Beta 6**.

## Import an old EAN database

An administrator can enable **Import EAN database** while [importing an old card as inventory](Data-Import#optional-ean-database). Select the old dedicated EAN To-do entity; a configured `ean_database_entity` prefills the selector but does not enable the option automatically.

The whole selected catalog is copied into this shared Products area, including products without inventory stock. The same products can then be selected by name or EAN in shopping lists. An identical EAN reuses the existing product without overwriting its current details; a matching name alone does not merge product records. Imported category defaults belong to the new inventory list, not the global scope.

Inventories link their stock to an explicit EAN or an unambiguous name match. For ambiguous names, choose a product or keep a generic record in the preview and check the assignments again. No stock is copied to every possible product. You can also import the catalog with **Without list entries**, creating products without stock records. See [Data Import](Data-Import) for the complete preview and confirmation steps.

## Product details

| Field | Purpose |
| --- | --- |
| Own product name | The name you want to use. |
| Original product name | The original name supplied by Open Food Facts where available. |
| EAN | Optional barcode. A product such as bananas or homemade food can be saved without one. |
| Brand | Optional separate brand value. |
| Package quantity | The size of one unit, for example 1 l or 500 g. This is separate from stock and shopping count. |
| Image URL | Optional product image. |
| Category assignments | Saved category defaults for the relevant scopes and lists. |
| Labels | Additional properties such as Breakfast or Organic. |

In the administration product dialog, **Refresh** checks the EAN for an existing product and retrieves product data from the [configured source](Backend-Settings#product-data-source). Review the result; fetching does not save the form. Missing external data does not prevent you from entering the product manually.

The product editor provides the same product fields and lookup behavior in shopping, inventory and administration. The surrounding category choices and save actions depend on where you opened it.

![Complete product editor with shared product details and return to the inventory item](images/en/product-editor-b8.jpg)

When opened from an inventory correction, **Back to inventory item** returns to that unfinished form, and **Save** updates the product before returning. Pending stock, minimum and inventory-specific choices remain in the parent draft; saving the product does not book them. When opened from a shopping item, **Back to item** retains the shopping draft. In administration, saving updates the product directly.

Changed product fields show **Not saved yet**, including when first saving a shopping entry to the product database. Returning or canceling asks before discarding unsaved edits. Saving the product remains separate from saving pending changes to its shopping or inventory entry.

Dashboard display options can append brand and package size. For example, **Example Milk – 1 l** does not need an extra “Example” appended from the brand field when that brand is already in its name.

## Review external product updates

When fetching or refreshing Open Food Facts data in the administration panel or either product dialog in the shopping/inventory cards:

- A missing or empty external value never clears a filled local field. For example, a manually entered **500 ml** remains when the lookup supplies no package quantity.
- Empty local fields can be filled from the lookup. For a different nonempty value, **Changes from Open Food Facts** shows the current value and proposed replacement with an initially unchecked box.
- Select only the replacements you want. Your own product name is retained. The form remains a draft until you choose **Save** or the corresponding create/link action.

![Complete product dialog showing optional old-to-new Open Food Facts replacements before saving](images/en/product-refresh-b6.jpg)

*Review each proposed replacement. A successful lookup is not confirmation that the external value is more accurate than your own.*

## Product category defaults

A product can use different category defaults in different contexts. Open **Category assignments** in its administration dialog. **Global** provides a broad default; expand **Different assignments** for more specific choices.

**Global → List type → This list** — priority increases to the right, among scopes enabled for the selected list.

For example, Milk can use **Drinks** globally and **Chilled products** specifically in Pantry. The inventory dialog's **Use product default** uses the effective default for Pantry. An explicit category chosen on that inventory record overrides it only there.

When **creating or editing a product** from a shopping item, the selected saved category retains its scope. A Global category creates or replaces the global product assignment; a shopping-type category updates that type's assignment; a category belonging to this list updates its list-specific assignment. Other contexts are retained. Review the scope shown in the picker; a global default is not automatically restricted to the current list.

The checkbox controls **only the current shopping item**, both when first saving a free-text item as a product and when editing an already linked product:

- **Unchecked:** save the product default without moving existing shopping entries.
- **Checked:** additionally move this one shopping item to the selected category. Other entries of the same product, in this or another list, stay where they are.

Clearing a list-specific product assignment does not remove broader defaults; those can still apply to future additions. Use the backend's full Category assignments editor to review all contexts.

The backend's **Category → Product assignments** manager deliberately keeps its different behavior: a fixed list-specific reassignment there synchronizes linked entries in that list. That bulk reassignment is not used by the shopping-card product dialog.

**Dynamic categories cannot be used as saved product defaults.** In the shopping-card transfer dialog, an unsaved category name produces a warning and prevents saving until you choose a saved category, clear the category, or save the category permanently first. See [Categories and dynamic categories](Categories#dynamic-categories).

Product category/label search fields offer both a drop-down button and a grid button for a chip popup. Product administration retains separate Global, list-type and per-list category assignments; the popup in each field only offers that field's categories. Product labels may be shown from several scopes, with scope/list hints, because they belong to the shared product. Popup **Apply selection** updates the form's draft; **Save** stores the product.

![Complete backend product editor with category assignments and the two label-field actions](images/en/backend-product-editor-b8.jpg)

See the illustrated [category](Categories#select-a-category-on-an-entry) and [label](Labels#assign-labels) instructions. The shopping product-transfer checkbox described above still controls whether only the current shopping item moves.

### Save product defaults from a shopping item

The **item form** of a local shopping list offers two initially unchecked shortcuts when it is linked to a saved product:

- **Use as the product category for this list** saves the selected permanent category as a preference for this list only. Global/type product defaults and other existing shopping entries are retained. This differs from selecting a scoped category in the separate product editor above.
- **Also save labels on the product** saves the labels offered in this list on the shared product. The preview names additions and removals with their scopes. Changing a global or list-type product assignment can affect defaults in other lists; other existing shopping entries are not rewritten. Unavailable or shadowed product assignments are retained.

Both options take effect with the item's **Save** action. An item without a saved product shows them disabled with a save-to-product-database hint. This is an explicit opt-in, not automatic product creation. See the [shopping workflow and screenshot](Shopping-Lists#keep-category-and-labels-as-product-defaults) and [label example](Labels#save-shopping-labels-on-the-product).

## What to edit where

- Edit shared product details in the shopping/inventory card's product dialog, or under **Products** in the admin-only panel. They belong to the reusable product record.
- Edit stock, minimum stock and replenishment settings on the **inventory entry** in the appropriate inventory list.
- Edit shopping quantity and entry-specific details on the **shopping item**.

Changing the product record is not a stock booking. Completing a purchase is not a stock booking either: use the inventory workflow when putting it away.

## Backend search and name options

The Products page searches own/original name, EAN, brand, category and labels, with an additional label filter and paginated results. This is separate from the 100-result inventory assignment picker. An image can be opened larger from the product row.

The product dialog's **Brand** and **Quantity** buttons can append those components to the own product name. Central [Settings](Backend-Settings#product-name-defaults) provide defaults for new Open Food Facts results; card display options separately control appended display details. Original product name in the backend is read-only lookup data. An optional EAN must contain 4–32 digits; review any duplicate-EAN warning before saving.

Inventory labels are product properties: editing them in the inventory product dialog changes the shared product. Shopping/to-do entry labels are separate assignments; the optional shopping product-save checkbox additionally changes the shared product. See [Labels](Labels#assign-labels).

When editing through an inventory card, labels outside that list's enabled scopes remain on the shared product even though that card does not offer them for selection.

## Remove an assignment or delete the product?

Removing an inventory assignment keeps the product. Deleting the **product itself** under Products removes its inventory records and product assignments; linked shopping entries lose the product link rather than becoming product records of their own. Saved item chips can retain their names while losing the deleted product link. Read the confirmation and use a [backup](Backup-and-Restore) before a cleanup that needs to be reversible.

**Next:** [Shopping Lists](Shopping-Lists) · [Inventory](Inventory) · [Categories](Categories) · [Labels](Labels) · [Worked example](Categories-and-Labels-Example).
