# Script Connection

**English** · [Deutsch](Script-Connection-DE)

[Home](Home) · [Inventory](Inventory) · [Quick Start](Quick-Start)

Connect **one Home Assistant script per list** and select the events that should run it. Use the script for notifications, spoken feedback or your own follow-up actions. The same script can be selected for several lists; it receives the list name and the event on each call.

The connection runs in the **backend**, so a dashboard does not need to be open. To-do tasks remain independent of products and inventory.

This is separate from [built-in list Notifications](Notifications), which use destinations and per-list assignments rather than your own script. Their batching/retry behavior differs; setting up one does not configure the other.

## 1. Open the connection settings

In the administration panel, open **Lists** and use the **script icon** next to the desired list. A list's detail view also has a **Script connection** button. For inventory, you can alternatively open **Inventory**, select the inventory list and choose **Script connection** directly.

These settings require an administrator. They belong to the **list**, not to an individual dashboard card.

1. Create your Home Assistant script first, or use the notification example below.
2. Enable **Script connection**.
3. Select the script in the **Home Assistant script** picker. No internal list or product IDs need to be entered.
4. Tick the events you want. **Select all events** and **Select no events** provide shortcuts.
5. Choose **Save**. At least one applicable event and an available script are required for an enabled connection.

Disabling the connection keeps its selected script and events. Saving the settings does not itself run the script; perform one of the selected list actions to test it.

![Complete shopping-list script connection dialog with the test script and all item events selected](images/en/script-shopping.png)

*Shopping and to-do lists offer the same item-event selection. The script shown here is an optional documentation example; its name is chosen in Home Assistant. The integration does not automatically install it; the example below shows how to create your own.*

## 2. Choose the events

The checkbox labels are readable descriptions. Your script receives a fixed identifier in the **`event`** variable. These identifiers do not change with the interface language. They are values passed to the selected script, not separate automation triggers you must configure.

### Shopping, Bring! and to-do lists

| `event` | Checkbox | When it is used |
| --- | --- | --- |
| `item_added` | Item added | A new list entry is created. |
| `item_removed` | Item deleted | A list entry is deleted. This is different from completing it. |
| `item_quantity_changed` | Quantity changed | An existing entry's count changes. |
| `item_renamed` | Item renamed | An entry is renamed. |
| `item_completed` | Completed / purchased | An entry is marked completed or bought. |
| `item_reopened` | Reopened | A completed entry is reopened. |
| `item_updated` | Other item changes | Other changes, such as category, labels, description or due date. |

If one saved edit changes several fields, it produces **one primary event**, with the affected fields listed in `changed_fields`. Completion/reopening takes priority over quantity, then renaming, then other updates. For example, changing both name and quantity produces `item_quantity_changed`, with both changes recorded. Selecting only “Renamed” would not catch that combined edit.

A recurring task's completion and a separate due-date change are different changes: the latter is `item_updated`, with `due_at` in `changed_fields`. A batch that changes several ingredients can produce one call per changed ingredient.

From **1.0.0b10**, a saved [Alexa import](Alexa) also uses these ordinary shopping-list events: `item_added` for a new entry or `item_quantity_changed` when an existing count increases. Enable the relevant event on the target list's script connection. The offline Alexa Test and rule browser produce no saved item change or script call. Source cleanup in **Alexa input** leaves the local shopping item intact. The two sync modes have completion/deletion rules that can affect the whole linked position; the third mode can also send future new local items to Alexa. These synchronization echoes do not create another shopping-item addition. See the [Alexa guide](Alexa#2-choose-one-of-three-modes).

### Inventory lists

Inventory connections offer three groups:

