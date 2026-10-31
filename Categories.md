# Categories

[Home](Home) · [Concepts](Concepts) · [Products](Products)

Categories divide a list into sections. Each entry has **one effective category**; entries without one appear under **General** (`Allgemein`). Labels can add several properties without creating more category sections.

## Choose the scope

Open **Categories** (`Kategorien`) in the administration panel.

![Category management tabs for saved scopes and dynamic categories](images/category-scopes-de.png)

| Tab in the German interface | Scope | Where it is available |
| --- | --- | --- |
| Global | Global | Lists that enable global categories. |
| Einkaufsliste | Shopping list type | Shopping lists that enable type categories. |
| Inventar | Inventory list type | Inventory lists that enable type categories. |
| To-do | To-do list type | To-do lists that enable type categories. |
| Spezifisch | This list | The selected individual list. |
| Dynamisch | Dynamic names | Unsaved category names used by entries in their originating lists. |

To create a saved category, choose the appropriate scope and **Create category** (`Kategorie anlegen`). Enter a name; optionally choose an icon, color, position and automatic assignment rules. Save the category. A name alone is enough; assignment rules are optional.

## Priority and equal names

**Global → List type → This list**

Priority increases to the right. Same-name categories are combined in the picker; the most specific available definition supplies the effective category, including its icon and color.

| Available definitions named Drinks | Definition used in Groceries |
| --- | --- |
| Global only | Global Drinks |
| Global and shopping list type | Shopping-type Drinks |
| Global, shopping list type and Groceries-specific | Groceries-specific Drinks |

This does not erase the broader definitions. Other lists still resolve the definitions available to them. A list's settings determine whether global and list-type categories participate; disabled scopes are not additional choices in that list.

This priority also matters for product defaults: a more specific product assignment can select a different category name. See [Product category defaults](Products#product-category-defaults).

## Select a category on an entry

Type in the category field to search. The button inside the field opens the choices without requiring a search term. The choices show their scope, icon and color where configured.

Selecting a saved category uses that definition. Entering a new name where free-text categories are supported creates a dynamic category in that list. The product-default workflow is more restrictive, as explained below.

## Dynamic categories

A dynamic category is a name stored on entries, without a saved category definition. For example, enter **Weekend barbecue** on a shopping item to group it for that occasion.

```mermaid
flowchart TD
    A[Enter a category name on an entry] --> B{Saved category available?}
    B -->|Yes: select it| C[Use saved category]
    B -->|No: use a new name| D[Dynamic category in this list]
    D --> E[Entries appear together under that name]
    D --> F[Categories: Dynamic tab]
    F -->|Save permanently| G[Saved category definition]
    G --> H[Available for product category defaults]
```

Dynamic names are local to their originating list. They are derived from entries, so they are not permanent definitions that survive independently when no entries use them.

![Dynamic categories showing originating lists and Save permanently actions](images/dynamic-categories-de.png)

*Under Categories → Dynamic (`Dynamisch`), use Save permanently (`Dauerhaft übernehmen`) when the category should become reusable. Review the scope in the resulting form before saving.*

In **Save to product DB**, choosing or typing a dynamic category shows a warning. The transfer cannot be saved with that unsaved name as its product default. Save the category permanently first, select another saved category, or leave the product category empty. The category search field remains usable.

## Category versus product default

| Choice | Effect |
| --- | --- |
| Product category assignment | A default for that product in the applicable scope or list. |
| Explicit inventory-entry category | Overrides the product default in that inventory list. |
| Dynamic name on an entry | Groups entries in that list, without creating a product default. |

Saving a shopping product with a changed category and moving its existing shopping entry are separate choices. The transfer dialog offers a checkbox when the categories differ.

**Next:** [Labels](Labels) · [Worked example](Categories-and-Labels-Example).
