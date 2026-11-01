# Categories and Labels: Worked Example

**English** · [Deutsch](Categories-and-Labels-Example-DE)

[Home](Home) · [Concepts](Concepts) · [Categories](Categories) · [Labels](Labels)

This example uses a shopping list called **Groceries**, an inventory called **Pantry** and a product called **Milk**. The names are illustrative; you can use your own lists and products. An administrator sets up the shared definitions; normal signed-in users can then operate the three list cards.

## 1. Define the shared organization

Create a global category **Drinks** and a global label **Breakfast**. Enable global categories and labels in Groceries and Pantry.

Save Milk as a product with a package quantity of **1 l**, a global category assignment of **Drinks** and the label **Breakfast**. An EAN is optional.

## 2. Track stock separately from shopping

Assign Milk to Pantry with stock **3**, minimum **2**, and **Use product default** for its category. It appears under Drinks.

Add **2 × Milk** to Groceries. The shopping quantity is **2**, while Pantry still has stock **3**. Completing the shopping item does not book stock into Pantry.

```mermaid
flowchart TD
    P[Product: Milk / package size 1 l]
    P -->|Assign to Pantry| I[Inventory: stock 3 / minimum 2]
    P -->|Add to Groceries| S[Shopping item: quantity 2]
    C[Saved category: Drinks] -->|Product default| P
    L[Saved label: Breakfast] -->|Assign to product| P
    I -->|Optional configured replenishment| S
    F[Free-text item: charcoal] -->|Type Weekend barbecue| D[Dynamic category in Groceries]
    D -->|Save permanently in category management| R[Reusable saved category]
    R -->|Can now be selected| PD[Product category default]
```

The arrows describe available workflows. Replenishment must be configured separately; this example does not enable it automatically. A shopping item can also remain free text without a product record.

## 3. Try a more specific definition

Create another **Drinks** category for the **shopping list type**, with a different icon or color. Then create a **Drinks** category specifically for **Groceries**.

| List | Effective Drinks definition | Why |
| --- | --- | --- |
| Groceries | Groceries-specific | This list has the highest priority. |
| Another shopping list with global and type categories enabled | Shopping list type | The type definition overrides Global. |
| Pantry with only the global Drinks definition available | Global | Shopping-type definitions do not apply to inventory. |

**Global → List type → This list**

The picker shows one effective Drinks choice. The underlying definitions remain separate. Labels use the same priority when you create same-name label definitions in different scopes.

## 4. Give Pantry a different product default

Create an inventory category called **Chilled products**. In Milk's product category assignments, choose it for **Pantry** under the different assignments.

Pantry's **Use product default** now resolves to Chilled products. Groceries can still use Drinks. This demonstrates two different questions: which category a product defaults to in a list, and which same-name category definition supplies its appearance.

## 5. Use a one-off dynamic category

Add a free-text shopping item called **Charcoal** to Groceries. Edit it and type **Weekend barbecue** as a new category name. Save the item.

The category groups entries in Groceries. It is not a global definition and is not automatically a saved product category.

If you later choose **Save to product DB** for Charcoal, the unsaved category produces a warning. To keep it as a product default:

1. As an administrator, open **Categories → Dynamic**.
2. Find Weekend barbecue in Groceries and choose **Save permanently**.
3. Review the category's scope and save it.
4. Return to the shopping item's product dialog, select the saved category and save the product.

Alternatively, choose another saved category or clear the category in the product dialog. If you choose a different category, review the checkbox that offers to move the current shopping item too.

## The resulting setup

| Object | What it stores |
| --- | --- |
| Milk product | Name, 1 l package size, category defaults and Breakfast label. |
| Pantry inventory entry | Stock, minimum stock and the category effective in Pantry. |
| Groceries shopping item | Requested count and its own list-entry details. |
| Weekend barbecue | Initially a local dynamic name; a saved definition only after permanent adoption. |
| To-do task such as Clean the fridge | Independent task; categories and labels work without a product. |

**Next:** [Products](Products) · [Categories](Categories) · [Labels](Labels).
