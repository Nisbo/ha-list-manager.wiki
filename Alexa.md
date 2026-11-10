# Alexa Shopping Input

**English** · [Deutsch](Alexa-DE)

[Home](Home) · [Shopping Lists](Shopping-Lists) · [Products](Products) · [Backend Settings](Backend-Settings)

From **1.0.0b10**, an administrator can connect one Alexa list to one **local HA List Manager shopping list**. New entries arrive through Home Assistant's **Alexa Devices** integration and are processed by the backend, even when no dashboard is open.

```text
Alexa list → Home Assistant Alexa Devices → HA List Manager → Groceries
```

This is **one-way input**. Adding, changing, completing or deleting an item in HA List Manager does not send that change back to Alexa. The optional cleanup described below acts only on the successfully imported Alexa source entry.

## 1. Connect an existing Alexa list

Set up the official [Home Assistant Alexa Devices integration](https://www.home-assistant.io/integrations/alexa_devices/) first and make sure its desired `todo.*` list is available. HA List Manager uses that existing connection; you do not enter Amazon credentials or install an additional skill here.

As an administrator, open **HA List Manager → Alexa → Connection**.

![Complete Alexa Connection tab with activation, source, fixed target, cleanup options and status](images/en/alexa-connection-b10.jpg)

*Without Alexa Devices list entities, the source field remains empty and the page explains the prerequisite. The other options and offline Test tab can still be explored.*

| Option | Initial value / meaning |
| --- | --- |
| Enable Alexa input | **Off**. Enable and save it when the source and target are ready. |
| Alexa source list | An available To-do list supplied by Alexa Devices. |
| Fixed target list | One enabled **local shopping list**, for example Groceries. Bring!, inventory and task lists are not targets. |
| After successful import, in Alexa | **Keep the entry** initially; optionally complete or delete it. See below. |

The assignment is central, not per browser or card. Multiple open dashboards show the same target data and do not each import a separate copy.

Use **Save settings** in each configuration tab you change. Saving Connection does not silently save an unfinished draft in Quantities or Units. The Test tab can use those drafts without saving them.

### Existing entries are reviewed separately

Entries already present when input is enabled are not automatically added. The same initial review applies when changing the source/target assignment or enabling input again.

1. Save the intended settings in every changed configuration tab.
2. On Connection, choose **Review existing entries**.
3. Check the recognized names, counts, descriptions and proposed product matches.
4. Confirm the displayed import count if you want to import those entries.

This preview uses **saved settings**, including the cleanup choice. Entries already imported from the same source are marked and are not added again just because the target or a recognition option changed.

## 2. Decide what happens to the Alexa entry

| Cleanup choice | Result after successful local storage |
| --- | --- |
| Keep the entry | Leave the Alexa entry unchanged. |
| Mark the entry complete | Complete the imported source entry in Alexa. |
| Delete the entry | Remove the imported source entry from Alexa; retain the shopping item in HA List Manager. |

Every source entry has its own internal identity. Two separately added Alexa entries named **cucumbers** can therefore each add 1, even though the displayed names are identical. Repeated updates for the **same** source entry do not add it again. This processing record survives Home Assistant restarts and local item deletion.

If cleanup fails, the local import remains saved and cleanup is retried without increasing its count again. A source entry changed since import is left alone and reported for review. **Status** shows recent imports, the last check/import, errors and pending cleanup. **Retry pending processing** uses the saved settings; it is not the offline Test button.

An already pending cleanup retains the action selected when that entry was imported. Changing the cleanup option applies to future imports; it does not undo previous imports or change their pending cleanup action.

Arrival depends on updates from **Alexa Devices** and the availability of the source, Home Assistant and the target list. There is no guaranteed delivery time. Keeping, completing or deleting Alexa entries can also affect what remains visible in the Alexa app.

## 3. Optional quantities and product matching

Open **Quantities**. Number-word recognition and product matching are separate options, both **off by default**.

![Complete Quantities tab with number recognition, delivered languages, custom rules, exceptions and optional product matching](images/en/alexa-quantities-b10.jpg)

### Recognize a count at the beginning

Enable **Recognize number words as quantities** and choose the languages used in your requests. For example:

| Entry received from Alexa | Item name | Count |
| --- | --- | --- |
| `cucumbers` | cucumbers | 1 |
| `two cucumbers` | cucumbers | 2 |
| `thirty three cucumbers` | cucumbers | 33 |
| `2 cucumbers` | cucumbers | 2 |

Only a matching **complete expression at the beginning** is removed. Without a match, the complete name stays with count 1. With recognition off, `two cucumbers` remains an item named **two cucumbers**, count 1.

Say, for example, **“Alexa, add two cucumbers to the shopping list.”** Avoid extra words such as “times” unless you add a matching custom expression. `2=two times` explicitly supports **two times cucumbers**; otherwise “times” can remain in the item name.

Use names consistently: **cucumber** and **cucumbers** are different names. There is no automatic singular/plural conversion, translation or fuzzy product search.

### Delivered rules and your own expressions

The delivered German and English rule sets currently cover **1–1,000**, including supported spelling variants. Available recognition languages and ranges are shown on the page; they come from the installed rule sets. The initial selection follows HA's system language when a matching set is available. Multiple recognition languages can be selected without changing the interface language.

**Browse built-in number words** opens a searchable popup. Search by expression or number, choose a rule language and use **Load more** for further matches. This language selector only browses rules; it does **not** change the enabled recognition languages.

![Complete built-in number-rule popup with language selector, search and recognized expression table](images/en/alexa-number-rules-b10.jpg)

In **Custom number-word mappings**, use one mapping per line:

```text
2=two times
33=thirty three
330=three hundred thirty
```

Several expressions may map to the same positive whole number. The longest matching expression is used, and a custom mapping overrides the same built-in expression. Positive digit prefixes and custom numbers can be **1–1,000,000**; this does not mean every written-out number in that range is built in. `2x` and `2×` need an explicit mapping if you want them recognized.

Use **Exceptions for complete item names** to protect a name such as `seven up`: one full name per line. Matching ignores case and repeated spaces. An exception protects that complete name, not every longer name beginning with it. Lines starting with `#` can be used as comments in the custom-rule and exception fields.

### Optional match to the shared product database

Enable **Match names to products in the product database** if recognized names should reuse existing products. Matching uses the **stored product name**, ignoring case and spacing; it does not guess from a barcode, brand fragment or singular/plural form.

| Situation | Result |
| --- | --- |
| Exactly one product has that name and no matching open product entry exists | Add that product to the target list. |
| Exactly one product and one matching open product entry exist | Increase that entry's count. Its existing details remain. |
| No product, several products with that name, or several matching open product entries | Use a free shopping item. |
| A measurement unit was recognized | Use a free item, even if a product has exactly that name. |

A new linked entry uses the product's effective category and allowed labels for the target list. Matching does not create or modify the shared product. Its **fixed package size remains unchanged**.

For example, **Pepsi Lemon Zero** has a fixed package size of **1.25 l** and a shopping count of **3**. With number recognition and product matching enabled, `two Pepsi Lemon Zero` proposes increasing its count to **5**. It does not change the package size to 2 l.

Without product matching, entries remain free items. Compatible open free items combine only when their **name and quantity description** match; a same-name linked product entry is not silently overwritten. A later local increase is retained and the next new Alexa entry adds to the current count.

## 4. Optional measurement units

Open **Units** and enable **Recognize measurement units** if needed. It only takes effect while number recognition in Quantities is enabled.

![Complete Units tab with the recognition option, dependency explanation, built-in units and custom mappings](images/en/alexa-units-b10.jpg)

| Entry | Item name | Item count | Quantity description |
| --- | --- | --- | --- |
| `two cucumbers` | cucumbers | 2 | — |
| `five hundred grams tomatoes` | tomatoes | 1 | 500 g |
| `three hundred milliliters cream` | cream | 1 | 300 ml |

The delivered unit rules include expressions for **g, kg, l and ml**. Browse the built-in units or extend them in **Custom unit mappings**:

```text
g=grams
l=litres
ml=millilitres
ml=milli litres
```

This replaces a recognized expression with an abbreviation. It does not convert between units, divide by a stored package size or calculate how many packages to buy. A recognized **500 g rice** order stays a free item even when a 1 kg Rice product exists.

Without active unit recognition, `two liters milk` can become an item named **liters milk**, count 2. With number recognition off too, the entire entry stays as its name. Check the effective settings in Test before using a new phrasing.

## 5. Test without contacting Amazon

Open **Test** and enter the text as it would appear in Alexa's list. An Amazon connection is **not required** for this test.

![Complete Test tab showing active recognition settings, pending drafts and a product-quantity action preview](images/en/alexa-test-b10.jpg)

The test uses the **current settings from all three configuration tabs**, including unsaved changes. It shows which options are active, which tabs have pending changes, the parsed name/count/description, any product match and the proposed target action.

- Nothing is added, increased, completed or deleted.
- No settings, processing status or source-entry records are saved.
- No Alexa list is read and nothing is sent to Amazon.

You can test an exact product name such as **Pepsi Lemon Zero** without selecting a target. Product recognition still works; the action area explains that a target is required before an item can be added or increased. With a target, an existing quantity is included in the preview. The actual import rechecks the current database rather than reserving the preview's result.

Disabled options are not silently enabled for the test. If numbers are off, `two Pepsi Lemon Zero` is still the complete item name and might not match the product named **Pepsi Lemon Zero**. A selected unit option remains inactive until number recognition is enabled. After changing options, run the test again; use **Save settings** in the appropriate tabs when the result is as intended.

## 6. Common questions

| Situation | Check |
| --- | --- |
| No Alexa source can be selected | Set up Alexa Devices in this HA installation and check its available To-do entities. |
| Test finds a product but says a target is required | Recognition succeeded. Select an enabled local shopping list on Connection to preview its add/increase action. |
| A number remains in the name | Check the active number-recognition switch, enabled languages and exact prefix. A rule-popup language is only for browsing. |
| An apparently matching product stays free | Check the product-matching switch, complete stored name, duplicate product names and whether a unit was recognized. |
| The same name appears separately | Keep singular/plural and quantity descriptions consistent; linked products and free entries remain distinct. |
| An Alexa entry was imported but remains in Alexa | Keep is the default. For complete/delete, check pending cleanup and its latest error. |
| Test succeeded but the shopping list did not change | Expected: Test is read-only. Real intake requires a saved, enabled source/target connection and a new or explicitly confirmed existing source entry. |

Imported entries use the target shopping list's normal item-change events. Optional [scripts](Script-Connection) and [automatic notifications](Notifications) can react to those saved changes. The offline Test and rule browser produce no such changes.

**Next:** [Shopping Lists](Shopping-Lists) · [Products](Products) · [Backup and Restore](Backup-and-Restore).
