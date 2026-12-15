# Chips, Dishes and Recipes

**English** · [Deutsch](Chips-Dishes-and-Recipes-DE)

[Home](Home) · [Shopping Lists](Shopping-Lists) · [Inventory](Inventory) · [To-do Lists](To-do-Lists)

These are three shortcuts for different needs: **chips** add a frequent item, **task templates** create tasks, and **dishes/recipes** can add several shopping ingredients. They do not automatically book the purchase into inventory.

Normal signed-in users can use these shortcuts in the cards and save shortcuts/templates for the **current list**. Admins maintain shared definitions and configure which content each list offers. See [Permissions](Backend-Settings#permissions).

## Item chips

As an administrator, open **Chips & templates**. Choose General items, Shopping, Inventory or Specific, then create a chip.

| Backend option | Meaning |
| --- | --- |
| Name | The chip's stable visible name. |
| Product link | Optional. Search and select the exact product by name, brand/package/EAN; remove the link to use a free-text name instead. |
| Scope | General shopping/inventory items, a shopping/inventory type, or one chosen list. |
| Color | Optional; Use default color clears the override. |

For example, **Lunch milk** can link the exact Milk product even if other products have a similar name. Without a product link it adds the chip's name as free text. Linked products supply their current product/category information; free names use available automatic category rules.

Lists control whether general/type chips are available. Same-name chips use **General → List type → This list**, increasing in priority to the right. Scope changes that conflict with an existing chip offer a replacement decision; replacing deletes that destination definition, so review it before confirming.

Card settings control chip visibility, position, filtering, popup access, category grouping and optional confirmations. In an inventory card, the current booking mode matters: a shortcut is not always stock-in. An Important marker can be list-specific without changing the underlying shared definition.

**Browser quick entries are different.** Some cards remember locally entered names as browser chips, while backend definitions are shared data. A browser chip is not a permanent product record or a backend definition. Shopping card options can also create browser chips for database products; they do not replace the product database.

### Chip display and collapsed sections

Since **1.1.0**, **Chip text size** also applies to the picker. Cards can show, dim or hide chips that are already on the list. Dimmed chips remain selectable. An open shopping item or task counts as listed. For inventory, an existing entry also counts at zero stock. Product chips match by product link. Free-text chips and task templates match by full name.

Since **1.1.0**, click a quick section's heading to collapse or expand it. The browser remembers the sections separately. Searching temporarily opens sections with matches and can find saved quick filters by name.

![Diagram showing chip sources and card settings for plain and grouped quick entries](images/en/shopping-quick-entry-chips.png)

[Editable SVG](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/images/en/shopping-quick-entry-chips.svg)

### Category rules as quick entries

Starting with **1.2.0b1**, the Shopping card offers exact names from the list's category rules as you type when **Show suggestions** is enabled. Choose a rule suggestion to add the name with its applicable category. This also works for rules imported from the original card.

To see these names as chips, select a grouped **Category chip appearance** and enable **Show category rule names as chips** in the card editor. The chip option starts off. An exact rule such as `Pizza` can appear in both places. Wildcard rules such as `Pizza*` apply when matching item names. Mark a rule chip as important from its menu to add it to the **Important** group for that list. [Automatic name rules](Categories#automatic-name-rules)

![Diagram showing how linked products and exact names from category rules appear as suggestions](images/en/shopping-item-suggestions.png)

[Editable SVG](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/images/en/shopping-item-suggestions.svg)

### Manage shopping chips with a long press

In **1.2.0b1**, long-press a chip in the Shopping card or its picker to see its origin and available actions. The menu also works for linked Bring! lists.

| Chip origin | Available editing action |
| --- | --- |
| Saved chip | Admins can open the shared chip editor to change its name, color, linked product or scope. |
| Product category assignment | Admins can change the product category for this list or save the shortcut as a named product chip. The category dialog shows the source of the current assignment and previews what happens when you select **Use the default assignment**. |
| Category rule | Admins can edit the rule text or save the rule name as a separate chip. Adding an asterisk to the rule shows a warning that its automatic chip disappears when the rule is saved. |
| Browser chip | Signed-in users can rename it in the current browser. |

When you save an automatic chip through the menu, the shared editor preselects the current list. A saved chip linked to the same product takes precedence over that product's automatic shortcut. A saved rule chip takes its place when both have the same name. The rule continues to categorize matching names.

Automatic product chips show the product name on the first line. Brand and package quantity appear in smaller text underneath in the chip and its menus when their card options are enabled.

### Hide or show a shopping chip for one list

In **1.2.0b1**, admins can choose **Hide chip** for saved chips and automatic product or rule chips in the long-press menu. Review the chip name and list in the confirmation. The chip disappears from quick entries and the picker for that list across devices. Its ID is stored with the list, so renaming it preserves the setting.

To show it again, open **Quick entries and to-do templates → Specific**, select the list and find **Hidden chips**. Choose **Show again** and confirm. Browser chips have their own **Delete chip** action in the long-press menu.

### Create a chip from an item

In the Shopping or Inventory card, open an existing item and choose **Item actions → Create chip for this list** from the three-dot menu. Confirm the name and list. The chip is stored for **this list**, shared by its users, and retains the product link when the source has one. A chip with the same name already in that list is kept instead of creating a duplicate.

This shortcut is available to normal users as well as admins. It does not add another item, create a product or book stock; use the new chip afterwards when needed. See the [item actions example](Shopping-Lists#item-actions). Use the administration editor for color, shared scopes and other definition changes.

## Task templates

To-do templates are a separate kind. They apply to all to-do lists or one specific task list; general item chips are not shown in to-do lists. A template cannot be moved into a shopping/inventory item-chip scope.

Normal users saving an existing task as a template can choose only the current list. Administrators can also save templates for all To-do lists.

The admin-only backend editor supports task name, description, category, labels, relative first-due rule, interval, icon/color and direct versus review-first adding. See the complete [To-do template guide](To-do-Lists#6-create-reusable-to-do-templates) and its full dialog screenshot.

![Complete Smoke alarms template with due-on-click rule, six-month recurrence and review before adding](images/en/backend-todo-template-b7.jpg)

Changing a product name can also rename linked chips that still carry its old name, since **1.1.0**. The save dialog lets you rename the matching chips, save the product only, or return to editing. Custom chip names stay as entered.

## Dishes

Open **Dishes** and create a named ingredient set. Optionally choose a color, and add ingredients as either exact linked products or free-text items. Set each ingredient's **count**; this is an integer number of units, not a package weight.

![Complete dish editor with a neutral ingredient example](images/en/dish-editor.png)

| Control | Effect |
| --- | --- |
| Add product | Opens the product search; the ingredient keeps the product link and uses its current identity/category when added. |
| Add free item | Adds an editable ingredient name and count; normal name rules can classify it. |
| Remove ingredient | Removes that row from the dish draft. |
| Enter several free ingredients | One per line, optionally with a count in parentheses, for example `Tomatoes (2)`. Apply the lines, or save to include outstanding lines. |
| Save | Stores the central dish definition; it does not add groceries yet. |

Enable Dishes separately in each desired **local shopping list**. In its card, using a dish normally opens an ingredient review where you can select ingredients, change counts and review categories. Existing matching entries can be increased while retaining their current category; category choices for those rows can therefore be locked.

The card can disable the confirmation and add all dish ingredients directly. Reusing a dish can increase existing shopping quantities; it is not an idempotent “ensure ingredients exist” operation.

Example bulk input:

```text
Tomatoes (2)
Onions
Garlic
```

This describes two Tomatoes units and one each of Onions and Garlic. It does not infer package sizes. Save the dish, enable it for Groceries, then deliberately use it to add the selected ingredients.

An editable ingredient-category field offers both the existing drop-down button and a grid button for the [category-chip popup](Categories#select-a-category-on-an-entry). The category choice changes the current ingredient review only; it does not add the ingredients or alter their counts. Locked categories remain locked. The same field controls are available in the Tandoor ingredient review.

## Tandoor recipes

Tandoor is an external recipe source, separate from the central Dishes definitions. Configure the address/token in [Backend Settings](Backend-Settings#tandoor-connection), test the connection and save. Then enable it for each desired **local shopping list**.

| List option | What it presets |
| --- | --- |
| Use Tandoor | Enables the recipe workflow on that list. |
| Search ingredients by default | Initial checkbox state in recipe search. |
| Result limit | 10, 25, 50 or 100 recipes per search. |
| Do not preselect small quantities | Initial ingredient-selection aid; ingredients are not deleted. |
| Other excluded units | Comma-separated, case-insensitive additions to the built-in small-unit exclusions. |

In the card, select a cookbook or search the available recipes, open a recipe and review ingredients. When the recipe supplies a serving count, the card can scale the quantities for the selected servings. Review any suggested product link, amount/count conversion and category before adding.

A free ingredient with an amount can be added as one entry with measurement details. A selected product with a recognized package size can produce a calculated package count. Missing or incompatible measurement information does not justify inventing a package size: check the result, especially for loose produce and custom units.

Only selected ingredients are sent. This changes the shopping list, not pantry stock, and can invoke notifications/scripts for those changes. Recipe content is not a promise that every ingredient exists in the product database.

Dishes/Tandoor are not currently offered on Bring! links or to-do lists. Inventory item chips are supported independently of these recipe shortcuts.

### Tandoor cookbook card

![Tandoor overview with cookbooks and recipes](images/en/tandoor-overview.png)

Since **1.1.0**, add the **Tandoor** dashboard card to browse your connected cookbooks. Use the chef hat for a larger view inside the dashboard, the title to collapse the card, or the fullscreen button to fill the screen. A Home Assistant **Panel** view gives the card the full page width.

Search recipe names and optionally include ingredients or preparation text. Open a recipe to adjust servings, check off ingredients and preparation steps, or send selected ingredients to a local shopping list where Tandoor is enabled. You can also use the recipe card for browsing and cooking without a shopping list.

**Remember my place in this browser** keeps your cookbook, search, open recipe, servings, checkmarks, and your scroll position in both the library and the open recipe. Use separate **Card IDs** when multiple Tandoor cards need independent positions.

**Next:** [Shopping Lists](Shopping-Lists) · [Backend Settings](Backend-Settings) · [Categories](Categories).
