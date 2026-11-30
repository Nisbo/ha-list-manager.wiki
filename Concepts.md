# Concepts

**English** · [Deutsch](Concepts-DE)

[Home](Home) · [Quick Start](Quick-Start)

## Products, shopping items and stock are separate

A **product** describes something, such as milk: its name, optional EAN/barcode, brand, package size and image. A **shopping item** says what you want to buy. An **inventory record** says how much of a product is stored in one inventory list.

| Object | Example | What it means |
| --- | --- | --- |
| Product | Milk, 1 l | A reusable product record exists. |
| Shopping item | 2 × Milk | Two units are on a particular shopping list. |
| Inventory record | Milk: stock 3, minimum 2 | That inventory list contains three units. |
| To-do item | Clean the fridge | A task, independent of the product database. |

Deleting milk from a shopping list does **not** delete its product record. A product can exist with no stock and no shopping item. The same product can have separate stock values in different inventory lists.

Adding a product through the inventory workflow saves or selects the product first, then links it to the selected inventory list. A free-text shopping item can remain just a shopping item; saving it to the product database is a separate choice. A task never needs a product record.

## How the pieces fit together

```mermaid
flowchart TD
    P[Product database] -->|Select or create a product| I[Inventory record: stock and minimum]
    P -->|Use a known product| S[Shopping item]
    F[Free-text shopping item] -->|Optional: save as a product| P
    I -->|Configured replenishment or manual transfer| S
    T[To-do item: no product required]
    C[Saved categories: Global → List type → This list] -->|One category per entry| I
    C --> S
    C --> T
    L[Saved labels: Global → List type → This list] -->|Multiple labels per entry| I
    L --> S
    L --> T
    D[New category name entered in a list] --> DC[Dynamic category in that list]
    DC -->|Use on entries| S
    DC -->|Use on entries| I
    DC -->|Use on entries| T
    DC -->|Save permanently in category management| C
```

Replenishment is optional and must be configured. Buying or completing a shopping item is not itself an inventory booking.

## Categories: where an entry belongs

A category groups entries into a section, such as **Drinks** or **Cleaning**. An entry has one effective category. Uncategorized entries appear under **General**.

Saved categories have three scopes:

| Scope | Availability | Example |
| --- | --- | --- |
| Global | All lists that enable global categories | Drinks |
| List type | Lists of the chosen type that enable type categories | A category for shopping lists |
| This list | One specific list | A section used only in your pantry inventory |

![Category management with global, shopping, inventory, to-do, list-specific and dynamic tabs](images/en/category-scopes.png)

*Specific contains saved list-specific categories; Dynamic contains category names discovered in list entries.*

### Equal names and priority

**Global → List type → This list**

Priority increases to the right. When several available definitions have the same name, the selection combines them and uses the most specific one. For example, a shopping-list category called **Drinks** overrides a global **Drinks** definition; a **Drinks** category belonging to this particular list takes priority over both.

Each list can enable or disable global and list-type categories. Its own saved categories remain available. A disabled scope does not supply additional choices in that list.

### Dynamic categories

You can type a new category name when editing a list entry. That creates a **dynamic category in that list**, rather than a reusable saved category definition.

For example, typing **Weekend barbecue** on a shopping item groups that item in the current list. It does not automatically create a global category or a product default. Dynamic categories are derived from existing entries; they are not permanent definitions independent of those entries.

![Dynamic categories with a button to save each category permanently](images/en/dynamic-categories.png)

*Open Categories → Dynamic and use Save permanently to create a reusable definition. The rows show the originating list and how many entries use the category.*

If you want to use a dynamic category as a **saved product default**, an administrator must save the category permanently first. Normal users can still use dynamic names on list entries without creating saved definitions. In the shopping item's Save-to-product-database dialog, a dynamic category is highlighted with a warning. Saving is blocked until you select a saved category, clear the category, or save it permanently first. See [Categories](Categories#dynamic-categories) for the steps.

## Labels: additional properties

Labels add information across categories. An entry can have several labels, such as **Breakfast**, **Organic** and **For guests**. Labels can have their own icon and color.

Labels use the same scopes and priority:

**Global → List type → This list**

In a list's selection, equal names are combined, with the most specific available definition taking priority. Each list controls whether global and list-type labels are offered; list-specific labels remain available.

