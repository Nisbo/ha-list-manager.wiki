# Alexa Flow Diagrams

**English** · [Deutsch](Alexa-Flow-DE)

[Home](Home) · [Alexa setup and options](Alexa) · [Shopping Lists](Shopping-Lists)

These diagrams describe **1.0.0b12**. They show what HA List Manager does after Alexa Devices supplies an entry. Actual timing depends on the integration and Amazon. The **Test** tab previews recognition and the possible local action; it does not run these transfers or change either list.

## 1. From an Alexa expression to a shopping item

Example: **two tasty beers**. With quantity recognition enabled, **two** becomes count **2**. The remaining full name **tasty beers** is checked against aliases once.

```mermaid
flowchart TD
    A["New Alexa entry"] --> B["Recognize optional leading count and unit"]
    B --> C{"Full remaining name has an alias?"}
    C -->|"Product target"| D["Use selected product name and identity"]
    C -->|"Name target"| E["Replace name once"]
    C -->|"No"| F["Keep remaining name"]
    D --> G{"Measurement unit recognized?"}
    E --> G
    F --> G
    G -->|"Yes"| H["Free item with quantity description; count 1"]
    G -->|"No"| I{"Explicit product alias?"}
    I -->|"Yes"| J["Selected product"]
    I -->|"No"| K{"Automatic product matching on and exactly one matching name?"}
    K -->|"Yes"| J
    K -->|"No"| L["Free item"]
```

- Count recognition **off**: `two tasty beers` remains the whole name with count 1. An alias for `tasty beers` alone will not match it.
- Unit recognition requires count recognition. `five hundred grams flour` can become **flour**, count **1**, description **500 g**.
- A product alias takes priority over automatic name matching and works with that automatic option off. A recognized unit still produces a free item using the product's name; its package size is not changed.
- A replacement name follows the ordinary optional product match. Aliases do not chain: replacement **Augustiner** is not passed through another alias.
- Matching is exact after normalizing case and spacing. Singular/plural variants need separate expressions, for example `cucumber` and `cucumbers` in one mapping.
- A missing alias target product is reported as an error; it is not silently replaced by an unrelated product.

### Add or increase in the selected local list

```mermaid
flowchart TD
    A{"Resolved item type"} -->|"Product"| B{"How many compatible open entries have this product link?"}
    B -->|"One"| C["Increase that entry; retain its local name and details"]
    B -->|"None"| D["Add a linked product entry"]
    B -->|"Several"| E["Fall back to a free item"]
    A -->|"Free item"| E
    E --> F{"Open free item with same name and quantity description?"}
    F -->|"Yes"| G["Increase its count"]
    F -->|"No"| H["Add a new free item"]
```

For example, a product named **Cucumbers** may be displayed locally as **Green cucumbers from Aldi**. Its product link still identifies the right entry. An unrelated free item named Cucumbers is not increased instead. Several open entries for that same product are ambiguous, so none is chosen arbitrarily.

**523 g flour** and **323 g flour** have different quantity descriptions and remain separate items. These values are not added into a single package size.

Existing Alexa source entries are tracked by their identity. Re-reading or renaming the same source does not add its count again. Changing an alias does not reinterpret already imported sources.

## 2. The three modes and their direction

```mermaid
flowchart TD
    A["New Alexa entry"] --> B["Import once into the local shopping list"]
    B --> C{"Saved operating mode"}
    C -->|"Alexa input"| D["Delete Alexa source by default; keep local item"]
    D --> E["No later status or quantity sync"]
    C -->|"Sync linked items"| F["Keep link; sync status/deletion and optional quantities"]
    C -->|"Sync including new local items"| F
    G["New open local item"] --> H{"Sync including new local items active?"}
    H -->|"No"| I["Keep it local"]
    H -->|"Yes"| J["Queue outgoing creation and confirm Alexa link"]
    J --> F
```

**Alexa input – recommended** is the simplest mode. Under Advanced settings it can retain or complete Alexa sources instead of deleting them, for another use of that list. Those choices **do not** enable synchronization. Reopening a retained source does not import it again.

**Sync linked items** and **Sync including new local items** share the following rules for linked items. The latter only adds sending **future newly created open local items**; changing modes does not upload existing local entries.

