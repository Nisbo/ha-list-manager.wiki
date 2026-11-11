# Alexa: Shopping Input, Aliases and Synchronization

**English** · [Deutsch](Alexa-DE)

[Home](Home) · [Shopping Lists](Shopping-Lists) · [Products](Products) · [Flow diagrams](Alexa-Flow)

Add items to your shopping list with Alexa and keep lists in sync. An administrator chooses one existing **Alexa Devices** list and one **local HA List Manager shopping list**. Processing runs in the backend, even when no dashboard is open. This page describes **1.0.0b12**.

The simplest setup is **Alexa input – recommended**: import new Alexa entries, then delete their sources after successful storage. Two optional sync modes keep linked items connected; the third mode also sends new local items to Alexa. See the [step-by-step flow diagrams](Alexa-Flow) for recognition, aliases and the three modes.

The screenshots show neutral examples in a test Home Assistant **without an Amazon connection**. The connection pictures show **Sync linked items** selected, not the initial default. The English Test picture deliberately uses a German phrase because recognition languages and interface language are independent. These are interface and read-only preview examples, not a live Amazon synchronization test.

## 1. Find status and configure the connection

The Alexa section opens on **Status**. Its six tabs are **Status**, **Connection**, **Quantities**, **Units**, **Aliases** and **Test**.

![Complete Status tab with status first, processing controls and recent imports below](images/en/alexa-status-b12.jpg)

The upper card shows availability, the last check/import, pending Alexa actions and errors. **Import and Alexa list** below contains **Review existing entries**, **Retry pending processing** and **Show recent imports – maximum 20**. Expand recent imports for the bounded history and cleanup explanation.

