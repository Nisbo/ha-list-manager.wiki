# Alexa: Shopping Input and Linked Lists

**English** · [Deutsch](Alexa-DE)

[Home](Home) · [Shopping Lists](Shopping-Lists) · [Products](Products) · [Backend Settings](Backend-Settings)

An administrator can connect one Alexa list to one **local HA List Manager shopping list**. New entries arrive through Home Assistant's **Alexa Devices** integration and are processed by the backend, even when no dashboard is open. Alexa input was introduced in **1.0.0b10**; the modes, examples and options below describe **1.0.0b11**.

```text
Alexa list → Home Assistant Alexa Devices → HA List Manager → Groceries
```

**One Way – recommended** imports entries and deletes each successfully imported Alexa source entry by default. **Linked lists – experimental** additionally couples the status and deletion of linked items and can update their quantities in Alexa. Choose the mode deliberately; their effects are different.

The screenshots use neutral examples from a test Home Assistant **without an Amazon connection**. They show the configuration and read-only recognition test, not a live Amazon synchronization test.

## 1. Connect an existing Alexa list

Set up the official [Home Assistant Alexa Devices integration](https://www.home-assistant.io/integrations/alexa_devices/) first and make sure its desired `todo.*` list is available. HA List Manager uses that existing connection; you do not enter Amazon credentials or install an additional skill here.

As an administrator, open **HA List Manager → Alexa → Connection**.

![Complete One Way configuration with the recommended Delete action selected](images/en/alexa-connection-b11.jpg)

*Without Alexa Devices list entities, the source field remains empty and the page explains the prerequisite. The other options and offline Test tab can still be explored.*

| Option | Initial value / meaning |
| --- | --- |
| Enable Alexa input | **Off**. Enable and save it when the source and target are ready. |
| Alexa source list | An available To-do list supplied by Alexa Devices. |
| Fixed target list | One enabled **local shopping list**, for example Groceries. Bring!, inventory and task lists are not targets. |
| Operating mode | **One Way – recommended** initially. Linked lists is an optional experimental mode. |
| Alexa entry after successful import | **Delete – default, recommended** in One Way. Keep and Mark complete are available for additional use of the Alexa list elsewhere. Linked mode retains its source entries. |

The assignment is central, not per browser or card. Multiple open dashboards show the same target data and do not each import a separate copy.

Use **Save settings** in each configuration tab you change. Saving Connection does not silently save an unfinished draft in Quantities or Units. The Test tab can use those drafts without saving them.

### Existing entries are reviewed separately

Entries already present when input is enabled are not automatically added. The same initial review applies when changing the source/target assignment or enabling input again.

1. Save the intended settings in every changed configuration tab.
2. On Connection, choose **Review existing entries**.
3. Check the recognized names, counts, descriptions and proposed product matches.
4. Confirm the displayed import count if you want to import those entries.

This preview uses **saved settings**, including the selected mode and Alexa source action. The confirmation names the target and eligible count and explains what happens in Alexa. Entries already imported from the same source are marked and are not added again just because the target or a recognition option changed.

## 2. Choose the operating mode

### One Way – recommended

A new Alexa entry is stored in the target shopping list. **Delete – default, recommended** then removes that successfully imported source entry from Alexa. Later local quantity changes, checking off, reopening and deletion are not sent to Alexa. To import an item again, add a new Alexa entry.

With number recognition enabled, saying **two cucumbers** adds 2 locally and its source entry is deleted. Later saying **cucumbers** adds another 1 to the compatible open local item, giving 3.

| Alexa entry after successful import | Effect |
| --- | --- |
| Delete – default, recommended | Remove that imported Alexa entry; retain the local shopping item. |
| Keep – not recommended | Retain the Alexa entry unchanged for additional use of that Alexa list elsewhere. |
| Mark complete – not recommended | Retain the imported Alexa entry under completed items, again for additional use elsewhere. |

Keep and Mark complete do **not** enable status synchronization. Reopening that same Alexa entry in One Way does not import it again, increase the local count or reopen a local item. Local changes likewise do not update Alexa. A genuinely new source entry can still be imported.

### Linked lists – experimental

**This mode can be error-prone when changes happen concurrently or Amazon requests are delayed or fail. One Way is recommended.** Try the linked workflow with a few neutral items before using it for an important list.

Linked mode keeps Alexa entries after import and acts on **already linked shopping items**. An item created solely in the local list is not newly sent to Alexa. If a later Alexa import joins an existing compatible item, that whole local item becomes linked, including any quantity previously added locally.

![Complete linked-mode configuration with status rule, risk warning and optional quantity synchronization](images/en/alexa-coupled-b11.jpg)

When enabling linked mode for existing links, **the local completion status is the starting point**. An entry already checked off in Alexa can therefore be reopened if it is open locally. This initial alignment does not add its quantity again.

The setting **When an item is checked off in Alexa** has two choices:

| Choice | Result of checking off in Alexa |
| --- | --- |
| Also mark complete in HA List Manager | The linked local item becomes complete; its quantity is retained. This is the default. |
| Permanently delete the item in both lists | The whole local item and all related Alexa entries are permanently deleted, including quantities added manually. There is no completed item left to reopen. |

A spoken request such as **“Delete cucumbers”** is often handled by Alexa as **checking off**. The second choice exists for that workflow. **Permanent deletion in Alexa's website or app is a separate action:** a confirmed source deletion removes the whole linked local item and its other related Alexa entries, regardless of the check-off choice.

**Checking off locally always means marking complete**, including with the deletion choice above. Its Alexa update is recognized as synchronization and does not bounce back as a request to delete the local item.

### Follow the two example tables

The Connection page shows **two separate tables**, one starting from Alexa and the other from HA List Manager. They react to the current draft mode, recognition switches and quantity setting, including unsaved changes in other tabs. A warning identifies those tabs; save each changed tab separately to apply the setup. Reading the examples does not save those settings or perform any actions. Their first two Alexa-addition steps build on each other; the other rows illustrate alternative actions.

![Both complete dynamic flow tables, separated by the starting side](images/en/alexa-flows-b11.jpg)

These are the main linked-mode cases, assuming an already linked **cucumbers** item with local quantity **5**:

| Starting in Alexa | Result in HA List Manager |
| --- | --- |
| Check off cucumbers | Complete locally with quantity 5 retained, or permanently delete the whole linked position if that Alexa check-off rule is selected. |
| Reopen completed cucumbers | Reopen the same local position with its existing quantity, not another 5. This requires a retained completed position. |
| Permanently delete cucumbers through the website/app | Delete the whole linked local position and all its other related Alexa entries after confirmation of the source deletion. |

| Starting in HA List Manager | Result in Alexa |
| --- | --- |
| Check off cucumbers | Check off **all** related Alexa entries. |
| Reopen cucumbers | Reopen all related Alexa entries; do not add another quantity. |
| Permanently delete cucumbers | Permanently delete all related Alexa entries. |
| Create a new item that has no Alexa link | Do not create an Alexa entry. |

Several Alexa entries may point to one local item. If five separate Alexa **cucumbers** entries contributed to a local count that was later raised to **8**, a linked status or deletion action concerns the **whole position and all related source entries**, not just one cucumber. Different items or different quantity descriptions are not merged merely because they look similar.

### Optional quantity synchronization

**Consolidate and update quantities in Alexa** is enabled by default for a new linked-mode setup and can be switched off. An explicitly saved disabled choice remains disabled. This option uses the **current local count** and keeps one related Alexa entry, renaming it and removing the other successfully consolidated source entries.

**Enable number-word recognition for spoken quantities.** These are independent settings. Without recognition, **five cucumbers** is the entire name with count 1. Increasing that item's local count to 5 can consequently produce **5 five cucumbers** in Alexa.

With number recognition and quantity synchronization active:

| Action | Local result | Alexa result after successful synchronization |
| --- | --- | --- |
| Add `five cucumbers` | cucumbers, count 5 | One `5 cucumbers` entry. |
| Then add a new `cucumbers` source entry | Count rises to 6 | The existing main entry becomes `6 cucumbers`; the additional source entry is removed. |
| Raise the local count to 8 | Count 8 | The main Alexa entry becomes `8 cucumbers`. |
| Separately add `cucumbers` twice to an initially empty list | One local item, count 2 | One `2 cucumbers` entry. |

Rapid local count changes are grouped before updating Alexa; they do not require an extra Alexa entry per unit. With quantity synchronization disabled, status and deletion stay linked but the Alexa names and quantities are left as they are. Existing names are not automatically restored when switching the quantity option off.

Names and measurement descriptions stay distinct. One `five hundred grams flour` order can be shown as **500 g flour** in Alexa; two matching local units can be **2 × 500 g flour**. This changes the Alexa entry's text, not a product's fixed package size. **523 g flour** and **323 g flour** have different descriptions and remain separate items rather than becoming 846 g flour.

This option changes the text Alexa reads and searches. It may affect spoken requests such as removing an item by its base name. Test the wording on your own Alexa devices; the offline Test tab does not test Amazon's speech behavior.

### Processing, retries and the last 20 imports

Each Alexa source entry has its own internal identity. Two new entries with the same visible name can each contribute once. Updates or our own renames of the **same** entry do not import its quantity again. Own check-off/deletion updates are recognized so they do not trigger a synchronization loop.

**Show recent imports – maximum 20** displays a bounded history. Active source links are separate from that history: they remain while the corresponding Alexa entry exists, including completed entries. Once source deletion is confirmed and pending work is finished, its active processing link is removed. Minimal technical identifiers are kept for **at most ten minutes** to prevent delayed old updates from causing duplicate imports; they are not an unlimited archive of source entries. A connection failure or unavailable list is not treated as deletion.

The status area shows the last check/import, pending Alexa actions and errors. Local storage happens before cleanup, and retries do not add the quantity again. A failed or conflicting remote action remains visible for retry/review. **Retry pending processing** uses saved settings; it is not the offline recognition Test.

Already pending One Way cleanup retains the action selected when the entry was imported. Changing a source-action setting does not undo an earlier import or rewrite its pending cleanup action. Arrival and synchronization depend on Alexa Devices updates and the availability of Amazon, HA and the target list; there is no guaranteed delivery time.

## 3. Optional quantities and product matching

Open **Quantities**. Number-word recognition and product matching are separate options, both **off by default**.

![Complete Quantities tab with number recognition, delivered languages, custom rules, exceptions and optional product matching](images/en/alexa-quantities-b11.jpg)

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

The delivered German and English rule sets currently cover **1–1,000**. From b11, built-in number matching tolerates spaces and hyphens: **five hundred twenty-three**, **five-hundred-twenty-three** and **fivehundredtwentythree** all identify 523. German also accepts **fünfhundertdreiundzwanzig** and **fünf hundert drei und zwanzig**. The remaining item name is kept at its original word boundary.

The popup lists canonical expressions rather than a separate row for every spacing/hyphen variant. You do not need to enter those variants as custom mappings. Repeated spelling rows are deduplicated; distinct words such as English **and** retain their supported alternatives. This separator tolerance applies to built-in number words; custom mappings and full-name exceptions keep their configured wording.

Available recognition languages and ranges are shown on the page; they come from the installed rule sets. The initial selection follows HA's system language when a matching set is available. Multiple recognition languages can be selected without changing the interface language.

**Browse built-in number words** opens a searchable popup. Search by expression or number, choose a rule language and use **Load more** for further matches. This language selector only browses rules; it does **not** change the enabled recognition languages.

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

![Complete offline Test tab recognizing five hundred twenty-three grams flour as count 1 and 523 g](images/en/alexa-test-b11.jpg)

The test uses the **current settings from all three configuration tabs**, including unsaved changes. It tests recognition and the proposed local import, not the status/deletion/quantity synchronization or Alexa speech behavior. It shows which options are active, which tabs have pending changes, the parsed name/count/description, any product match and the proposed target action.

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
| An Alexa entry was imported but remains in Alexa | One Way defaults to Delete; check pending actions/errors. Linked mode retains source entries, unless consolidation or an explicit linked deletion removes them. |
| Reopening Alexa does not add another quantity | Linked mode reopens the existing item and retains its count. One Way does not reimport that source entry; add a new entry for another import. |
| Alexa reads “5 five cucumbers” | The count was synchronized but the word “five” stayed in the name. Enable number recognition for future spoken amounts and correct the existing name separately. |
| Test succeeded but the shopping list did not change | Expected: Test is read-only. Real intake requires a saved, enabled source/target connection and a new or explicitly confirmed existing source entry. |

For optional initial capitalization when **creating or editing free item names**, see [the list setting](Shopping-Lists#capitalize-free-item-names). It also applies to Alexa intake without a card open, while matched product names remain unchanged.

Imported entries use the target shopping list's normal item-change events. Optional [scripts](Script-Connection) and [automatic notifications](Notifications) can react to those saved changes. The offline Test and rule browser produce no such changes.

**Next:** [Shopping Lists](Shopping-Lists) · [Products](Products) · [Backup and Restore](Backup-and-Restore).
