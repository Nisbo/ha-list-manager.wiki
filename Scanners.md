# Scanners, QR Modes and Pending Scans

**English** · [Deutsch](Scanners-DE)

[Home](Home) · [Products](Products) · [Inventory](Inventory) · [Script Connection](Script-Connection)

HA List Manager processes supported scanner events centrally in the **backend**. Existing inventory stock can be booked without an open dashboard; opening several cards does not create a separate booking listener in each card. Scans needing a decision remain reviewable instead of silently changing stock.

**Permissions:** Administrators register devices and configure routing/defaults in the backend. Normal signed-in users can activate the inventory card as scanner target, switch its mode and resolve scans offered in the matching card. The shared active target affects other users and scanners on that route. See [Permissions](Backend-Settings#permissions).

**Current scope:** The dedicated Bluetooth scanner workflow targets **inventory lists**. It does not route ordinary hardware scans directly to a shopping or to-do list. A stock removal can create a shopping request through configured [inventory replenishment](Inventory#4-configure-automatic-replenishment). Camera input inside a dashboard card is a separate workflow.

## 1. Connect a supported scanner to Home Assistant

For an **Eyoyo EY-015P in Bluetooth LE mode**, use the separate **Eyoyo EY-015P Barcode Scanner (BLE)** integration. A Home Assistant Bluetooth adapter or a compatible ESPHome Bluetooth proxy must be in range. Follow the hardware integration's [installation and pairing instructions](https://github.com/lyntoo/eyoyo-ey015p-ble-ha).

HA List Manager listens for that integration's **`eyoyo_barcode_scanned`** event. Its `code` contains the scanned value and `address` identifies the device. A generic Bluetooth keyboard/HID connection is not the same event connection.

To find the device address, inspect the scanner integration or listen for `eyoyo_barcode_scanned` in Home Assistant's developer event tools, then scan a barcode. Use the address reported by **your scanner**, not the placeholder shown in the example form.

### MQTT and entity sources

Select the applicable **Scanner source** when you register the device:

| Source | Setup |
| --- | --- |
| **MQTT (generic)**, since **1.1.0 Beta 2** | Enable MQTT in Home Assistant and enter the topic. Select plain text for a barcode alone or JSON and enter the barcode field path. If several scanners publish to one JSON topic, configure a distinguishing scanner value for each. An optional scan ID helps suppress repeats. Retained MQTT messages are ignored. |
| **Home Assistant entity**, since **1.1.0 Beta 4** | Select a scanner entity. Leave the barcode attribute blank to read its state, or enter the attribute containing the barcode. An optional scan-ID attribute lets the same barcode be scanned again with a new ID. Existing values at startup are ignored. |
| **USB 2 MQTT Scanner**, since **1.1.0 Beta 4** | Enable MQTT Discovery in the scanner and select its detected **Last scan** sensor. The integration reads the barcode and scan ID from its attributes. |

Register each physical scanner through one source to avoid duplicate bookings. The routing options below apply after HA List Manager recognizes the device.

## 2. Register the device in HA List Manager

Open **Scanner → Devices** in the administration panel, then choose **Create scanner**.

| Option | What to enter or choose |
| --- | --- |
| Name | A readable name, such as Kitchen scanner. |
| Scanner source | Choose the connection type and fill in its address, topic or entity. |
| Scanner enabled | Enable bookings for this physical device. Unknown or disabled devices are recorded as ignored rather than changing stock. |
| Routing | Active target/default target, or a fixed inventory and action. |

Choose the route, complete its settings and **Save**. Merely registering a device does not book stock.

### Route A: active target, otherwise the default

Choose **Active card / default target** when the same scanner should switch between inventories or booking modes.

![Complete Create scanner dialog using active target or default target routing](images/en/scanner-active.png)

*The example uses a neutral device name. Enter your own device address before saving.*

For this route, HA List Manager uses:

1. The **shared active inventory target and its action**, if one is selected.
2. Otherwise, the **default inventory and action** from HA List Manager's settings.
3. If neither supplies a valid inventory/action, the scan is logged with a missing-target error and no stock is booked.

An open card is not automatically the active target. In the inventory card's mode controls, use **Activate this inventory list as scanner target**. Changing the mode of an already active inventory also updates its scanner action.

There is **one shared active target**, not one per browser or per dynamically routed scanner. Switching it affects all scanners using this route. The Devices tab shows the active target; a fixed-route scanner is independent of it.

### Configure the fallback target

Open **HA List Manager → Settings** and find **Default target for scanners**. Select **Default inventory list** and **Default action**, then use **Save settings** at the bottom of the settings page.

![Scanner default-target settings section with inventory and action](images/en/scanner-default.png)

*The scanner settings shown here use the neutral Pantry example. Review the chosen default action before saving it.*

**Deactivating the active target does not disable the scanner or remove this fallback.** With a configured fallback, scans use that destination again. To stop a particular physical scanner from booking, disable that scanner in Devices.

### Route B: a fixed inventory and action

Choose **Fixed list and action** for a device with a permanent role, for example a pantry scanner that always stocks items in.

![Complete Create scanner dialog using a fixed inventory and Add stock action](images/en/scanner-fixed.png)

A fixed-route scanner ignores the shared active target, the default target **and the inventory mode QR codes**. Change its route in the backend if you want it to follow those controls. This prevents a shared mode change from redirecting a deliberately fixed device.

## 3. Choose the booking mode

| Mode | Purpose | Effect of a product scan |
| --- | --- | --- |
| Add stock | Increase stock | Adds the requested quantity to an existing inventory entry. A new assignment needs review first. |
| Remove stock | Decrease stock | Removes stock from the scanned product variant. Insufficient or missing stock requires review instead of silently creating a negative stock value. |
| Record | Register assignment | Registers a missing product in the inventory after review, normally starting at stock 0. An already registered item is not increased just by registering it again. |
| Correct | Set actual stock | Needs a new stock value. Without that value, the scan waits for input in the interface. |

A product scan from the hardware event normally represents **one unit**. The simulation can submit another quantity. A barcode identifies the product; it does not tell HA List Manager that you bought a six-pack unless you explicitly supply the appropriate count or have a product representing that package.

If the inventory card has a temporary-mode timeout configured, its running timer can return to the card's default mode and update an active scanner target. Check the active target/action in Devices and the scan history when verifying a setup.

## 4. Use the four inventory QR codes

In the inventory card, open **Actions → QR codes for booking modes**.

![Complete inventory QR-code dialog showing Add stock, Remove stock, Record and Correct](images/en/scanner-qr.png)

*These are screenshots of codes for an example inventory. Generate the codes from **your own inventory card**; the encoded list reference belongs to that installation. Do not use this wiki screenshot as your own control sheet.*

Scan the appropriate code with an enabled, dynamically routed scanner. It selects **that inventory and that action** as the shared active target. It does **not** book an item by itself. The next product scan uses the resulting target and action.

For example, scan Pantry's **Remove stock** code, then scan Milk. You do not need to type the inventory's internal ID. Fixed-route scanners ignore these control codes and keep their configured route.

The Eyoyo pairing/setup QR codes and HA List Manager's inventory QR codes serve different purposes: pair the hardware using its own integration/manual, then use HA List Manager's codes for inventory routing.

### QR codes that run an HA script

Since **1.1.0 Beta 6**, open **Scanners → Script QR codes**, choose a Home Assistant script and optionally enter an identifier such as `Kitchen`. Create the code and download it as a PNG. An enabled registered scanner starts the script independently of its assigned list. Deleting the saved code also disables printed copies.

The script receives `scanner_id`, `scanner_name`, and `scanned_at` (ISO 8601 in UTC). If you entered an identifier, it also receives `identifier`. For example, use `{{ identifier | default('') }}` in a template. See [task QR actions](To-do-Lists#qr-actions-for-existing-tasks) for codes linked to a specific task.

## 5. Understand product lookup and review

For a numeric product barcode, the backend checks the **local product database** first. For unknown codes, it queries the configured [product data source](Backend-Settings#product-data-source). The default source is Open Food Facts.

Product codes must contain **4–32 digits**; leading zeroes are part of the code. HA List Manager's own inventory control codes are handled separately. An arbitrary text QR code is not automatically a product.

```mermaid
flowchart TD
    A[Receive a supported scanner event] --> B{Known enabled device?}
    B -->|No| I[Record as ignored / no stock change]
    B -->|Yes| C[Resolve fixed route or active/default target]
    C --> D[Find product locally or use the configured source]
    D --> E{Product and action ready?}
    E -->|Yes: action can proceed| F[Apply inventory action in backend]
    E -->|No: unknown product or review needed| G[Offer to target card / keep pending]
    G -->|User reviews and saves| F
    G -->|User dismisses| H[Close pending request without booking]
    F --> J[Record result in scan history]
    F --> K[Optional configured replenishment]
    F --> L[Optional selected script event]
```

This diagram describes **product scans**. A valid inventory QR control code changes the target/mode without going through product lookup. A missing or invalid target also stops processing before a booking.

### A local product does not necessarily have inventory stock

Finding a product is not the same as finding its assignment in the selected inventory. If Milk is already in Products but not yet in Pantry, its first inventory scan requires review. Confirm initial stock, minimum and category rather than assuming it already belongs there.

A result from the product data source can already create a reusable **product record** before its inventory assignment is reviewed. Dismissing the pending scan does not necessarily remove that independent product record. No stock is booked merely because a product was found.

External data can be incomplete or wrong. Review the name, brand and package quantity when first assigning a product. Product category defaults and available saved categories can be used in the inventory workflow; an external lookup does not guarantee a correct category. See [Products](Products) and [Categories](Categories).

## 6. Handle pending scans

Open **Scanner → Pending** in the administration panel. A matching inventory card can also offer the scan for review. Having no dashboard open does not discard the request or silently accept it.

| Reason for waiting | What to do |
| --- | --- |
| Product not found locally or externally | Open the request and enter the missing product details, then review its inventory values. |
| Product data source unavailable | Leave the request pending and retry later, or enter the product manually. Existing local products can still be used. |
| Product not yet assigned to this inventory | Review the new inventory assignment, initial stock, minimum, replenishment rule and category. |
| Requested removal exceeds available stock | Check the actual stock and requested action before saving the reviewed result. |
| Correction without a new stock value | Enter the counted stock value. |
| An already empty item needs a shopping decision | Handle the offered decision in the interface; do not assume another unit was removed. |

Open a request from the pending-scan button in the inventory card or the backend's Pending tab. Several devices can view the same queue and request at the same time. Merely opening a request does not reserve it or book stock.

Choose **Edit** inside the request to make changes. Only one device can edit that request at a time; other devices show **Being edited on another device** and keep its fields read-only. A separate hint shows when the request is also open elsewhere. Different requests can be edited on different devices in parallel. Closing the view releases its editing right; a lost connection releases it automatically, while the request stays pending.

![Complete shared scan popup showing that another device is editing the request](images/en/scanner-shared-b6.jpg)

Check the **original action and requested quantity**, as well as the resulting stock shown in the form. The pending scan has already been received; saving resolves that request rather than asking you to scan the same item again. If two pending additions concern the same product, accepting their unchanged proposed quantities adds both amounts rather than replacing the first booking.

![Complete pending scan popup after taking over editing on this device](images/en/scanner-edit-b6.jpg)

If the scan was accidental, use **Discard** in the inventory card's queue or scan popup, or in the backend, and confirm. This dismisses the pending action without booking it, even if someone has its editor open. It is not an undo for stock that was already successfully changed. For a mistaken completed booking, check the actual stock and use **Correct** in the inventory card. If an **Undo** action is offered for that booking, its [60-second limit](Inventory#undo-a-mistaken-booking) applies; a scanner result alone does not provide a new Undo button.

Saving or discarding closes the matching popup on the other connected devices and removes the request from their queues. If another interface already processed or dismissed one, it cannot be applied again as the same request. **Scanning a product twice is still two separate scans**, so avoid repeating a scan just because it is waiting for review. Successful scanner bookings also show the product and stock change in the inventory cards' information area.

## 7. Read the scan history

Open **Scanner → History**. Physical and simulated scans appear in the same history, with information such as time, device/source, product or EAN, target inventory, action, stock before/after and the result message. A resolved or discarded pending request is distinguishable from a new successful booking.

| Result | Meaning |
| --- | --- |
| Success / resolved | The indicated action completed; read the message to distinguish a booking from a mode change or completed review. |
| Offered / pending / input required | User review is still needed. This is not a successful stock change. |
| Ignored | For example, an unknown/disabled physical device, or a mode code presented to a fixed-route scanner. |
| Discarded | A pending request was dismissed. |
| Error | Read the message: invalid code, missing/unavailable target or another failed step. |

Use the refresh and pagination controls when looking for a particular attempt. A green mode-change result does not mean that a product was stocked in.

## 8. Test without scanner hardware

Open **Scanner → Simulation**. The simulation remains available even if no physical scanner has been registered.

![Complete scanner simulation form with device, inventory, action, delay, EAN, quantity and Execute scan button](images/en/scanner-simulation.png)

*The neutral example is prepared for a local test product. Execute a simulation only when you intend to perform the displayed action.*

1. Choose **Simulation without device**, or optionally select a configured scanner.
2. Select the inventory and action explicitly.
3. Enter the EAN and quantity. **Correct** additionally needs the new stock value.
4. Choose immediate execution or a **5-, 10- or 20-second delay** if you want time to switch to the target card.
5. Choose **Execute scan** when you intend to perform the action, then inspect the result and any pending request.

**Simulation uses the real backend workflow.** It can change products and inventory, create shopping requests and invoke selected scripts. Use deliberate test data and check the replenishment rules first. A delayed scan is scheduled in the backend; navigating away is not a cancellation.

The simulator supplies an explicit inventory/action, so it does not prove that a physical scanner's Bluetooth connection, address matching or normal route selection works. Test the actual device separately after configuring it.

## 9. Example: scan → book → replenish → notify

Use an existing, individually managed **Milk** product in Pantry with stock **2**, minimum **2** and the continuous replenishment rule. Configure Groceries as its destination and enable automatic replenishment. If Milk belongs to a group, review the **group's** stock/minimum/rule instead.

1. Configure the physical scanner for the active/default route and select Pantry's **Remove stock** mode, for example with its generated QR code.
2. Scan Milk once. With sufficient existing stock, the backend books **2 → 1**, even without an open card.
3. The resulting stock is below minimum, so the continuous rule sends **1 × Milk** to Groceries. Existing shopping quantities are not subtracted.
4. If Pantry's script connection has **Remove stock** selected, the script receives `inventory_out`, quantity 1 and the stock values. The localized `message` text can be spoken directly.
5. If **Automatic replenishment** is also selected as a script event, `restock_automatic` is a separate call. A script on Groceries can additionally receive the resulting list-item event.
6. Check the scan history and the resulting shopping entry. Do not scan again to acknowledge the notification.

See [Inventory](Inventory) for fixed quantities, groups, locks and manual shortage transfer, and [Script Connection](Script-Connection) for the optional notification and speech scripts. Neither the scanner workflow nor a QR mode code automatically installs a script.

## Troubleshooting

### Camera input in the inventory card

The inventory card can show a camera-scan button in its input row. Enable it in that card's editor, open the card through **HTTPS or localhost**, and grant camera access when you intend to scan. An ordinary unsecured HTTP connection does not satisfy this camera requirement.

Camera scanning needs the card open, uses that inventory card's current mode and quantity, and can perform a real booking. It is different from the registered Bluetooth device path, which is handled centrally without a dashboard. The current shopping card accepts typed/scanner-keyboard EAN input but does not expose this inventory camera control. A barcode typed by a keyboard-style device is not automatically the dedicated BLE event path.

If the camera cannot start, check secure connection, browser camera support/permission and access to the scanner library. The inventory's QR mode codes are another separate feature; displaying a mode QR is not reading a product through the camera.

### Hardware and routing checks

| Symptom | Check |
| --- | --- |
| No scan arrives in HA List Manager | Scanner BLE connection, its separate integration and whether `eyoyo_barcode_scanned` is emitted. A keyboard typing into a field is not this hardware-event path. |
| Scan is ignored | Device registered with the event's address and enabled; fixed-route devices intentionally ignore mode QR codes. |
| Wrong inventory or mode | Fixed route first, otherwise the shared active target, otherwise the settings fallback. Check Devices and History rather than just which dashboard is open. |
| Deactivating the active card still allows bookings | A default target is configured. Deactivating the target does not disable the device. |
| Product exists but no stock changes | It may not be assigned to this inventory, or it may need review/correction. Check Pending. |
| Unknown product or lookup failure | Review Pending; add the missing details or retry when the external service is available. |
| Several script messages | Booking, replenishment and destination-list events are distinct. Select only the events you want to announce. |

**Next:** [Inventory](Inventory) · [Script Connection](Script-Connection) · [Products](Products).
