# Labels

**English** · [Deutsch](Labels-DE)

[Home](Home) · [Concepts](Concepts) · [Categories](Categories)

Labels describe additional properties. An entry can have several labels, such as **Breakfast**, **Organic** and **For guests**, while remaining in one category.

The table shows the default category view. Optional label grouping is explained below.

| Category | Labels | Result |
| --- | --- | --- |
| Drinks | Breakfast, Organic | Milk appears in Drinks with two label badges. |
| Cleaning | For guests | Cleaning supplies remain in their own section while sharing a label with other preparations. |
| Household tasks | Weekly | A to-do task uses labels without becoming a product. |

## Create a label

As an **administrator**, open **Labels** in the administration panel and select **Create label**. Normal signed-in users can assign the labels offered in their list cards; saved label definitions are managed by admins. See [Permissions](Backend-Settings#permissions).

![Complete Create label dialog with name, scope, icon, color and Save and Cancel buttons](images/en/create-label.png)

1. Enter a name, for example **Breakfast**.
2. Choose the **scope**: Global, a list type, or one specific list. Select the type or list when requested.
3. Optionally choose an icon and color. **Use default color** clears a custom color.
4. Choose **Save**.

The screenshot uses the English interface and the neutral Breakfast example.

## Scope and priority

Labels follow the same priority as saved categories:

**Global → List type → This list** — priority increases to the right.

In a list's selection, same-name definitions are combined. If **Breakfast** exists globally and specifically for Groceries, Groceries uses its own definition, while other lists can continue using the global one. Icons and colors help distinguish the resulting labels visually.

Each list controls whether global and list-type labels are available. A specific list's own labels remain available there. Defining a label for shopping lists does not make it available in every inventory or to-do list.

## Assign labels

The label search field has two buttons: the **tap/hand symbol** opens the existing drop-down list, while the **grid symbol** opens a searchable chip popup. This applies to the three list cards and the corresponding administration forms. You can continue typing to search.

![Label-chip popup with Breakfast and Organic selected and separate Apply, Clear and Cancel buttons](images/en/label-picker-b7.jpg)

In the popup, toggle several labels and choose **Apply selection** to copy that selection into the open form. **Clear selection** deselects the available labels in this popup; you still need **Apply selection** to use the change. **Cancel** leaves the form's previous selection unchanged. Finally, save the parent form to store its assignments. Closing the popup alone does not save the product or entry.

The popup respects the same list scopes and priorities as the regular selector. Product administration can show definitions from several scopes separately, with their scope/list shown beneath the name, because that editor manages the shared product's assignments across lists.

The **scope** describes where a label is available. The **assignment** describes which product or entry carries it. Creating a global label does not automatically attach it to every product or list entry.

Product labels belong to the reusable product record. Inventory displays these product labels, filtered to the definitions available in that inventory list; it does not have an independent label set on each stock record. Change them in the Inventory card's **Correct stock** form or through **Edit product**, remembering that the product is shared. The correction form puts labels between category and group selection; its label edits are saved with that form, while labels outside the list's enabled scopes are retained.

For example, if Milk has the global Organic label but Pantry disables global labels, Organic is hidden in Pantry's display and selector. Saving product edits through that inventory card retains the hidden assignment for other lists. New definitions and changed list scopes update the open shopping/inventory cards and their pickers without a page reload.

Inventory label badges remain visible when product details are hidden. Groups display the combined labels of their members, each label once; groups do not have a separate editable label assignment.

Shopping and to-do entries have their own label assignments. Product labels can supply defaults when creating a linked shopping entry. By default, changing an entry's labels only changes that entry; the local shopping form has an optional product-save checkbox as explained below. A later product-label change does not retroactively rewrite every existing shopping entry.

### Save shopping labels on the product

Enable **Also save labels on the product** in the linked local shopping item's Labels section to save the offered selection on its product too. It is **off by default**. The preview names labels being added or removed and their scopes. **Save** applies both the entry edits and these product changes; Cancel discards them.

For example, Cola has the global product labels **Drinks** and **Alcohol-free**, and **Sugar-free** exists for this shopping list. Remove Drinks, add Sugar-free and check the product option. Saving retains Alcohol-free, removes the global Drinks assignment from Cola and adds this list's Sugar-free assignment. Future additions in other lists can lose the Drinks default too; Sugar-free is offered only in its own list. Existing shopping entries elsewhere keep their own assignments.

Only labels offered by this list are changed. Product assignments hidden by disabled scopes, shadowed by more specific definitions, or belonging only to other lists are retained. Label definitions themselves are never deleted by this checkbox.

![Linked shopping-item editor showing optional product label saving and additions/removals with scopes](images/en/shopping-product-defaults-b9.jpg)

A free-text item shows the disabled checkbox and a hint to save it in the product database first. Bring! and To-do entries do not offer this shortcut. **Labels** can be collapsed independently of Category, with its state remembered in the browser. Quick label selection still works while closed. Important scope warnings and pending product changes remain visible; the free-item save-first hint collapses with its section.

### Filter labels

Since **1.1.0 Beta 3**, enable **Hide on list entries** in the label editor to use a label for filters and groups without showing its badge on every card row. For example, assign shop labels to products and filter the list before shopping. The label remains selectable in editors. Pickers list these **Filter labels** separately from **Other labels**.

## Group by labels

The shopping, inventory and to-do cards can switch between category sections and label sections. The saved category remains unchanged: only the card's view changes.

In the native Home Assistant card editor, find **Switchable label grouping**:

- Shopping and to-do cards: **General**.
- Inventory card: **Toolbar and actions**.

| Selection | Behavior |
| --- | --- |
| **Disabled** | Default. Keeps the existing view and hides the additional button. |
| **Enabled – initially categories** | Adds the button and starts with category sections. |
| **Enabled – initially labels** | Adds the button and starts with label sections. |

Use the new category/label button in the card's toolbar to switch views. Its tooltip describes the next action. The browser remembers the last choice for the card; the editor's initial view applies until a choice has been saved. The shared backend does not store this display preference.

Label sections use their label's name, icon and color. **Without label** appears first when needed, followed by the named labels in alphabetical order. The expand/collapse button operates on the current sections; category and label collapse states are kept separately.

### Readable group colors

All three list cards automatically choose black or white text and icons for colored category and label headers. Light backgrounds such as white or yellow use a dark foreground; dark backgrounds use a light foreground. Dates, counters, warnings and chevrons remain readable too. The chosen background color, header sizes and spacing are preserved; no extra color setting is required.

### One entry, several views

Milk with **Breakfast** and **Organic** appears in both sections. These are two views of the **same entry**:

| Action on either view | Result |
| --- | --- |
| Increase or decrease the quantity | Every view shows the new quantity. |
| Edit the entry | Every view shows the saved changes. |
| Complete a shopping item or to-do task | Its completed state changes everywhere. |
| Delete the entry | It disappears from every label section. |
| Remove one assigned label | It leaves that section and remains under its other labels. |

Removing the last label moves the entry to **Without label**; it does not delete it.

The card's total counts each original entry once. Section counters count what appears in their own section, so their sum can exceed the card's total. Inventory stock is shared in the same way: two views of stock 3 still mean **3 units**, not 6.

An inventory group stays together and appears under the combined labels of its member products. Its members' stock and the group's minimum remain unchanged. Inventory labels come from the shared product record, so changing those labels can also affect its views in other inventory lists.

This switch changes the dashboard view. PDF exports and centrally sent list messages keep their existing category-based organization. For the complete Milk example, see [Categories and Labels: Worked Example](Categories-and-Labels-Example#3-show-the-same-entry-under-two-labels).

## Categories and labels are different

- Use a **category** for an entry's main classification and its section in the category view.
- Use **labels** for additional properties and optional alternative sections in the label view.
- A typed new category name can form a **dynamic category**. Labels are selected from saved definitions; typing into label search alone does not create a dynamic label.

For shopping items, **Only buy on offer** is also available as a separate option. You do not need to create a label to use that purchase condition.

Deleting a label definition removes its assignments; it does not delete the products or entries that carried it. Disabling a scope on one list is a different operation with its own assignment-impact preview.

**Next:** [Worked example](Categories-and-Labels-Example) · [Products](Products).