| Group | `event` | Checkbox / meaning |
| --- | --- | --- |
| Inventory bookings | `inventory_in` | Stock added — stock booked in. |
| Inventory bookings | `inventory_out` | Stock removed — stock booked out. |
| Inventory bookings | `inventory_corrected` | Stock corrected — stock corrected. |
| Inventory bookings | `inventory_registered` | Product registered in inventory — a product is newly assigned to the inventory, including its initial stock. |
| Inventory bookings | `inventory_removed` | Product removed from inventory — the inventory assignment is removed. |
| Inventory bookings | `inventory_undo_completed` | Transaction undone — a booking is undone. |
| EAN and scanner | `scanner_mode_changed` | Scanner target or mode activated — an inventory scanner target or mode is activated. |
| EAN and scanner | `scanner_disabled` | Scanner target disabled — the scanner target is deactivated. |
| EAN and scanner | `scan_needs_input` | Unknown EAN / confirmation / queue — a scan needs user input, confirmation or queue handling. |
| EAN and scanner | `scan_error` | Scan failed — a scan fails. |
| Replenishment | `restock_manual` | Manually restocked — a manual transfer succeeds. |
| Replenishment | `restock_automatic` | Automatically restocked — an automatic transfer succeeds. |
| Replenishment | `restock_lock_reset` | Restock lock reset — the lock is explicitly reset. |

![Complete inventory script connection dialog showing every booking, scanner and replenishment event](images/en/script-inventory.png)

*All three inventory event groups and the bottom Save and Cancel buttons are shown in one continuous image. Scripts are maintained in Home Assistant and are not installed as part of the integration package.*

### A scan is not an extra success event

A successful scan that removes Milk produces the booking event **`inventory_out`**. The scanner's raw input and successful lookup do not add a second success call. Newly assigning the product to inventory uses **`inventory_registered`**, rather than also reporting it as stock in.

See [Scanners](Scanners) for hardware prerequisites, routing, QR modes and pending requests.

Replenishment is a separate action. A single removal can therefore legitimately produce:

1. `inventory_out` for the stock change in Pantry.
2. `restock_automatic` for the resulting transfer from Pantry.
3. `item_added` or `item_quantity_changed` in Groceries, if that list also has the corresponding script event enabled.

Each connection filters its own events. If the same script is attached to both lists, it can receive several calls for these distinct actions. For one spoken booking confirmation, select the booking event and avoid also speaking every resulting replenishment and destination-list change.

## 3. Try the notification example

This optional example only creates or updates a **Home Assistant persistent notification**. It does not change list entries, stock or scanner settings. **HA List Manager does not automatically create this script for users.**

### Create it with the Home Assistant script editor

Open **Settings → Automations & scenes → Scripts**, create a new empty script and open its **Edit in YAML** option. Paste this complete block into that script's YAML editor and save it:

```yaml
alias: HA List Manager example
description: Shows the latest HA List Manager event as a Home Assistant notification.
icon: mdi:message-badge-outline
mode: queued
max: 100
sequence:
  - action: persistent_notification.create
    data:
      notification_id: ha_list_manager_events_test
      title: "HA List Manager – {{ list_name | default('Script test', true) }}"
      message: |-
        {{ message | default('The notification test works. For real list data, connect this script to a list and perform one of the selected actions.', true) }}

        **Time:** {{ now().strftime('%Y-%m-%d %H:%M:%S') }}
        {% if event is defined %}
        **Event:** {{ event }}
        **Item:** {{ name | default('–', true) }}
        **Quantity:** {{ quantity | default('–') }}
        **Source:** {{ source | default('–', true) }}
        {% if stock_before is defined and stock_before != '' %}
        **Stock:** {{ stock_before }} → {{ stock_after }}
        {% endif %}
        {% endif %}
```

You can also [open the script-editor YAML example](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/list-script-notification-ui.yaml). If you maintain `scripts.yaml` directly instead, use the [scripts.yaml version](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/list-script-notification.yaml): merge its named entry into your existing file and reload Home Assistant's scripts. Choose **one** method; do not overwrite your existing scripts.

The fixed `notification_id` means each new test message replaces the previous one, including calls from other lists using this example. It is a latest-event display, not a permanent event log. See Home Assistant's [persistent notification documentation](https://www.home-assistant.io/integrations/persistent_notification/).