Use a **category** for the main section and **labels** for additional properties. For example, milk can belong to **Drinks** and carry both **Breakfast** and **Organic** labels.

Each of the three list cards can optionally switch its visible sections from categories to labels. Milk then appears under both Breakfast and Organic while retaining its one category and one entry identity. Changes to either representation update the same record; viewing it twice does not double the shopping quantity or inventory stock. See [Group by labels](Labels#group-by-labels) and the [worked example](Categories-and-Labels-Example).

## Selection popups and unsaved forms

Category and label search fields offer both the original drop-down button and a grid button for a chip popup. Choose one category directly; select several labels and use **Apply selection**. These choices change the open form's draft. Its **Save** button still stores the changes. See the illustrated [category](Categories#select-a-category-on-an-entry) and [label](Labels#assign-labels) instructions.

## List filters and keyboard options

Since **1.1.0 Beta 1**, the filter menu on each list card includes labels and saved quick filters. Shopping also offers offer filters, Inventory has stock filters, and To-do has task filters and a saved default. Saved quick filters belong to your user and list and are available across devices. The active selection is local to the browser.

Since **1.1.0 Beta 5**, the shopping, inventory and To-do card editors offer **Run dialog actions with Enter** and **Focus input when opening the dialog**. You can enable either independently. Enter looks up the product first in an EAN field. Multiline fields keep their usual behavior and deletion still requires its own confirmation. Since **Beta 6**, **Focus input after adding** can return the cursor to the card input. All three options start off. Focusing a field can open the on-screen keyboard.

## Dismiss a message

Status and error banners in the Shopping, Inventory, To-do and Entity History cards have an **X on the right**. It hides the current message without undoing the action, fixing an error's cause or deleting data. A new action result or error can display a message again; this is not a permanent notification-disable setting.

![Complete shopping card showing a successful list-send message and its close button](images/en/dismissible-notice-b7.jpg)

The same close control is used for card and dialog feedback where offered. Use the action itself when you want to correct data; see [inventory Undo](Inventory#undo-a-mistaken-booking) for a mistaken stock booking.

## Product defaults and list-specific choices

Product category defaults can depend on the relevant list context. A product does not have to appear in the same category in every shopping or inventory list.

For inventory, **Use product default** inherits the effective product category for the selected inventory list. Choosing another category on the inventory record overrides that default **only in that inventory list**. The dialog explains which category is effective.

When creating or editing a product from a shopping item, the saved category keeps its own scope: Global, List type or This list. Choose a list-specific category when the default should apply only there. The checkbox additionally moves **only the current shopping item**; unchecked, it moves no existing items. The separate backend category/product-assignment manager can intentionally synchronize linked entries in that list; see [Products](Products#product-category-defaults).

## Formatting free names

A shopping/To-do/Bring! backend list can optionally **capitalize the first letter of free items**. The default is off. It formats names when creating or editing free entries, including Alexa imports without a card open. Enabling it does not rename all existing entries, and names from linked product records remain unchanged. This list setting is separate from card display options and central product-name defaults. See [list options](Shopping-Lists#capitalize-free-item-names).

[Alexa](Alexa) connects to one local shopping list. **Alexa input – recommended** imports only. **Sync linked items** also synchronizes existing links; **Sync including new local items** additionally exports future newly created open local entries. Switching modes does not upload existing items. Aliases can choose a product or replace a full name after quantity/unit recognition. Category, label and product rules still belong to the target list. See the [flow diagrams](Alexa-Flow).

## A small example

1. As an administrator, create a global category **Drinks** and a global label **Breakfast**.
2. Enable global categories and labels in a shopping list called **Groceries** and an inventory list called **Pantry**.
3. Save **Milk, 1 l** as a product. Assign it to **Pantry**, with stock **3** and minimum **2**.
4. Use **Drinks** as its category and **Breakfast** as an additional label.
5. Add **2 × Milk** to **Groceries**. This shopping quantity and the pantry stock of **3** are separate values.
6. For a one-off purchase, type **Weekend barbecue** as the category on a shopping item. It remains dynamic until an administrator saves it permanently.

You now have one reusable product, independent stock and shopping quantities, and two ways to organize entries without mixing those roles.

**Next:** [Quick Start](Quick-Start) · [Products](Products) · [Categories](Categories) · [Labels](Labels) · [Worked example](Categories-and-Labels-Example).
