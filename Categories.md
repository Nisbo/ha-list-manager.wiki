# Categories

**English** · [Deutsch](Categories-DE)

[Home](Home) · [Concepts](Concepts) · [Products](Products)

Categories divide a list into sections. Each entry has **one effective category**; entries without one appear under **General**. Labels can add several properties without creating more category sections.

## Choose the scope

As an **administrator**, open **Categories** in the administration panel. Normal signed-in users can select available categories or enter dynamic category names in the cards; creating, changing or permanently saving category definitions belongs to admin management. See [Permissions](Backend-Settings#permissions).

![Category management tabs for saved scopes and dynamic categories](images/en/category-scopes.png)

| Tab | Scope | Where it is available |
| --- | --- | --- |
| Global | Global | Lists that enable global categories. |
| Shopping list | Shopping list type | Shopping lists that enable type categories. |
| Inventory | Inventory list type | Inventory lists that enable type categories. |
| To-do | To-do list type | To-do lists that enable type categories. |
| Specific | This list | The selected individual list. |
| Dynamic | Dynamic names | Unsaved category names used by entries in their originating lists. |

To create a saved category, choose the appropriate scope and **Create category**. Enter a name; optionally choose an icon, color, position and automatic assignment rules. Save the category. A name alone is enough; assignment rules are optional.

## Priority and equal names

**Global → List type → This list**

Priority increases to the right. In a list's picker, same-name categories are combined; the most specific available definition supplies the effective category, including its icon and color.

| Available definitions named Drinks | Definition used in Groceries |
| --- | --- |
| Global only | Global Drinks |
| Global and shopping list type | Shopping-type Drinks |
| Global, shopping list type and Groceries-specific | Groceries-specific Drinks |

This does not erase the broader definitions. Other lists still resolve the definitions available to them. A list's settings determine whether global and list-type categories participate; disabled scopes are not additional choices in that list.

This priority also matters for product defaults: a more specific product assignment can select a different category name. See [Product category defaults](Products#product-category-defaults).

## Select a category on an entry

Category search fields in the three list cards and the administration panel contain **two buttons**:

| Button | What it opens |
| --- | --- |
| Tap/hand symbol | The existing drop-down list, also without a search term. It closes the on-screen keyboard. |
| Grid symbol | A separate popup with searchable category chips. |

You can still type directly in the field. Choices show their icon, color and scope where applicable. The popup uses the same available definitions as the field; it does not bypass list settings or category priority.

![Complete shopping-item dialog with both buttons inside its category and label search fields](images/en/shopping-product-defaults-b9.jpg)

In the popup, select **one category** to return to the open form. **Cancel** leaves its previous category unchanged. The parent form is still an unsaved draft: use its **Save** button to commit the change, or cancel that form to discard it.

![Searchable category-chip popup with General, saved categories and a dynamic category](images/en/category-picker-b7.jpg)

Where offered, **General** clears the entry's category and **Use product default** restores inheritance for an inventory entry. Existing dynamic categories can appear in the list-card popup. To create a new dynamic name, type it in the original category field; a popup chip does not create a permanent definition.

**Category** and **Labels** are separate collapsible sections in the shopping, inventory and To-do card editors. Each heading shows the current category or label count; clicking the heading only opens/closes the section. The browser remembers both states for the card and user. Their quick icons still open the pickers while the sections are closed, and the draft is retained.

Product-default selectors only accept saved categories, as explained below.

## Header colors and search results

The shopping, inventory and To-do cards choose a readable black or white foreground for colored category and label headers. A white category stays white, with dark text and icons. This includes dates, counters, warnings and chevrons and does not change the saved color or layout.

The card option **Automatically open groups while searching** is enabled by default. If typing filters list entries, matching sections open temporarily; clearing the search restores their previous open/closed state. See the search instructions for [Shopping](Shopping-Lists#search-inside-collapsed-groups), [Inventory](Inventory#search-inside-collapsed-groups) or [To-do](To-do-Lists#search-inside-collapsed-groups).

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

![Dynamic categories showing originating lists and Save permanently actions](images/en/dynamic-categories.png)

*Under Categories → Dynamic, use Save permanently when the category should become reusable. Review the scope in the resulting form before saving.*

In **Save to product DB**, choosing or typing a dynamic category shows a warning. The transfer cannot be saved with that unsaved name as its product default. Save the category permanently first, select another saved category, or leave the product category empty. The category search field remains usable.

## Category versus product default

| Choice | Effect |
| --- | --- |
| Product category assignment | A default for that product in the applicable scope or list. |
| Explicit inventory-entry category | Overrides the product default in that inventory list. |
| Dynamic name on an entry | Groups entries in that list, without creating a product default. |

Saving a shopping product with a changed category and moving its existing shopping entry are separate choices. The transfer dialog offers a checkbox when the categories differ.

This checkbox controls only the current shopping item, including when editing an already linked product. Other entries are not moved. The backend's fixed product-assignment manager intentionally synchronizes linked entries in its selected list; see [Products](Products#product-category-defaults).

### Remember a category from the shopping-item form

A linked local shopping item offers **Use as the product category for this list**, initially unchecked. Unlike the separate product editor described above, this shortcut always stores a preference for **this list**, even when the chosen saved category comes from Global or List type. A matching list-specific definition is reused or created; the broader definition and its defaults are retained. Save the item to apply the preference.

It changes the current item and its future product default without moving other existing entries. General and dynamic categories cannot be stored as this preference. A free-text item without a saved product shows the disabled option and a hint to save it in the product database first. See [Keep category and labels as product defaults](Shopping-Lists#keep-category-and-labels-as-product-defaults).

## Automatic name rules

Click a category's **name or icon** to open its detail page. The pencil opens the definition editor instead. Under **Automatic assignments**, add, edit or remove rules. **Edit multiple rules** accepts one rule per line; rules can also be supplied when first creating a category. Deleting an individual rule asks for confirmation. The rule is removed only after confirmation; existing entries and products are retained.

| Rule | Matches |
| --- | --- |
| `Tomatoes` | That complete name. |
| `Tomatoes*` | Names beginning with Tomatoes. |
| `*Tomatoes*` | Names containing Tomatoes. |

Matching ignores case and normalizes whitespace. `*` is a wildcard, not a regular expression. Rules are optional; a category with only a name is valid.

Starting with **1.2.0b1**, the Shopping card can suggest exact rule names while typing and optionally show them as chips. Admins can edit the rule from its chip's long-press menu. [Category rules as quick entries](Chips-Dishes-and-Recipes#category-rules-as-quick-entries)

For a new entry with no explicit category, an applicable product default takes precedence over automatic name matching. Without either, it remains uncategorized. Matching rules use the available scopes, preferring This list over List type over Global. Within that priority, exact/more specific patterns win. Directly conflicting rules assigned to different categories in the **same scope**, such as `Sauce` and `Sauce*`, are rejected. Independent contains rules such as `*Sauce*` and `*Strawberries*` can coexist. If an actual name matches several accepted rules, the priority and specificity above determine its category.

For example, `Milk*` can route a new free-text shopping entry to Drinks. A linked product explicitly defaulting to Chilled products keeps that product default instead. Saving a rule does not itself reorder all historical entries into that category.

### Create a rule from an item

An administrator can open an existing shopping or inventory item and choose **Item actions → Create category assignment** from its three-dot menu. Select a permanently saved category first; the action is unavailable for General or a dynamic name. It confirms an **exact-name rule for this list**, for example “Milk” → “Drinks”. The confirmation does not create a product or reclassify existing entries.

If Drinks currently comes from Global or List type, this shortcut creates or reuses a same-name category **for this list**, preserving its icon and color, and adds the rule there. The broader definitions and product defaults stay unchanged. An existing identical rule is reused; a conflicting rule is reported instead of silently overwritten. See the [item actions example](Shopping-Lists#item-actions).

## Fixed product assignments for one list

For a **list-specific shopping or inventory category**, its detail page also offers **Product assignments**. Choose **Assign product**, search by identity and select an existing product. To-do categories do not offer product assignments.

If the product already has a different fixed category in that list, the interface requires a decision before moving it. This manager updates the list-specific product default **and synchronizes linked entries in that list**. Removing the assignment allows the applicable broader product default, if any, to take effect. It does not delete the product or change stock/counts.

This is different from adding a name rule: a product assignment identifies the product record, while a rule matches names of newly added entries.

## Category order

Choose **Edit order** from Categories:

| Mode | What you edit |
| --- | --- |
| Global base order | The order of global definitions. |
| Categories of a list type | Base order for the selected shopping, inventory or to-do type. |
| Categories of one list | Only that list's own saved categories. |
| Combined exception for one list | A custom mixed order of the saved categories available to that list. |

Move rows with the handle, arrows or numeric position, then **Save order**. Positions start at 1. A saved combined exception stays independent of later base-order edits until you choose **Use base orders again**. **Discard changes** discards the current unsaved reorder; it is not the same as removing a saved exception.

In the card editor, choose **Manual position** to use the backend order. Shopping, inventory and To-do cards use the effective order, including a saved combined exception for that list. For example, a list exception **Drinks → Fruit → Household** keeps that sequence even when its definitions come from different scopes. Saving a new order updates open cards; removing the exception restores the base orders. Category-based PDF output and grouped chips/templates follow the same order.

An alphabetical card setting still sorts alphabetically. Order is separate from scope priority: placing Global first visually does not give it precedence over a same-name list-specific definition. Dynamic categories are not permanent rows in this order editor.

Deleting a saved category is different from hiding its scope in one list. Deletion removes its rules and product assignments. Affected linked entries can fall back to the next applicable product category, or General if none applies. Read the deletion confirmation before proceeding.

**Next:** [Labels](Labels) · [Worked example](Categories-and-Labels-Example).
