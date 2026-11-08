# Inventory, Groups and Replenishment

**English** · [Deutsch](Inventory-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Products](Products) · [Categories](Categories)

Inventory records **what you have in stock**. Each inventory list has its own stock, minimum quantities, groups and replenishment settings. The shared product database describes the products; shopping lists record what you want to buy.

This guide uses **Pantry** as the inventory and **Groceries** as the shopping list. Screenshots show the English interface with neutral example data. Long dialogs are shown as one continuous image, including their bottom actions.

As an **administrator**, create an inventory under **Lists → Create list → Inventory list**. Its backend configuration offers name/icon, global and inventory-type category/label availability, and general/inventory-type item-chip availability. Its own definitions remain available. These availability switches are separate from replenishment settings and from each card's visual options.

Normal signed-in users can operate the Inventory card, including products, stock corrections, groups, undo, manual shortage transfers and lock resets. The administration panel and list-wide replenishment configuration remain admin-only. See [Permissions](Backend-Settings#permissions).

For an existing inventory in the original card, use [Import from the Original Card](Data-Import). From **1.0.0b5**, inventory import can optionally copy its old EAN To-do database into the shared product database and link the stock to matching products. Without that option, it creates basic products without EANs. Groups, minimum stock and replenishment must still be configured afterwards.

## Where to find things

| Task | Where |
| --- | --- |
| Add products, edit stock or manage groups | Inventory card for normal users and admins; also Administration panel → Inventory for admins. |
| Configure the target shopping list and default replenishment rule | Admin only: Administration panel → Inventory → select the list → Restock. |
| Override the replenishment rule for one item or group | Admin only: edit that inventory item or group in the administration panel. |
| Book everyday stock changes | Inventory dashboard card, including its plus/minus controls. |
| Review and manually transfer shortages | Inventory card → three-dot Actions menu → Transfer shortage. |
| Add one saved inventory item to a shopping list or save it as a chip | Open the item in the card → three-dot Item actions menu. |
| Switch between category and label sections (from 1.0.0b4) | Card editor → Toolbar and actions → Switchable label grouping. |
| Temporarily open search results (from 1.0.0b5) | Card editor → Input and transactions → Automatically open groups while searching. Requires Filter items while typing. |

### Optional label view

From **1.0.0b4**, set **Toolbar and actions → Switchable label grouping** in the card editor to **Enabled – initially categories** or **Enabled – initially labels**. The default **Disabled** keeps the existing display. An enabled setting adds a grouping button to the toolbar; the last selection is saved for this card in the current browser and overrides the initial view.

Inventory uses the product labels available in this list. Milk with **Breakfast** and **Organic** can appear under both label headings, with the labels' icons and colors. Both rows share the same stock record: a booking, correction, edit or removal updates every representation. The overall item count and stock are not multiplied. Products without labels appear under **Without label**. Expand/collapse-all applies to the active grouping, with separate saved states for category and label sections.

An inventory **group remains one unit**. In label view it appears under the combined labels of its member products; its shared stock, minimum and replenishment behavior remain unchanged. Product categories and the existing PDF output also remain unchanged. See [Label grouping](Labels#group-by-labels) and the [worked example](Categories-and-Labels-Example).

The normal category view also shows a group's member labels, with each label shown once. Label badges stay visible when product details are hidden. Items and groups are sorted together alphabetically by their displayed names within each section; the configured category order is kept.

From **1.0.0b5**, colored category and label headings automatically use a readable light or dark foreground. This also keeps white labels readable; see [Header colors](Categories#header-colors-and-search-results).

### Search inside collapsed groups

From **1.0.0b5**, **Input and transactions → Automatically open groups while searching** is enabled by default in the native card editor. It applies when **Filter items while typing** filters the list entries; product suggestions or chip filtering alone do not activate it.

For example, searching for **Milk** opens a previously collapsed **Drinks** section when it contains a match. Category and label views both support this. Clearing the input, with the clear button or keyboard, restores the previous state: sections that were closed close again, while previously open sections stay open. The saved browser state is not changed by the search. During temporary opening, matching groups stay open and the collapse-all control is unavailable.

Disable **Automatically open groups while searching** to keep sections in their saved state during a search. This does not disable the list filter itself.

## 1. Add a product and its stock

Open **Inventory** in the administration panel, select Pantry and choose **Add product**. Search by name, brand or EAN. The search shows at most 100 matches; narrow the search if needed. The button inside the field opens the available choices.

If the product is missing, choose **Record new product**. Save its details first, then complete its inventory assignment. This creates one reusable product plus one stock record in Pantry.

![Complete Add product to inventory dialog](images/en/backend-inventory-add-b7.jpg)

| Setting | Meaning | Example |
| --- | --- | --- |
| Stock | Number of units currently stored in this inventory. | 3 cartons of milk. |
| Minimum stock | Threshold used for shortage checks and minimum-based automatic rules. Leave empty to disable that threshold. | Minimum 2 cartons. |
| Restock rule | Use the list standard, choose an individual rule or explicitly disable automatic replenishment. | Milk follows the list standard. |
| Fixed replenishment quantity | Shown when this item uses its own Fixed quantity rule. | Order 6 cartons of milk when below minimum. |
| Category | Use the product default or choose an override for this inventory list. | Drinks. |

For **Milk, 1 l**, stock 3 means three units of the product. The package size remains 1 l; entering stock 3 does not change it to a 3 l product.

An item is **below minimum** when stock is strictly lower than the minimum. Stock 2 with minimum 2 is not yet a shortage. A minimum is not an automatic order by itself: the target list and applicable rule must also be configured.

### Create a product through the card

For a new product, the Inventory card's **Record** mode opens the product-and-stock form. Enter the product details, initial stock and optional minimum, then save. This saves the reusable product and its assignment to the selected inventory list. Product details and stock still have their separate roles.

![Complete Inventory card new-product form for Oat drink, initial stock 1 and no minimum](images/en/inventory-add-b7.jpg)

*This unsaved example records Oat drink with an initial stock of 1 and leaves the minimum empty. The Milk example in the backend form above uses stock 3 and minimum 2 instead.*

### Category and label choices

Category and label search fields offer the **tap/hand button** for the drop-down and the **grid button** for a searchable chip popup. **Correct stock** includes labels between category and group selection. Its category belongs to the inventory entry; its labels belong to the shared product.

For example, assigning **Breakfast** to Milk here also changes that product's label assignment elsewhere. Labels outside this inventory list's enabled scopes remain saved even though this form does not offer them. Shopping and To-do entry labels remain separate.

![Complete Correct stock dialog with quick icons, separate collapsible category and label sections, and group selection](images/en/inventory-editor-b9.jpg)

From **1.0.0b9**, **Category** and **Labels** open and close independently. The browser remembers their states for the card and user; the headings show the category and label count while closed. The quick icons still change either selection without expanding its section. Collapsing does not discard edits or bypass the unsaved-change check.

![Complete product editor opened from inventory with its return button](images/en/product-editor-b8.jpg)

**Edit product** opens the product details. **Back to inventory item** returns to the pending stock/correction form; its stock, minimum and other draft choices are retained. Saving the product updates the shared product and returns there too. It does not save a pending stock correction: save that parent form separately.

The correction form's icon bar opens category, labels and the saved item's actions directly. Admins also get category-rule creation. **Show edit shortcuts** in the native card editor is on by default; the existing fields and Item actions menu remain available when it is off. The icons have the same permissions and confirmations as the menu.

Changed inventory or product fields show **Not saved yet**. Closing or canceling a changed form asks whether to discard its edits; canceling the question keeps the draft. Product editing and inventory stock correction remain separate forms.

Select one category, or select several labels and use **Apply selection**, then save the parent form. Choosing **Use product default** where offered restores category inheritance; it does not change stock. Canceling the form discards these draft edits. See [Categories](Categories#select-a-category-on-an-entry) and [Labels](Labels#assign-labels).

The admin-only inventory-entry editor offers the same two category-field actions alongside its stock and replenishment settings.

![Complete backend inventory-entry editor with category drop-down and popup buttons](images/en/backend-inventory-editor-b7.jpg)

Shared category, label and chip changes continue to reach open cards without a page reload. Background updates retain the open draft, focus and scroll position.

## 2. Book stock in or out

The inventory card has four modes, available through **Select mode** in its Actions menu. Depending on the card configuration, mode buttons can also be shown directly.

| Mode | What it does |
| --- | --- |
| Add stock | Adds the selected quantity to existing stock. For a new inventory product, opens the assignment dialog. |
| Remove stock | Removes the selected quantity from existing stock. Successful removals can trigger automatic replenishment. |
| Record | Opens the product/inventory dialog so you can review details before saving. |
| Correct | Opens an existing inventory entry to set the actual stock, rather than booking another delivery or removal. |

For example, Milk stock **3 → 5** after stocking in two cartons; **5 → 4** after taking one out. Use a correction if you count the shelf and discover there are actually three cartons.

If **Correct** cannot find an inventory assignment, the message offers **Record**. This opens the existing product/stock dialog with stock 0 so you can enter the actual amount before saving; the button alone does not book stock.

Stock does not become negative. If you try to remove an already empty item, a configured replenishment workflow can ask whether to add another shopping request instead. This requires an explicit decision; scanner requests that need confirmation must be resolved in the interface.

The Actions menu also contains **QR codes for booking modes**. These four codes select the inventory and its mode for an active compatible scanner. Use the codes generated for your own inventory; they are not product barcodes.

For device registration, fixed versus active/default routing and pending scans, see [Scanners](Scanners). Fixed-route devices intentionally ignore these mode codes.

### Undo a mistaken booking

The card offers **Undo** for **60 seconds**, with a countdown. Reloading the same browser tab restores the remaining time; it does not start a fresh 60 seconds. After expiry, the button disappears. A Home Assistant backend restart or a later conflicting change can invalidate the undo.

If the booking also created a shopping order, the undo dialog can offer **stock only** or **stock and order**. Reversing the order requires the affected shopping entry to be unchanged. Review the offered action before confirming. This is a quick undo for the latest booking, not a permanent multi-step history.

Status and error banners can be closed with their right-hand **X** from **1.0.0b7**. This does not reverse the booking. Closing the booking text leaves **Undo** available until its remaining 60-second window expires. See [Dismiss a message](Concepts#dismiss-a-message).

### Item actions

In an existing item's stock or product-edit dialog, open the three-dot **Item actions** menu. **Add to another list…** adds a chosen quantity to another enabled local shopping list without removing stock. For example, add one pack of Milk to Groceries while leaving Pantry's stock unchanged. It copies the saved item; save pending edits first. From **1.0.0b9**, the browser preselects the last successfully used destination for this user and source list if it is still available. The success message appears near the top of the correction dialog, below the quick icons, with an **X** to dismiss it.

The same menu offers **Create chip for this list**. Administrators can also create an exact-name category rule for this list when a permanently saved category is selected. See the [action table and destination example](Shopping-Lists#item-actions), [Chips](Chips-Dishes-and-Recipes#create-a-chip-from-an-item) and [Category rules](Categories#create-a-rule-from-an-item). These actions are for saved individual items, not groups, unsaved new products or pending scanner dialogs.

## 3. Group interchangeable products

A group combines variants that can satisfy the same need, such as two brands of milk. The member products keep their own stock; the group's stock is the **sum of its members**.

In the administration panel, select Pantry and choose **Create group**. Enter a name, optionally set a minimum and category, choose the replenishment rule and select at least two members. Save the group.

![Complete inventory group editor with selected members, removal buttons and separate candidate search](images/en/backend-inventory-group-b7.jpg)

*The neutral **Milk supplies** group contains **Milk (3)** and **Oat drink (2)**, with a combined stock of **5**. Its minimum applies to that combined stock.*

### Example: two products for one need

| Member | Stock |
| --- | --- |
| Milk | 3 |
| Oat drink | 2 |
| **Milk supplies total** | **5** |

Give the group a minimum of **2**. Its combined stock can fall from 5 to 4, 3 and 2 without being below minimum. A further removal leaves **1**, which is below the group minimum.

When using group controls in the card, select the actual variant being booked. A product barcode identifies that variant directly. Stock remains attached to the individual products, so you can still see which product is available.

### Group rules and membership

- A group needs at least **two members**, and an inventory item can belong to only **one group**.
- The editor shows current members above **Add members**, independently of the search. The search shows up to 100 candidates; it does not hide the selected-member overview. Use a member's **×** button to remove it from the draft. Additions and removals take effect only when you save.
- While grouped, the **group's replenishment rule and minimum** determine replenishment for those members. Individual rules remain saved and apply again when the item is no longer grouped.
- To move a member from another group, enable **Show already grouped items**. The move must be confirmed before saving.
- A group left with fewer than two members is dissolved. Dissolving a group keeps its member products and stock.

### What arrives on the shopping list?

A grouped replenishment uses the **group name**, such as **Milk**, with the contained product variants shown as buying options. It does not order the full quantity separately for every member, and it does not create an editable inventory group on the shopping list.

See [Shopping Lists](Shopping-Lists) for managing the resulting purchase entries, completing them and saving reusable products.

## 4. Configure automatic replenishment

Open **Administration → Inventory → Pantry → Restock**.

![Complete automatic replenishment dialog showing the target list, default rule and optional standard quantity](images/en/inventory-restock.png)

*The list default and optional standard quantity are separate from item/group overrides. Leaving a fixed standard quantity empty requires individual configured amounts.*

1. Enable **Automatic replenishment**.
2. Choose the **target shopping list**. Currently, this picker offers local HA List Manager shopping lists.
3. Choose the **standard rule for items without their own setting**.
4. If using Fixed quantity, optionally enter a **standard quantity**.
5. Save, then review any individual item or group overrides.

The list standard is a fallback, not a rule forced onto every product. In the item or group dialog, **Use list standard** includes the current standard in its label. Choosing **No automatic restocking** explicitly excludes that item or group. Turning the list's automatic replenishment off stops automatic orders for the list, including individual overrides; manual shortage transfer remains a separate action.

### Choose a rule

| Rule | Trigger and quantity | Example |
| --- | --- | --- |
| No standard rule | Only items/groups with their own enabled rule use automatic replenishment. | Configure every desired item separately. |
| Continuously replenish below minimum | A successful removal that leaves stock below minimum sends the quantity removed. Further removals below minimum do the same. | Minimum 2: Milk 2 → 1 sends 1; 1 → 0 sends another 1. |
| Fixed quantity below minimum | A successful removal leaving stock below minimum sends the configured fixed amount once, then sets a lock. Requires a minimum and a fixed amount. | Milk minimum 2, fixed amount 6: stock 2 → 1 sends 6. |
| Every removal 1:1 | Sends the actual quantity removed, regardless of minimum. | Remove 2 cartons while stock is still high: send 2. |

For the continuous rule, a removal of several units is one booking: if its resulting stock is below minimum, the **whole quantity removed** is sent. It is not the same calculation as the manual shortage button.

### Example: list standard plus an individual override

Set Pantry's standard to **Every removal 1:1**. An item using the standard sends one shopping unit whenever you remove one unit. Give Milk its own **Fixed quantity** rule, a minimum of **2** and an amount of **6**. Milk now follows that rule instead of the list standard. If Milk belongs to a group, configure these values on the **group** instead.

### An optional fixed standard quantity

If the list standard is Fixed quantity, a shared quantity is optional:

- **Standard quantity 6:** items/groups using the list standard inherit 6.
- **Standard quantity empty:** inherited Fixed quantity alone sends nothing. Set an individual Fixed quantity rule and amount for each item/group you want to replenish.
- An individual Fixed quantity amount takes precedence over the list's amount.

Simply saving a rule or correcting a stock number is not an automatic removal booking. For stock that is already low when you start, review the manual shortage preview below.

## 5. Understand the fixed-order lock

After a successful fixed order, further automatic fixed orders are blocked for that item or group. The lock also blocks it in the **manual shortage transfer** dialog.

The lock is cleared by stocking in, changing the stock value manually, or choosing **Reset lock**. Reset controls are available in the inventory administration edit dialog and in the card's shortage dialog. The card can optionally display a small flag marker.

**Resetting the lock does not send anything.** It also does not delete the shopping order or erase the recorded last transfers. A subsequent qualifying stock removal can order again; a manual transfer still requires its transfer button.

The reset is triggered by stocking in even when the resulting stock is still below minimum. Keep that in mind when booking part of a delivery: another removal below minimum can trigger the next fixed order.

## 6. Review shortages and transfer them manually

In the inventory card, open **Actions → Transfer shortage**. Opening this preview does not send an order.

The manual quantity is always:

**Shortage = minimum stock − current stock**, for entries or groups below minimum.

| Situation | Manual result |
| --- | --- |
| Stock 5, minimum 6, automatic fixed amount 6, no lock | Send **1**, not 6. |
| Same stock and minimum, active lock | Skip the item until the lock is reset. |
| Stock 0, minimum 2, already 1 on the shopping list, no lock | Send **2**. The existing 1 is only information. |

Existing shopping quantities are **never subtracted**: someone may already have added milk for a different purpose. Review that information before confirming a new order.

![Complete shortage preview showing a locked item, reset button and disabled transfer action](images/en/inventory-shortage.png)

*Milk is below minimum but already locked after its fixed order. It is excluded from transfer until the lock is reset. Reset lock is a separate action and does not send another order.*

The popup shows the target list, current stock, minimum, shortage and quantities already on the shopping list. Use **Explanation of transfer** for the general rules and **Show details** for an item's additional information.

The last **manual** and **automatic** transfers are stored separately, including time, quantity and destination. Their information remains after a lock reset. Transfers made before recording was introduced cannot be reconstructed; missing history does not prove that no older order was placed.

After reviewing the preview, use the transfer button to send the displayed **unlocked** quantities. For a Fixed quantity source, a successful manual transfer sets the lock too, even though its manual quantity was calculated from the shortage. Sources without such a lock can be transferred again: reopening the popup is not automatic duplicate protection.

## Common questions

**Which settings belong to the card?** The card editor controls the start mode and optional inactivity reset, camera button, input/quantity controls, filters, hidden-item/detail visibility, grouping, chips, lock flag, PDF button and normal/large presentation. These do not replace backend list defaults or per-item/group replenishment rules. Divider spacing defaults to 10 above and below and also works with the line hidden.

**Can I export this inventory?** Enable PDF export in the inventory card and use its PDF action. This creates a document of the inventory, not a database backup; use [Backup and Restore](Backup-and-Restore) for recoverable database snapshots.

**Why was nothing ordered?** Check the list's automatic switch, target, effective item/group rule, minimum, fixed amount and lock. Stock equal to the minimum is not below it. A grouped product follows its group, and an inherited Fixed quantity with an empty list amount needs its own configured amount.

**Does buying on the shopping list increase stock?** No. Book the purchase into inventory when you put it away.

**Does removing an inventory assignment delete the product?** No. The reusable product record remains in the product database. Dissolving a group also keeps its members and their stock.

**Can I use categories and labels here?** Yes. Inventory categories can inherit product defaults or override them in this list; labels provide additional properties. See [Categories](Categories), [Labels](Labels) and the [worked example](Categories-and-Labels-Example).

**Can bookings, scans and replenishments run my own script?** Yes. See [Script Connection](Script-Connection) for the per-list setup, available events, variables and notification/speech examples.

**Why is this inventory missing from Notifications → Assign lists?** Central list notifications currently support shopping, Bring! and to-do lists, not inventory lists. Use the inventory's script connection for stock/scanner feedback. [Entity history](Entity-History) is another separate feature, not product stock.