Set up the official [Home Assistant Alexa Devices integration](https://www.home-assistant.io/integrations/alexa_devices/) first and check that its desired `todo.*` list is available. HA List Manager uses that connection; no Amazon credentials or extra skill are entered here.

As an administrator, open **HA List Manager → Alexa → Connection**.

![Complete Connection tab with source, fixed local target, three modes and collapsed advanced settings](images/en/alexa-connection-b12.jpg)

| Option | Initial value / meaning |
| --- | --- |
| Enable Alexa input | **Off**. Enable and save it when source and target are ready. |
| Alexa source list | An available To-do list supplied by Alexa Devices. Without one, the source selection stays empty. |
| Fixed target list | One enabled **local shopping list**, for example Groceries. Bring!, inventory and task lists are not targets. |
| Operating mode | **Alexa input – recommended** initially. The two sync modes are optional. |
| Advanced settings | Source cleanup for Alexa input, or the Alexa check-off rule and quantity sync for a sync mode. |

The assignment is central, not per browser or card. Multiple open dashboards show the same target data and do not each import another copy.

Use **Save settings** in each changed **Connection**, **Quantities** or **Units** tab. Saving one tab preserves unfinished drafts in the others. **Aliases** are saved directly in their own editor. **Status** is for inspection/processing; **Test** uses the current configuration draft without saving it.

### Review existing entries separately

Entries already present when input is enabled are not automatically added. This review also applies when changing the source/target assignment or enabling input again.

1. Save the intended settings in every changed configuration tab.
2. Open **Status → Import and Alexa list → Review existing entries**.
3. Check recognized names, counts, descriptions and proposed product matches.
4. Confirm the displayed import count if you want to import those entries.

This preview uses **saved settings**, including the mode and source action. Its confirmation names the target, eligible count and effect in Alexa. Entries already imported from the same source are marked; a target or recognition change does not import them again.

## 2. Choose one of three modes

| Operating mode | New entries in Alexa | Changes to already linked items | Newly created, open local items |
| --- | --- | --- | --- |
| **Alexa input – recommended** | Import locally; delete the source by default. | No ongoing synchronization. | Not sent to Alexa. |
| **Sync linked items** | Import locally and retain a link. | Sync status/deletion and, by default, quantities. | Not sent to Alexa. |
| **Sync including new local items** | Import locally and retain a link. | The same sync rules as above. | Send future new items to Alexa, then link them. |

Switching modes **does not upload existing local items**. Increasing an old, unlinked local item is not the same as creating a new item. If a future Alexa import joins it, it becomes linked through that import.

### Alexa input – recommended

This is the least error-prone mode. New Alexa entries are stored locally. Under **Advanced settings → Alexa entry after successful import**, **Delete – default, recommended** removes only the successfully imported Alexa source entry. The local shopping item remains. **In this mode, changes in HA List Manager are not sent to Alexa.**

| Source action after successful import | Effect |
| --- | --- |
| Delete – default, recommended | Remove that source entry from Alexa; keep the local item. |
| Keep – not recommended | Retain the source unchanged for additional use of the Alexa list elsewhere. |
| Mark complete – not recommended | Retain the source under completed items for additional use elsewhere. |

Keep and Mark complete do not enable synchronization. Later source checking off, deletion or reopening does not change the already imported local item or add its count again. For another import, add a **new** Alexa entry.

### The two sync modes

**Concurrent changes or delayed/failed Amazon requests can make synchronization error-prone. Alexa input is the recommended setup.** Both modes synchronize items with an Alexa link. If an import joins an existing compatible local item, the whole local item becomes linked, including quantities previously added locally.

![Complete sync-mode configuration with expanded advanced settings and two separate dynamic example tables](images/en/alexa-coupled-b12.jpg)

Under **Advanced settings → When an item is checked off in Alexa**, choose:

| Choice | Result of checking off in Alexa |
| --- | --- |
| **Permanently delete the item in both lists – recommended, default** | Permanently delete the entire local item and all related Alexa entries, including manually added quantities. Nothing remains to reopen. |
| Also mark complete in HA List Manager | Complete the linked local item and retain its count. It can be reopened later. |

Alexa often handles a spoken request such as **“Delete cucumbers”** as **checking off**. The recommended deletion option turns that check-off into deletion on both sides. **Permanent deletion in Alexa's website/app is a separate action:** confirmed source deletion removes the whole linked local item and its other related Alexa entries regardless of the check-off rule.

**Checking off locally always means marking complete**, including when the Alexa deletion rule is selected. Its synchronization echo does not cause a deletion. When activating sync for existing links, the **local completion status is the starting point**; a source checked off in Alexa can initially reopen if it is open locally, without adding its count again.

### Follow the two example tables

Connection shows two separate tables: **Starting point: Alexa** and **Starting point: HA List Manager**. They follow the current draft mode, recognition settings and quantity option. Unsaved tabs are identified; save each changed tab separately. The tables perform no actions. Their first two Alexa-addition steps build on each other; other rows show alternatives.

For an already linked **cucumbers** item with local count **5**:

| Starting in Alexa | Result in HA List Manager |
| --- | --- |
| Check off cucumbers / say “Delete cucumbers” | By default delete the whole linked item and related Alexa entries; with the alternative rule, complete it with count 5 retained. |
| Reopen completed cucumbers | Reopen the same retained local item with its existing count, not another 5. |
| Permanently delete cucumbers through the website/app | After confirmed deletion, delete the whole linked local item and its other related source entries. |

| Starting in HA List Manager | Result in Alexa |
| --- | --- |
| Check off cucumbers | Check off all related Alexa entries. |
| Reopen cucumbers | Reopen all related entries; no count is added again. |
| Permanently delete cucumbers | Permanently delete all related Alexa entries. |
| Create a new open item in **Sync linked items** | No new Alexa entry. |
| Create a new open item in **Sync including new local items** | Send it once, confirm the created source and link it. Existing local items are not uploaded by switching modes. |

Several Alexa entries may point to one local item. If five separate **cucumbers** sources contributed to a count later raised locally to **8**, a linked status/deletion action affects the **whole position and all related sources**, not just one cucumber.

### Quantity synchronization

**Quantity sync (recommended, on by default)** is under **Advanced settings** in both sync modes. An explicitly saved disabled choice remains disabled. It uses the **current local count**, keeps one related Alexa entry, renames it and removes successfully consolidated surplus sources.

**Enable number-word recognition for spoken quantities.** Without it, **five cucumbers** is the entire name with count 1. Raising that local item's count to 5 can consequently produce **5 five cucumbers** in Alexa.

With number recognition and quantity sync active:

| Action | Local result | Alexa after successful sync |
| --- | --- | --- |
| Add `five cucumbers` | cucumbers, count 5 | One `5 cucumbers` entry. |
| Then add a new `cucumbers` source | Count rises to 6 | Main entry becomes `6 cucumbers`; the extra source is removed. |
| Raise local count to 8 | Count 8 | Main entry becomes `8 cucumbers`. |
| In a separate example, add `cucumbers` twice | One local item, count 2 | One `2 cucumbers` entry. |

Rapid local count changes are grouped before updating Alexa; there is no extra source per unit. With quantity sync off, status/deletion stay linked but Alexa names/counts are left as they are; existing renamed sources are not automatically restored.

Measurement descriptions stay distinct. **500 g flour** and **323 g flour** remain separate items, not 823 g. Two local units of a **500 g flour** item can be rendered as **2 × 500 g flour** in Alexa. This changes source text, never a product's fixed package size. It may change readback and spoken-name matching; the offline test cannot test Amazon's speech behavior.

### Outgoing requests, retries and recent imports

**Sync including new local items** saves outgoing requests with the database. A new open item can originate in a card, backend, scanner, transfer or API. Its first Alexa creation includes its numeric count even when later quantity sync is off. Alexa imports are recognized as imports and do not get exported back as new orders. Once linked, further changes use the same link.

The **Status** card shows **Outgoing transfers** if requests need attention, with at most 50 requests displayed. If creation cannot be confirmed safely—for example the remote response was lost—HA List Manager **does not blindly send again**. In **Review transfer**, check the actual Alexa list and link the matching newly appeared source. The candidates are entries added after the attempt; their presence alone is not proof they belong to this request.

A queued unsent request can be cancelled. **Do not send again** on an uncertain request keeps the local item and any possible Alexa entry. Unlinked sources and further outgoing requests with the same text stay on hold until manually linked; unrelated items continue. Do not create a second local copy just to retry an uncertain send. See the [outgoing flow](Alexa-Flow#3-a-new-local-item-going-to-alexa).

Every Alexa source has its own internal identity. Two genuinely new sources with the same name can each contribute once. Renaming or updating the **same** source does not add its count again. Own status/deletion updates are recognized to prevent loops.

Under **Status → Import and Alexa list**, **Show recent imports – maximum 20** displays a bounded history. Links remain while sources exist, including completed sources. After confirmed deletion and finished pending work, active processing links are removed. Minimal technical identifiers remain for **at most ten minutes** against delayed duplicate imports. A connection error or unavailable list is not treated as source deletion.

Local storage precedes source cleanup. Retrying failed cleanup does not add the count again. **Retry pending processing** uses saved settings, not Test-tab drafts. Already pending input-cleanup requests retain the action chosen on import; changing an option does not undo the import or rewrite that pending action. Delivery depends on Alexa Devices updates and the availability of Amazon, HA and the target list; there is no guaranteed time.

## 3. Optional quantities and product matching

Open **Quantities**. Number-word recognition and product matching are separate options, both **off by default**.

![Complete Quantities tab with number recognition, delivered languages, custom rules, exceptions and optional product matching](images/en/alexa-quantities-b12.jpg)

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

Enable **Match names to products in the product database** if recognized names should reuse existing products. Unless an [alias](#5-aliases-for-products-and-names) selects a product explicitly, matching uses the **stored product name**, ignoring case and spacing; it does not guess from a barcode, brand fragment or singular/plural form.

| Situation | Result |
| --- | --- |
| Exactly one product has that name and no matching open product entry exists | Add that product to the target list. |
| Exactly one product and one matching open product entry exist | Increase that entry's count. Its existing details remain. |
| No product, several products with that name, or several matching open product entries | Use a free shopping item. |
| A measurement unit was recognized | Use a free item, even if a product has exactly that name. |

A new linked entry uses the product's effective category and allowed labels for the target list. Matching does not create or modify the shared product. Its **fixed package size remains unchanged**.

For example, **Pepsi Lemon Zero** has a fixed package size of **1.25 l** and a shopping count of **3**. With number recognition and product matching enabled, `two Pepsi Lemon Zero` proposes increasing its count to **5**. It does not change the package size to 2 l.

Without product matching, entries remain free items. Compatible open free items combine only when their **name and quantity description** match; a same-name linked product entry is not silently overwritten. A later local increase is retained and the next new Alexa entry adds to the current count.


An existing open entry linked to the chosen product is matched by its **product identity**, even if its display name was changed in this list. Its existing name and details are retained when increasing its count. Free items with the same visible name remain separate. With several matching open entries, HA List Manager uses the free-item fallback rather than choosing one arbitrarily.

## 4. Optional measurement units

Open **Units** and enable **Recognize measurement units** if needed. It only takes effect while number recognition in Quantities is enabled.

![Complete Units tab with the recognition option, dependency explanation, built-in units and custom mappings](images/en/alexa-units-b12.jpg)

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

## 5. Aliases for products and names

Open **Aliases** to map several complete Alexa expressions to one target. The list is sorted alphabetically by **target product/replacement name**, with expressions and target side by side on wide screens. Search matches expressions, target name, brand or EAN.

![Complete alias list with search, consistent target column, direct edit/delete and blue Add alias button](images/en/alexa-aliases-b12.jpg)

Choose **Add alias** or the pencil to edit. Enter **one full expression per line, without count or unit**, then select a target:

| Target | Example | Result |
| --- | --- | --- |
| Database product | `milk`, `breakfast milk` → selected **Low-fat milk 1.5%** | Use that product even with automatic product matching off. Its fixed package size is kept. |
| Different item name | `tasty beer`, `beer from Augsburg` → **Augustiner** | Replace the name once. With automatic product matching on, try a unique stored product named Augustiner; otherwise use a free item. |

![Complete alias editor with several expressions and a selected product](images/en/alexa-alias-edit-b12.jpg)

**Save** in the editor applies the alias immediately. There is no extra Save settings step on this tab. Confirmed deletion removes the alias only, not products or shopping entries. Configuration drafts on other tabs stay intact.

Recognition order is **count/unit → one full-name alias → product resolution → compatible open item/new item**. Matching ignores case and repeated spaces. There is no substring matching, recursive replacement, automatic singular/plural conversion or language translation. Add both `cucumber` and `cucumbers` as expressions if you want both to select the same target. An expression may occur in only one mapping; duplicate expressions are rejected.

An alias for **cucumber** does not disable ordinary matching for **cucumbers**. Without an alias for that name, the normal optional product match still applies. A direct product alias takes priority over an identically named free shopping item. The matching linked product can be found even if locally renamed; with multiple open entries for that product, the safe free-item fallback applies.

Recognized units always keep the order as a **free item**, even with a product alias: `two hundred grams cucumber` can become **Cucumbers**, count 1, description **200 g**, without changing or dividing its product package size. A product alias uses its target's name for that free item. A deleted target product is flagged; choose a valid target before that expression can import again.

Up to **200 mappings**, **20 expressions per mapping**, **1,000 expressions in total** are allowed. Expressions and replacement names may be up to **200 characters**. Existing imports are not reinterpreted when an alias changes. Test a phrase before using it with new Alexa entries. See the [recognition flow](Alexa-Flow#1-from-an-alexa-expression-to-a-shopping-item).

## 6. Test without an Amazon connection

Open **Test** and enter text exactly as Alexa would store it. The preview needs **no Amazon connection**.

![Complete English Test tab showing effective options and the German phrase zwei leckeres Bier resolved through an alias to Augustiner](images/en/alexa-test-b12.jpg)

The test uses current settings from **all configuration tabs**, including unsaved changes, plus immediately saved aliases. It reports effective switches, unsaved tabs, recognized name/count/description, applied alias, possible product and the **action preview**. It does not test status/deletion/quantity synchronization or Amazon's speech behavior.

- Nothing is added, increased, checked off or deleted—even with a target selected.
- No settings, processing state or source identifiers are saved.
- No Alexa list is read and nothing is sent to Amazon.

**Without a target:** check recognition, aliases and product matches. **With a target:** additionally preview whether a compatible item would be added or its existing count increased. Both are read-only previews; real intake rechecks the current database later rather than reserving the result.

Disabled options are not secretly enabled. With quantity recognition off, `two Pepsi Lemon Zero` stays the whole name and may not match the product Pepsi Lemon Zero. Unit recognition is ineffective without quantity recognition. Run the test again after option changes, then save desired settings in their own tabs.

## 7. Common questions

| Situation | Check |
| --- | --- |
| No Alexa source selectable | Set up Alexa Devices in this HA and inspect its available To-do entities. |
| Test finds a product but no list action | Without a target it is recognition-only. Select a local shopping target to preview adding/increasing there; Test still changes nothing. |
| A number remains in the name | Enable quantity recognition, select appropriate languages and check the expression. The rule-popup language only browses rules. |
| A seemingly matching product stays free | Check full stored name, duplicate products/open product entries and recognized units. Explicit product aliases bypass the automatic-match switch, not the unit safety rule. |
| cucumber and cucumbers stay separate | Add both expressions to one alias, or use the same name consistently. |
| A new local item is not exported | Select and save **Sync including new local items**, enable input and use the assigned target. Existing unlinked items are not backfilled. Check Status for queued or uncertain requests. |
| An outgoing create is uncertain | Review the actual Alexa list and manually link the correct new source. It is not sent blindly again. |
| Reopening adds no new count | Expected for the same source. Sync reopens the retained linked item; input mode does not reimport it. |
| Alexa reads “5 five cucumbers” | Quantity sync was active while the number word stayed in the name. Enable number recognition for future orders and correct the existing name separately. |
| Test works but the shopping list stays unchanged | Expected: Test only previews. Real intake requires a saved active source/target connection and a new or confirmed existing source. |

[Capitalize free-item names](Shopping-Lists#capitalize-free-item-names) is a per-list option that also applies to Alexa intake without a dashboard open. Linked product names remain unchanged. Intake uses normal target-item changes, so configured [scripts](Script-Connection) and [notifications](Notifications) can react; the offline test/rule browser makes no such changes.

**Next:** [Flow diagrams](Alexa-Flow) · [Shopping Lists](Shopping-Lists) · [Products](Products) · [Backup and Restore](Backup-and-Restore).