### Test a real list event

| Test | Events to select | What to do and expect |
| --- | --- | --- |
| Shopping | Added, quantity changed, completed | Add an item, change its count, then mark it bought. The notification updates with the relevant event each time. |
| To-do | Added, completed, reopened | Add a task, complete it and reopen it. The event changes without creating a product. |
| Existing inventory item | Stock in and stock out | Book one unit in, then out. The message shows the booking and stock before/after. This performs real stock bookings; check replenishment rules first. |
| New inventory assignment | Registered | Assign a new product with initial stock. Expect `inventory_registered`, not `inventory_in`. |
| Scanner feedback | Target/mode activated, needs input, error | Perform the corresponding scanner action. An unknown barcode can require review; it is not a successful booking. |
| Replenishment | Manual or automatic transfer | Perform a deliberate transfer or a qualifying removal. Expect the quantity transferred and destination list. This creates a real shopping request. |

You can run the example script directly first to check notifications. Without event variables it shows only its fallback test text. To test the **connection**, select it in HA List Manager and perform an enabled list action. The example script itself only notifies; the list action you choose still has its normal effects.

## 4. Understand the variables

Start with **`event`**, **`message`**, **`list_name`**, **`name`** and **`quantity`**. You do not need every variable for a simple notification.

### Core event data

| Variable | Meaning |
| --- | --- |
| `event` | Stable event identifier, such as `inventory_out`. Prefer this for conditions in new scripts. |
| `message` | Ready-to-use text generated through Home Assistant’s native translations in **HA’s system language** (currently English or German). It does not follow this wiki’s language or an individual user’s profile language. User-entered names remain unchanged. |
| `list_name`, `list_id` | The list whose connection is running. Use its name for readable output; its ID is provided if your own logic needs it. |
| `name` | Relevant item, task, product or group name, where applicable. |
| `quantity` | Current count for list-item changes; actual changed quantity for stock bookings; transferred quantity for replenishment. A deleted list item's current count is 0; use `previous_quantity` for its former count. |
| `previous_quantity`, `previous_name` | Earlier values when supplied by a list-item change. |
| `changed_fields` | List of changed field names, for example `['name', 'quantity']` or `['due_at']`. |
| `source` | Origin of the operation. Scanner operations use `scanner`; do not assume that every dashboard has a distinct source value. |
| `event_id` | Identifier supplied for this dispatch; useful for diagnostics. It is not a permanent event-history API. |
| `timestamp` | UTC timestamp when the script variables are prepared. The example's `now()` displays Home Assistant's local time instead. |

### Inventory, scanner and replenishment data

| Variable | Meaning |
| --- | --- |
| `stock_before`, `stock_after` | Stock values when included with the inventory action. Zero is a valid value. |
| `target_list_id`, `target_list_name` | Destination shopping list for a transfer, where applicable. `list_name` still identifies the source inventory. |
| `transfer_result` | `sent` for a successful replenishment, or `kept` when an undo leaves the associated shopping transfer in place; otherwise empty. |
| `scan_mode` | Scanner action: `add`, `remove`, `register` or `correct`. |
| `scan_quantity` | Requested scanner quantity. It can differ from the actual changed stock reported in `quantity`, for example when a removal is limited by available stock. |
| `scanner_id`, `scanner_address`, `scanner_source` | Scanner identification/source information, where available. |
| `error` | Error text when provided for a failed operation. |

### Product and compatibility data