| Starting in Alexa | Result in a sync mode |
| --- | --- |
| A new source with the same compatible item name | Increase the local count once. With quantity sync on, consolidate sources into one numeric entry. |
| Check off, including spoken “Delete cucumbers” when Alexa interprets it that way | By default permanently delete the whole linked item and all related Alexa entries. The alternative advanced setting marks the local item complete and retains it. |
| Reopen a completed source | Reopen the retained linked local item without adding its count again. Requires the completion setting and a retained item. |
| Permanently delete through the website/app | On confirmed source deletion, delete the whole linked local item and related Alexa entries, irrespective of the check-off setting. |

| Starting in HA List Manager | Result in a sync mode |
| --- | --- |
| Check off or reopen | Apply the same status to all related Alexa entries. Local check-off does not trigger the Alexa-delete rule on its echo. |
| Permanently delete | Permanently delete all related Alexa entries. |
| Change count from 5 to 8 | With quantity sync on, update the main source to `8 cucumbers`. With it off, leave Alexa's text unchanged. |
| Create a new open local item | Only **Sync including new local items** sends it; **Sync linked items** leaves it local. |

Quantity sync is **on by default, recommended**, and can be disabled under Advanced settings. Spoken number recognition is a separate switch: enable it for phrases such as **five cucumbers** to avoid a name such as **5 five cucumbers**.

A linked position includes the **entire local count**, including manually added quantities. Multiple source entries do not become independently removable local units.

## 3. A new local item going to Alexa

This path is only active in **Sync including new local items**, with enabled input and a valid saved source/target assignment.

```mermaid
flowchart TD
    A["New open item is saved in the assigned local list"] --> B["Save outgoing request in the same database"]
    B --> C["Send creation request once"]
    C --> D{"New Alexa entry safely confirmed?"}
    D -->|"Yes"| E["Link source to local item; do not import the echo again"]
    E --> F["Apply saved status, deletion and quantity rules"]
    D -->|"Unclear or conflicting"| G["Retain request for review; no blind resend"]
    G --> H{"Administrator reviews actual Alexa list"}
    H -->|"Link correct new source"| E
    H -->|"Do not send again"| I["Keep local item and possible Alexa entry; preserve duplicate guard"]
```

The first creation sends the local item's numeric count even if later quantity synchronization is disabled. Once linked, subsequent count changes only update Alexa when quantity sync is on.

Outgoing requests survive a Home Assistant restart. A card does not need to stay open. A queued request not sent yet can be cancelled. An attempted request whose outcome is uncertain is not retried as though it had never been sent: Amazon may already have accepted it before the reply was lost.

Use **Status → Outgoing transfers → Review transfer**. Only Alexa entries appearing after the attempt are offered as candidates. Check the actual list and select the one belonging to this request. Linking does not create a second source. **Do not send again** keeps items and the protection against delayed duplicates; same-text unlinked sources and further outgoing requests stay on hold until manually linked. Other item names continue normally.

No software can guarantee that a cloud request with a lost response succeeded or failed. This review path avoids guessing and creating a duplicate. Test the full workflow with your actual Alexa Devices connection before relying on it.

## 4. A complete example

Setup: **Sync including new local items**, number recognition and quantity sync **on**, alias **cucumber / cucumbers → product Cucumbers**, no existing entries.

| Step | Local list | Alexa list after successful processing |
| --- | --- | --- |
| Say “two cucumbers” | Linked product Cucumbers, count 2. | `2 Cucumbers`. |
| Say “cucumber” | Same product, count 3. | One `3 Cucumbers` source; extra source consolidated. |
| Change its local display name and raise count to 5 | Same product link, local name retained, count 5. | Source follows the local item text/count. |
| Create a separate local item Tomatoes, count 2 | New open Tomatoes, count 2. | Create and link `2 Tomatoes`. |
| Check off Tomatoes locally | Tomatoes complete. | Related Tomatoes source complete; no loop back into deletion. |
| Say “Delete cucumbers” and Alexa checks it off | Default rule deletes the entire Cucumbers item. | Delete its source(s); no completed Cucumbers item remains. |

The last action deletes **all five units**, including the locally added ones. Choose the alternative advanced completion rule if you want completed linked items to remain available for reopening.

**Back:** [Alexa setup, rules, screenshots and troubleshooting](Alexa).
