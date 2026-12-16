# Shopping Lists

**English** · [Deutsch](Shopping-Lists-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Products](Products) · [Inventory](Inventory)

A shopping list records **what you want to buy**. It can contain reusable products and free-text entries. Its shopping quantities are independent of inventory stock: ticking Milk as bought does not book Milk into your pantry.

This guide uses **Groceries** as an example. Screenshots show the English interface with neutral example data. The Bananas forms illustrate entries maintained independently of inventory stock.

To keep entries, categories and configured chips from the original card, follow [Import from the Original Card](Data-Import). It creates a new local shopping list without automatically creating product records.

## 1. Create and configure the backend list

Open **HA List Manager → Lists** in the administration panel and choose **Create list**. This administration workflow requires an administrator; normal signed-in users can add, edit and complete purchases, save or edit products through the card, and use its other everyday actions. See [Permissions](Backend-Settings#permissions).

Choose **Shopping list** for a local list. Use **Bring!** only when linking an existing list from Home Assistant's official Bring! integration; see the Bring! section below.

![Complete Create shopping list dialog with all scope, dish and recipe options and Save and Cancel buttons](images/en/list-capitalization-b11.jpg)

*This is the complete local shopping-list form, including its bottom actions. Editing an existing list has the corresponding settings; its type is shown as fixed.*

### Backend list options

| Option | What it controls |
| --- | --- |
| Name | The backend list name. A card can separately use a custom display title. |
| List type | Local shopping or Bring!, chosen when creating the list. The type cannot be changed afterwards. |
| Icon | The list's icon. Without an override, the list-type icon is used. |
| Capitalize the first letter of free items | Off by default. Capitalizes a free name when creating or editing it; enabling the option does not retroactively rename entries. Linked product names remain unchanged. |
| Global categories | Whether saved global categories are offered in this list. |
| Categories of this list type | Whether shopping-type categories are offered. The list's own categories remain available. |
| Global labels | Whether global labels are offered. |
| Labels for this list type | Whether shopping-type labels are offered. The list's own labels remain available. |
| General item chips | Whether shared shopping/inventory quick-entry definitions are offered. |
| Item chips of this list type | Whether shopping-type chips are offered. The list's own chips remain available; to-do templates are a different workflow. |
| Use dishes in this list | Offers centrally maintained dishes as ingredient shortcuts in a local shopping card. |
| Use Tandoor recipes | Enables recipe search for this local shopping list. The Tandoor address and credentials are configured centrally under Settings, not separately on every list. |
| Search ingredients by default | Presets the ingredient-search checkbox in Tandoor recipe search. |
| Maximum recipes displayed | Limits recipe search results to 10, 25, 50 or 100. |
| Do not preselect small recipe quantities | Presets the option that excludes small-unit ingredients from the initial recipe selection. It is a selection aid, not automatic deletion of those ingredients. |
| Other units not preselected | Additional comma-separated, case-insensitive units to exclude from the initial selection. Built-in small units are already described in the interface. |

Save the form when finished. When disabling category or label scopes on an existing list, review the impact confirmation: existing entry assignments may be reassigned or cleared. The saved definitions and product defaults are not deleted by those scope switches.

### Capitalize free item names

**Capitalize the first letter of free items** is an optional backend-list setting, **off by default**. When creating or editing a free entry, `milk` can become **Milk**. It applies to free shopping, To-do and Bring! names created or edited through HA List Manager, including [Alexa intake](Alexa) into a local shopping list. No dashboard needs to be open for a backend import.

Enabling the option does not bulk-rename existing entries and does not change the name of a linked product. It is separate from the central Open Food Facts product-name defaults and from a card's display settings. Save it in **Create list** or **Edit list**; all cards using that backend list share the setting.

### Manage the list afterwards

Open the list under **Lists**. Its **Overview** shows its own categories, labels and chips, plus the available-content switches. These settings belong to the backend list and apply to every card showing it.

Use **Entries** to search and manage its shopping entries. **Create entry** opens the backend item form. **Edit list** opens its configuration; **Script connection** configures its optional script.

The list's own categories and labels use the priority **Global → Shopping lists → This list**, increasing to the right. Same-name definitions are combined in the picker. See [Categories](Categories) and [Labels](Labels) for scope examples and dynamic categories.

## 2. Add the dashboard card

In Home Assistant's dashboard card picker, choose the **HA List Manager shopping card** and select the desired list by its readable name in the entity field. Another card showing Groceries uses the same entries, rather than creating a second list.

The card editor controls presentation and everyday shortcuts, including title/icon/color, normal or expanded display, item/category sizes, quantity placement, product brand/package display, completed-item behavior and optional action buttons. These are **card settings**, separate from the backend list's category, label, chip and recipe availability.

For example, hiding labels in one card does not delete the backend labels or their assignments. Disabling global labels on the backend list changes which definitions are available to that list.

## 3. Add, search and edit shopping entries

In the card, enter an item name or EAN, choose a matching product when appropriate, set the count and use **Add**. The search and the button inside the input field provide access to suggestions or quick entries, depending on the card settings.

| Starting point | Result |
| --- | --- |
| Select a known product | Adds or increases a shopping entry linked to that product. Review any quantity/duplicate choice shown by the card. |
| Enter a new free-text name | Creates an ordinary shopping entry. A reusable product record is a separate choice. |
| Use a configured item chip | Performs its quick-entry action; a chip can refer to a product or to a free-text name. |
| Use a dish or recipe | Can add several selected ingredients. Review the selection and quantities first. |

Successful additions and quantity increases show their own confirmation, replacing an older removal message. Closing its right-hand **X** hides the message without undoing the action.

If two products share a name, check brand, package size and EAN before selecting one. Equal names do not make different product records interchangeable. For repeated purchases, selecting the intended product is more reliable than treating every same-name entry as the same thing.

Open an existing item to edit it:

![Complete compact shopping-item editor with quick actions and separately collapsible category and label sections](images/en/shopping-editor-b9.jpg)

*The icon bar below the title gives direct access to category, labels and item actions. Category and Labels are separate collapsible sections; the three-dot Item actions menu remains available beside Close.*

Click either section heading to open or close it. The browser remembers each section separately for this card and user. Closed headings still show the selected category or label count. The quick icons can change a category or labels while their sections are closed; draft values and the unsaved-change check remain active. Important product-assignment warnings and pending additions/removals stay visible outside the collapsed fields. Guidance about first saving a free-text item as a product collapses with its section. This compact editing view is also available for Bring! items.

**Show edit shortcuts** in the native card editor is on by default. On a local shopping list, its icons open the category picker, label picker, send-to-list dialog and chip creation; admins also see category-rule creation. The existing permission and confirmation rules still apply. Turning off the bar retains the fields and the three-dot menu. Bring! lists provide the **category** and **label** quick icons; their product editing remains available in the form.

On a wide screen, count, plus/minus buttons and package quantity sit in one row. On a phone, count and its buttons share the first row, with package quantity or description underneath. Category and label fields use the same full-width layout.

![Complete mobile shopping-item editor with count and plus/minus buttons above package quantity](images/en/shopping-editor-mobile-b8.jpg)

*The pending example requests three units of Milk, each with a package quantity of 1 l.*

Editing an existing item shows **Not saved yet** when its saved fields change. **Cancel** or Close then asks whether to discard those edits. Canceling that question keeps the form and its current position; **Save** stores the changes. These safeguards and the responsive fields also apply to Bring! item editing.

The **tap/hand button** in a category or label field opens the drop-down, and the **grid button** opens its chip popup. Choose a category directly; for labels, select several chips and use **Apply selection**. Save the item form afterwards. **Cancel** in the popup or parent form has its corresponding draft-only effect. See [Categories](Categories#select-a-category-on-an-entry) and [Labels](Labels#assign-labels).

### Item actions

For a local shopping list, open an existing item's edit dialog and use the three-dot **Item actions** menu or its corresponding quick icon. These shortcuts ask you to confirm before creating anything:

| Action | Who can use it? | Result |
| --- | --- | --- |
| Add to another list… | Normal users and admins | Choose another enabled local shopping list and a count, initially 1. The saved source entry stays unchanged. |
| Create chip for this list | Normal users and admins | Save a reusable quick-add chip for the current list. An existing same-name chip is reused. |
| Create category assignment | Admins | Create an exact-name rule in the current list for the selected saved category. General and dynamic categories cannot be used. |

For example, add **1 × Milk** from a weekly shopping list to a separate party shopping list. This is an additional request; it does not move the original entry or change inventory stock. Save any pending source edits before sending.

![Complete Add to another list dialog with destination, count and confirmation controls](images/en/item-send-b6.jpg)

The browser remembers the last successfully used destination for this user and source list and preselects it next time, provided it is still available. Review the destination before sending. A successful send appears near the top of the item editor, below its quick icons, and can be dismissed with **X**.

Only **local shopping lists** are destinations, not Bring!, inventories or To-do lists. If the destination already has the same linked product with compatible description and offer condition, its count can increase. A matching name alone does not merge different products or free-text entries. The destination uses its own category defaults/rules and available labels.

Creating a chip or name rule does not create a product or book stock. See [Creating chips](Chips-Dishes-and-Recipes#create-a-chip-from-an-item) and [Creating category rules](Categories#create-a-rule-from-an-item) for scope and duplicate handling. The Inventory card offers the same actions on saved individual products; To-do templates keep their separate workflow.

### Keep category and labels as product defaults

The local shopping-item form offers two separate, initially unchecked options for an item linked to a saved product:

| Option | What Save changes |
| --- | --- |
| **Use as the product category for this list** | Stores the selected saved category as this product's preference for this shopping list. It replaces an existing preference for this list; broader defaults and other existing entries stay unchanged. |
| **Also save labels on the product** | Adds or removes the labels offered in this list on the shared product, as well as saving the item's own labels. The preview lists the additions/removals and their scopes. |

![Complete shopping-item form with optional product-category and product-label defaults and the label-change preview](images/en/shopping-product-defaults-b9.jpg)

For example, choose **Drinks** for a linked Milk item and check the category option. After **Save**, future additions of that product to this list use Drinks. Selecting a different saved category later and checking the option replaces that list-specific preference. Leaving it unchecked changes only this shopping entry. A dynamic category must be saved permanently before it can be a product preference; General is not a saved product category.

**Product labels retain their own scopes.** A global or list-type assignment changed here can affect the product's defaults in other lists. A label belonging only to this list remains list-specific. Product assignments hidden by this list's settings, shadowed by a more specific definition, or belonging only to another list are retained. Existing shopping entries elsewhere are not rewritten. See the [label example](Labels#save-shopping-labels-on-the-product).

Both checkboxes take effect only with **Save**, not when ticking them or closing a picker. Without a saved linked product, they are disabled and explain how to save the item in the product database first. They do not silently create a product. Bring! and To-do entries do not offer these product-default options.

### Count, package size and description

| Value | Example | Meaning |
| --- | --- | --- |
| Count | 2 | How many units to buy. |
| Product package quantity | 250 g | The size of one saved product unit. |
| Amount or description on a free-text item | 250 g, or For breakfast | A measurement or a short note for that list entry. |
| Inventory stock | 3 | How many units are stored elsewhere; not changed by this shopping form. |

**2 × 250 g means two units of 250 g**, not 250 shopping units. Recognized measurements can show a total; arbitrary notes should not be interpreted as package sizes.

For linked products, the product's package quantity comes from its reusable record. Edit the product when its underlying package data is wrong. A different shopping count does not change the package size.

### Edit an entry in the backend

Open **Lists → Groceries → Entries**, then choose the entry, or use **Create entry** for a new one.

![Complete backend shopping-entry form with offer condition, description, count, saved and dynamic categories, labels and Save and Cancel](images/en/shopping-backend-item-b7.jpg)

The local shopping form contains **name**, **Only buy on offer**, optional **description**, **count**, saved **category**, an optional **dynamic category name**, and **labels**. It does not ask for inventory stock or to-do recurrence settings.

Use the saved-category search, the drop-down button or the grid button for the chip popup. A dynamic category is a one-off name in this list; **Save permanently** is a separate action if it should become reusable. An entry can have one effective category and several labels.

Colored category and label headings automatically use a readable light or dark foreground. This also keeps white labels readable; see [Header colors](Categories#header-colors-and-search-results).

### Search inside collapsed groups

**General → Automatically open groups while searching** is enabled by default in the native card editor. It applies when **Filter items while typing** filters the list entries; product suggestions or chip filtering alone do not activate it.

For example, searching for **Milk** opens a previously collapsed **Drinks** section when it contains a match. Category and label views both support this. Clearing the input, with the clear button or keyboard, restores the previous state: sections that were closed close again, while previously open sections stay open. The saved browser state is not changed by the search. During temporary opening, matching groups stay open and the collapse-all control is unavailable.

Disable **Automatically open groups while searching** to keep sections in their saved state during a search. This does not disable the list filter itself.

## 4. Mark items bought, change quantities or remove them

- Tick the item's checkbox after buying it. Completing an entry is different from deleting it, and can be reversed by reopening it.
- Use plus/minus to change its count. Reducing the last unit opens a removal confirmation instead of silently keeping a zero-count entry.
- Use **Remove from list** when the entry should be removed. The underlying saved product remains in Products.
- **Delete completed items** removes the completed entries after confirmation. Check the confirmation: this acts on completed entries in the list, not only a currently filtered search result.

The card can hide completed items or move them to the end. Its search behavior for hidden completed items is configurable. A hidden item is not necessarily deleted.

**Buying and stocking in are separate actions.** If you buy two cartons of Milk, mark the purchase as bought, then use the inventory workflow when putting those cartons away.

### Automatically remove completed items

Since **1.1.0**, admins can enable **Automatically delete completed items** when editing a local shopping list. A delay of zero deletes a newly completed entry immediately. With a delay, reopening the entry before the deadline cancels deletion. Deadlines survive Home Assistant restarts. Choose whether the card asks before manual completion. Existing completed entries are kept when the option is enabled.

### Sort items manually

Since **1.1.0**, choose **Manually with drag & drop** in the card editor to share an item order with other users of the local list. Move an item using its grip or arrow keys. The insertion line shows where it will land. New items appear at the end of their category. Manual moves stay within a category. Label grouping and Bring! lists have no drag grips.

## 5. Use categories, labels and the offer condition

Put an entry in a category such as **Fruit & vegetables**. Add labels such as **Breakfast** or **For guests** for additional properties across categories.

### Switch between category and label groups

The card editor offers **General → Switchable label grouping**. The default is **Disabled**. Choose **Enabled – initially categories** or **Enabled – initially labels** to add a grouping button to the options bar. The initial view applies until a choice is saved for this card in the current browser.

The button switches the displayed sections between categories and labels. A shopping item with **Breakfast** and **Organic** appears under both labels, with its label icons and colors. Both rows refer to the same entry: plus/minus, edits, completion and deletion update every representation. The overall item count remains unique; each group has its own counter. Entries without labels appear under **Without label**. The expand/collapse-all button operates on the current grouping, with separate saved states for category and label sections.

The saved category is unchanged. PDF and list notifications retain their existing category-based output. See [Label grouping](Labels#group-by-labels) and the [worked example](Categories-and-Labels-Example).

Typing a new category name can create a **dynamic category in this list**. It does not automatically become a global definition or a saved product default. See [Categories](Categories#dynamic-categories).

**Only buy on offer** is a separate checkbox. It adds the **Offer** badge next to the item name and is included in supported list notifications and PDF output. It works even if you do not use labels. It is a purchase hint: HA List Manager does not check shop prices or stop you ticking the item as bought.

### Filter offer items

The local shopping card's options bar contains **Offer filter** with three choices:

| Selection | Shown in the card |
| --- | --- |
| **All items** | Default: items with and without the offer condition. |
| **Without offer items** | Only items without the offer condition. |
| **Only offer items** | Only items marked Only buy when on offer. |

![Local shopping card with the offer-filter menu and all three choices](images/en/shopping-offer-filter-b9.jpg)

The browser remembers this selection for the current user and list. Search and completed-item visibility still apply. The filter only changes the card's displayed entries; PDF, list sending and **Delete completed items** retain their full-list behavior. It does not remove hidden items or check whether a shop currently has an offer. Bring! cards do not show this filter.

Selecting a choice also applies correctly on touch devices. Tap the desired menu row to switch between All items, Without offer items and Only offer items; no separate confirmation is required.

For Bring! lists, this marker is HA List Manager's local metadata; it is not a promise to synchronize Bring!'s own offer badge. The same distinction applies to HA List Manager's local categories and labels.

## 6. Keep a free-text item in the product database

Suppose you add Bananas occasionally and want it available as a reusable product independently of the current shopping entry.

1. Open the existing shopping item.
2. Choose **Save to product DB**. If matching products already exist, review them and link the appropriate one instead of creating an unnecessary duplicate.
3. Review name, optional EAN, brand, package quantity, image, category and labels. An EAN is **not required** for bananas or other manually maintained products.
4. Choose a saved category if you want a product category assignment. If the entry category differs, review the checkbox to move the shopping item too.
5. Choose **Create and link product**. For an already linked product, the action opens product editing instead.

![Complete Save to product DB dialog showing a saved category and separate checkbox to move the shopping entry](images/en/shopping-product-transfer-b8.jpg)

*This example selects a saved list-specific Fruit & vegetables category. The yellow section compares General with the new product category. Its checkbox is deliberately not selected: the product default is saved without moving this shopping item. The same rule applies when editing an already linked product.*

Removing the shopping entry later does not remove its linked product. The shared product database, rather than one particular list entry or browser's quick-entry history, provides that reusable record. Some quick entries are browser-local conveniences; they are not themselves product records.

Since **1.1.0**, the **Product actions** section in the item editor can create or link a product and optionally create a quick-add chip for this list. The section remembers whether it was open. Returning to the item editor restores the focus and scroll position.

### EAN lookup and dynamic category checks

**Look up EAN** retrieves information to review. Enter a numeric code of 4–32 digits. Validation and lookup messages appear below the EAN area; check the result before saving. External information may be incomplete or incorrect.

Refreshing a linked product preserves filled local fields when Open Food Facts has no value. Changed nonempty values are offered separately for review before saving; see [Review external product updates](Products#review-external-product-updates).

A dynamic or unrecognized category name is not accepted as a saved product default. The dialog shows a warning and blocks saving with that name. Save the category permanently first, choose a saved category or clear the product category. The field remains available for searching.

The selected product default can be Global, shopping-type or specific to this list. In this card dialog, only the checkbox moves the current shopping item; other existing entries stay unchanged. For the full assignment overview use **Category assignments** and **Different assignments** in the backend. The backend's separate category/product manager retains its intentional list-wide synchronization. See [Products](Products#product-category-defaults).

## 7. Receive inventory replenishments

Choose Groceries as the target in the **inventory list's** replenishment settings. The shopping list receives the resulting entries; automatic thresholds and quantities are configured on the inventory side.

For example, removing Milk from stock **2 → 1**, with minimum 2 and continuous replenishment enabled, sends **1 × Milk** to Groceries. The shopping quantity already there is not subtracted, since it may represent a different purchase request.

For grouped inventory products, the request uses the **group name**, with member products shown as buying options. It is not a request for the full quantity of every variant, and the shopping list does not become an inventory-group editor.

Fixed amounts, locks, resetting and manual shortage transfer are explained on [Inventory](Inventory). Marking a transferred request bought does not itself reset inventory stock or book the purchase in.

## Optional: receive Alexa entries

An administrator can assign an existing **Alexa Devices** list to this local shopping list under **HA List Manager → Alexa**; no extra card is needed. **Alexa input – recommended** imports and deletes the source by default. **Sync linked items** synchronizes linked status/deletion and optional quantities. **Sync including new local items** additionally sends future newly created open local entries to Alexa; switching modes does not send existing items.

Number-word recognition, measurement units and exact product matching are optional and initially off. With product matching enabled, `two Pepsi Lemon Zero` can increase a uniquely matching linked product by 2 without changing its package size. Recognized measurement amounts remain free items. Number words tolerate spaces and hyphens, such as `five hundred twenty-three grams flour`. Repeated source updates do not import the same quantity again. Aliases can explicitly select a product or replace a complete name, with several spoken expressions per target. Review the sync-mode warning and examples before enabling synchronization.

The dedicated **Test** tab previews recognition and the possible local action without changing lists or contacting Amazon, even with a target selected. **Status** contains existing-entry review, outgoing requests and the last 20 imports. See [Alexa](Alexa) and the [flow diagrams](Alexa-Flow) for setup, aliases and examples.

## 8. Chips, dishes and Tandoor recipes

Maintain shared shortcuts under **Chips & templates** and enable the relevant scopes for the shopping list. The card's visible chip limit/filter and popup options determine how they are displayed; the input-field button can open more choices.

Starting with **1.2.0b1**, the item field can suggest exact names from category rules as well as products. Enable **Show category rule names as chips** to also see those names in the grouped quick entries. [Category rules as quick entries](Chips-Dishes-and-Recipes#category-rules-as-quick-entries)

For a **local shopping list**, enabling **Dishes** offers centrally maintained ingredient sets. Enabling **Tandoor** provides recipe search using the central connection settings. The list's recipe result limit and initial ingredient-selection settings are backend options, while the actual recipe selection is reviewed in the card.

A dish or recipe can add several entries. Checking ingredient quantities first avoids mistaking a recipe measurement for the number of packages to buy. These actions affect the shopping list, not pantry stock.

See [Chips, Dishes and Recipes](Chips-Dishes-and-Recipes) for the backend fields, product links, bulk ingredient input and central Tandoor setup.

## 9. Bring! lists

Configure Home Assistant's [official Bring! integration](https://www.home-assistant.io/integrations/bring/) first. Create a HA List Manager list of type **Bring!** and select its external `todo.*` entity in the picker. This is the supported external-list path; a normal local shopping list does not need a manually entered external entity ID.

The backend detail shows the connected entity, synchronization information and any latest error. **Sync now** requests a source refresh. Changes in Bring! rely on its Home Assistant integration and cloud connection; they need not appear instantly in every client.

Names, quantities/details and completion states are synchronized through that connection. HA List Manager keeps its product links, categories, labels and offer marker as local metadata. Bring!'s own category set is not mapped onto HA List Manager's categories. Removing the HA List Manager link does not delete the external Bring! list or its items.

On a linked **Bring!** list, the Shopping card's chip menu can save automatic product and rule chips through the shared editor. The category picker also lets admins use categories inherited from the list type or global scope as a product assignment for this Bring! list. The resulting category and chip settings are stored in HA List Manager. [Manage shopping chips with a long press](Chips-Dishes-and-Recipes#manage-shopping-chips-with-a-long-press)

### Count and detail share one Bring! text field

HA List Manager separates them into readable controls and combines them for Bring!:

| Bring! value | Count | Amount or description |
| --- | --- | --- |
| `2` | 2 | Empty |
| `250 ml` | 1 | 250 ml |
| `2 x 250 ml` | 2 | 250 ml per unit |
| `Organic, mild` | 1 | Organic, mild |
| `2 x Organic, mild` | 2 | Organic, mild |

The multiplication sign `×` and compact forms such as `2x250ml` are also recognized when importing. In particular, **250 ml is one measured item, not 250 items**. Use the dialog's Bring! preview to check what will be sent.

Local dishes/Tandoor options and inventory replenishment targets are currently for **local shopping lists**; do not assume that every local-list feature is also available for a Bring! link.

## 10. Share the list, export PDF or run a script

| Feature | Configuration and behavior |
| --- | --- |
| Share | Configure an enabled destination under backend **Notifications** and assign it to this list for manual sending. With the card's Share option enabled, the button offers those destinations. Sending is an explicit action. |
| Automatic list notifications | Backend notification assignments can collect changes or send a full list, with their own event choices and delay. These are separate from the optional script connection. |
| PDF export | Enable the card editor's PDF export button. Use PDF in the header or the compact Actions menu on narrower cards. The export includes categories, shopping counts, completion markers and the offer condition. |
| Script connection | One optional script per list, with selected item events. See [Script Connection](Script-Connection) for setup, variables and examples. |

The PDF is generated from the **full shopping list**, including completed entries with their completion state; the current search or hidden-completed display does not turn it into a filtered export. A PDF is a document, not an interactive synchronized list or a database backup.

No Share button appears if there is no enabled destination assigned for manual sending. Optional header actions can be placed in the three-dot menu when the card is narrow.

**Notification output differs from PDF:** a full-list notification contains open entries only. The destination, format, automatic delay and event selection are explained in [Notifications](Notifications).

Status and error banners have a right-hand **X**. Closing a send confirmation does not send again or undo the send. See [Dismiss a message](Concepts#dismiss-a-message).

## Add items from a Home Assistant automation

Starting with **1.2.0b2**, choose **Add item to shopping list** in the Home Assistant automation editor. Select an enabled HA List Manager shopping list and enter an **Item name**. **Quantity** is optional and defaults to **1**. The action also supports linked Bring! shopping lists.

For YAML, open **HA List Manager → Lists → your list**. The list ID appears below the list name. Use **Copy list ID** to paste it into `list_id`. The ID stays the same when you rename the list.

This example adds a water filter when a binary sensor switches on. Replace the sensor entity and the list ID with your own values.

```yaml
alias: Add a replacement water filter to the shopping list
triggers:
  - trigger: state
    entity_id: binary_sensor.water_filter_replacement_due
    to: "on"
actions:
  - action: ha_list_manager.add_item
    data:
      list_id: "YOUR_LIST_ID"
      item: "Water filter"
```

**Every run adds the requested quantity.** If the matching item is already on the list, its quantity increases. A single exact product-name match links the entry to that product. With zero or multiple exact matches, the action uses free text and applies the list’s category rules when creating the entry. A linked product and a free-text entry with the same name are tracked separately.

## Example: from an occasional purchase to a reusable product

1. Add **Bananas**, count **2**, with **250 g** as the amount per unit. The card can show a 500 g total.
2. Use **Fruit & vegetables** as the category and **Breakfast** as a label. Optionally enable **Only buy on offer**.
3. Save the item to the product database without an EAN. Review its saved category and the separate move-item checkbox.
4. Mark it bought. Later remove the completed shopping entry if desired; the saved product remains available for future purchases.
5. If you track it in an inventory too, book the purchase into that inventory separately.

**Next:** [Products](Products) · [Inventory](Inventory) · [Categories and labels example](Categories-and-Labels-Example) · [Script Connection](Script-Connection).