| Variable | Meaning |
| --- | --- |
| `category` | Category name where available. |
| `ean`, `is_ean` | Barcode value and whether one is present. Not a requirement for a task or every product. |
| `brand`, `product_quantity`, `image_url` | Product details where available. `product_quantity` is the package size, such as `1 l`, not the shopping count. |
| `offer_only` | Whether the event data marks the shopping entry as “Only buy on offer”. |
| `mode` | Semantic list type, such as `shopping`, `todo` or `inventory`; use `scan_mode` for the scanner's booking mode. |
| `status` | Compatibility status for scripts from the original card. Where equivalent, scanner bookings retain values such as `product_added`, `product_quantity_increased`, `product_quantity_decreased`; transfers use `transfer_sent`. Review old conditions rather than assuming every old browser stage still exists. |
| `action`, `original_action` | The scan mode when present, otherwise the event identifier. |
| `list_entity` | Associated Home Assistant entity where available; for Bring!, the linked external to-do entity. Can be empty. |
| `card_id` | Empty: backend dispatch does not belong to a particular dashboard card. |

Not every event supplies every value. Inapplicable text/stock fields are commonly empty; flags can be `false`, quantities can be `0`, and `changed_fields` can be an empty list. Avoid conditions that mistake stock 0 for missing data. No `trigger` object is supplied by this script connection.

## 5. Adapt the script

### Notify only for automatic replenishment

You can select only **Automatically reordered** in the connection. If the same script also handles other selected events, add a condition at the start of its sequence:

```yaml
sequence:
  - condition: template
    value_template: "{{ event | default('') == 'restock_automatic' }}"
  - action: persistent_notification.create
    data:
      notification_id: ha_list_manager_restock
      title: "Replenishment from {{ list_name }}"
      message: "{{ quantity }} × {{ name }} → {{ target_list_name }}"
```

This is a **replacement sequence** for a script, not another block to append at the same YAML level. The item and destination names come from the event; no internal product ID needs to be entered.

### Speak booking and scanner feedback

With a configured TTS provider and speaker, a script can speak the supplied `message`. For example, selecting stock-out and scanner-mode events allows feedback such as a stock removal from Pantry or activation of its scanner mode, in HA’s configured system language.

Create a separate script in Home Assistant with this complete YAML. Replace **both placeholder entity IDs** with your own TTS entity and speaker, then select it for the relevant inventory events:

```yaml
alias: HA List Manager – Spoken feedback
mode: queued
max: 100
sequence:
  - condition: template
    value_template: "{{ message | default('') | length > 0 }}"
  - action: tts.speak
    target:
      entity_id: tts.your_provider
    data:
      media_player_entity_id: media_player.your_speaker
      message: "{{ message }}"
```

Match your TTS provider/voice to HA’s system language. Changing a user’s profile language does not change these backend-generated messages. TTS and speakers are supplied by other Home Assistant integrations, not by HA List Manager. See the official [TTS documentation](https://www.home-assistant.io/integrations/tts/).

## 6. Execution and troubleshooting

Use Home Assistant script mode **Queued** (`mode: queued`) for rapid scans or several consecutive changes. This runs calls in order instead of having Single mode reject another call while the script is busy. The example allows up to 100 running/queued calls; it is still a finite queue.

| Symptom | Check |
| --- | --- |
| No notification | Connection enabled, list enabled, correct available script selected, matching event ticked, settings saved. Then check Home Assistant notifications and the script trace/logs. |
| Direct script run shows no item data | Expected: direct execution does not supply HA List Manager event variables. Perform a selected list action instead. |
| Rename did not call a rename-only script | Check whether the same edit also changed count or completion, producing a different primary event. Inspect `changed_fields`. |
| Several messages from one removal | Check booking, replenishment and destination-list events; these are distinct actions. A fixed notification ID shows only the latest one. |
| Rapid calls are missed | Use Queued mode and inspect the script's queue limit and traces. |
| Settings are present but the script disappeared | The script may have been renamed, removed or become unavailable. Select the current script again. |

Successful list and stock changes are not rolled back if a script is missing or fails. Failures are logged; HA List Manager does not automatically retry the call or promise durable delivery across restarts. Recursive calls back into the same list's script chain are skipped to avoid loops. Keep your follow-up logic explicit and do not rely on this hook as the only record of important data.

**Next:** [Inventory and replenishment](Inventory) · [Products](Products) · [Categories and labels example](Categories-and-Labels-Example).
