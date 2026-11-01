# Labels

[Home](Home) · [Concepts](Concepts) · [Categories](Categories)

Labels describe additional properties. An entry can have several labels, such as **Breakfast**, **Organic** and **For guests**, while remaining in one category.

| Category | Labels | Result |
| --- | --- | --- |
| Drinks | Breakfast, Organic | Milk appears in Drinks with two label badges. |
| Cleaning | For guests | Cleaning supplies remain in their own section while sharing a label with other preparations. |
| Household tasks | Weekly | A to-do task uses labels without becoming a product. |

## Create a label

As an **administrator**, open **Labels** in the administration panel and select **Create label** (`Label anlegen`). Normal signed-in users can assign the labels offered in their list cards; saved label definitions are managed by admins. See [Permissions](Backend-Settings#permissions).

![Complete Create label dialog with name, scope, icon, color and Save and Cancel buttons](images/create-label-de.jpg)

1. Enter a name, for example **Breakfast**.
2. Choose the **scope** (`Bereich`): Global, a list type, or one specific list. Select the type or list when requested.
3. Optionally choose an icon and color. **Use default color** (`Standardfarbe verwenden`) clears a custom color.
4. Choose **Save** (`Speichern`).

Screenshots currently use the German interface; the instructions use English names alongside the relevant German controls.

## Scope and priority

Labels follow the same priority as saved categories:

**Global → List type → This list** — priority increases to the right.

Same-name definitions are combined in the selection. If **Breakfast** exists globally and specifically for Groceries, Groceries uses its own definition, while other lists can continue using the global one. Icons and colors help distinguish the resulting labels visually.

Each list controls whether global and list-type labels are available. A specific list's own labels remain available there. Defining a label for shopping lists does not make it available in every inventory or to-do list.

## Assign labels

Use the label selector in the relevant product or entry dialog. Type to search, or use the button inside the field to open the choices. Select the labels you need and save the dialog.

The **scope** describes where a label is available. The **assignment** describes which product or entry carries it. Creating a global label does not automatically attach it to every product or list entry.

Product labels belong to the reusable product record. Inventory displays these product labels, filtered to the definitions available in that inventory list; it does not have an independent label set on each stock record. Use Product data editing to change them, remembering that the product is shared.

Shopping and to-do entries have their own label assignments. Product labels can supply defaults when creating a linked shopping entry, but editing that entry's labels does not edit the shared product. Conversely, do not assume a later product-label change retroactively rewrites every existing shopping entry.

## Categories and labels are different

- Use a **category** for the main section: Where should this entry appear?
- Use **labels** for properties: What else should I know about this entry?
- A typed new category name can form a **dynamic category**. Labels are selected from saved definitions; typing into label search alone does not create a dynamic label.

For shopping items, **Only buy on offer** (`Nur kaufen, wenn im Angebot`) is also available as a separate option. You do not need to create a label to use that purchase condition.

Deleting a label definition removes its assignments; it does not delete the products or entries that carried it. Disabling a scope on one list is a different operation with its own assignment-impact preview.

**Next:** [Worked example](Categories-and-Labels-Example) · [Products](Products).
