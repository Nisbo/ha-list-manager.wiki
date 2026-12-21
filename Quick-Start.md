# Quick Start

**English** · [Deutsch](Quick-Start-DE)

[Home](Home) · [Concepts](Concepts)

This guide starts after installation of **HA List Manager**. Follow the [Marketplace installation guide](https://github.com/Nisbo/ha-list-manager#installation) and restart Home Assistant after installation. Then add **HA List Manager** under **Settings → Devices & services → Add integration**.

The administration steps below require an **administrator**. Once the lists and cards are set up, normal signed-in HA users can use the list cards. Editing the dashboard itself follows Home Assistant's dashboard permissions. See [Permissions](Backend-Settings#permissions).

The screenshots use the **English interface** and neutral example data: **Groceries**, **Pantry** and **Household tasks**.

If you already use the original shopping-list card, an administrator can [import its shopping, To-do or inventory data](Data-Import) instead of starting with empty lists. Inventory import can optionally copy the old EAN To-do database into the shared product database. Without list entries, categories and configured chips can be copied while the new list stays empty; the optional EAN catalog can still be imported.

## 1. Create your lists

Open **HA List Manager → Lists → Create list** in the administration panel. Enter **Groceries**, choose the shopping-list type, review the available shared content and save the form.

![Complete English Create list form with neutral Groceries example and bottom actions](images/en/list-capitalization-b11.jpg)

Repeat for **Pantry** as an inventory list and **Household tasks** as a task list. The list type determines the available workflows and cannot be changed after creation.

The list form also offers **Capitalize the first letter of free items**, off by default. It applies when creating or editing free names, for example `milk` becoming **Milk**. Enabling it does not retroactively rename existing entries; linked product names remain unchanged. It also applies to tasks and local shopping items received from Alexa.

You can start without categories or labels. To add them later, create a category such as **Drinks** and a label such as **Breakfast** in the administration panel, then make the relevant scopes available to the lists. [Concepts](Concepts) explains their priority and how dynamic categories differ.

## 2. Add Milk to Pantry

Open **Inventory**, select **Pantry** and choose **Add product**.

Search for **Milk** by name, brand or EAN. The field's button opens the choices; at most **100 matches** are displayed. Narrow the search if needed. If the product is missing, choose **Record new product**, save its details, then finish the inventory assignment. An EAN is optional; our example is Milk with a package size of **1 l**.

![Complete English inventory-assignment form for Milk with stock 3 and minimum 2](images/en/backend-inventory-add-b7.jpg)

- Set **Stock** to **3** and **Minimum stock** to **2**. These are product units: three one-litre cartons, not a three-litre product.
- For this first example, choose **No automatic restocking**. A minimum alone does not place orders. Leave the minimum empty if you do not want a threshold.
- Keep **Use product default**, or select a category for this inventory entry. The information below the field explains the effective category.
- Save the assignment.

The product is now stored in the shared product database, and its stock belongs to Pantry. Nothing has been added to Groceries by this step.

## 3. Connect the dashboard cards

Edit a Home Assistant dashboard and open the card picker. Search for **HA List Manager** and select the card for the corresponding workflow:

| Card | Backend list |
| --- | --- |
| HA List Manager – Inventory | Pantry |
| HA List Manager – Shopping list | Groceries |
| HA List Manager – To-do list | Household tasks |

In each card editor, select the existing list by its readable name in the entity field and save. Home Assistant creates that list entity automatically; you do not need to type an internal ID. The example below shows the inventory card's list selection and settings; the other two cards follow the same principle.

![English inventory card editor with Pantry selected and complete visible option groups](images/en/card-editor.png)

Adding another card for Pantry displays the same stock; it does not create a separate inventory. Presentation options belong to the card, while shared list configuration remains in the administration panel.

## 4. Try the everyday workflow

These actions are available to **normal signed-in users as well as administrators**.

![Complete English cards for Pantry, Groceries and Household tasks](images/en/home-cards.png)

**Shopping:** Add **Milk** or **Bread** in Groceries. Select an existing product or use a free-text item, set the count and add it. Mark the item complete after buying it. Removing it later does not delete its product record.

**Inventory:** Stock Milk in or out with the card's modes or quantity controls. A mistaken booking can be undone for **60 seconds**, with a countdown. Reloading the same browser tab restores the remaining time; after expiry the button disappears.

**To-do:** Add **Clean the fridge** in Household tasks. Tasks can have categories, labels and dates without creating products.

Buying Milk and putting it away are separate actions. Complete the purchase in Groceries, then book the actual stock into Pantry.

## Continue when ready

- [Products](Products), [Categories](Categories), [Labels](Labels) and the [worked example](Categories-and-Labels-Example) explain shared records and organization.
- [Shopping Lists](Shopping-Lists), [Inventory](Inventory) and [To-do Lists](To-do-Lists) cover the full workflows and their backend options.
- [Scanners](Scanners) explains hardware routing and pending requests. Its simulator performs real bookings; review the target first.
- [Alexa](Alexa) connects an existing Alexa Devices list to one local shopping list. Start with **Alexa input – recommended**. The two sync modes optionally synchronize linked items or also send future new local items. Aliases can select a product or replace a full name. Its Test tab is read-only and needs no Amazon connection; [flow diagrams](Alexa-Flow) show the outcomes.
- [Script Connection](Script-Connection) and [Notifications](Notifications) cover optional spoken feedback and list delivery. Administrators configure these separately.
- [Backend Settings](Backend-Settings) maps the management pages. Read [Backup and Restore](Backup-and-Restore) before experimenting with restoration or major data changes.

## Optional link lists

For website shortcuts and HA destinations, see [Link Lists](Link-Lists). Since **1.2.0b3**, open **Lists → Link lists** to create a list, then add a dashboard card or enable the separate sidebar entry.

## Optional: long-term entity history

Entity history has its **own dashboard card**. As an administrator, use **Entity inventory** to add/manage tracked HA entities, import older history and inspect measurements. It is independent of product stock and the three list cards above. See [Entity History](Entity-History) and [History Card](Entity-History-Card).

**Languages:** All guides are available in English and German. Use the language links at the top to switch to the same topic; each page uses screenshots from its matching interface language.
