# Labels

[Home](Home) · [Concepts](Concepts) · [Categories](Categories)

Labels describe additional properties. An entry can have several labels, such as **Breakfast**, **Organic** and **For guests**, while remaining in one category.

| Category | Labels | Result |
| --- | --- | --- |
| Drinks | Breakfast, Organic | Milk appears in Drinks with two label badges. |
| Cleaning | For guests | Cleaning supplies remain in their own section while sharing a label with other preparations. |
| Household tasks | Weekly | A to-do task uses labels without becoming a product. |

## Create a label

Open **Labels** in the administration panel and select **Create label** (`Label anlegen`).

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

Product labels belong to the reusable product record; entry labels are edited in the relevant list workflow. Do not assume that changing an entry's labels changes every occurrence of the product in every list.

## Categories and labels are different

- Use a **category** for the main section: Where should this entry appear?
- Use **labels** for properties: What else should I know about this entry?
- A typed new category name can form a **dynamic category**. Labels are selected from saved definitions; typing into label search alone does not create a dynamic label.

For shopping items, **Only buy on offer** (`Nur kaufen, wenn im Angebot`) is also available as a separate option. You do not need to create a label to use that purchase condition.

**Next:** [Worked example](Categories-and-Labels-Example) · [Products](Products).
