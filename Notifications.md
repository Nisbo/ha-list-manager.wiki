# Notifications

**English** · [Deutsch](Notifications-DE)

[Home](Home) · [Shopping Lists](Shopping-Lists) · [To-do Lists](To-do-Lists) · [Script Connection](Script-Connection)

Notifications have two parts: a reusable **destination**, and a **list assignment** deciding when that list sends to it. One destination can serve several lists. Configure these in **HA List Manager → Notifications** as an administrator.

Normal signed-in users can use **Share** in a configured list card to send to its assigned, enabled manual destinations. The card shows destination names; target addresses and delivery configuration remain private. Creating destinations or changing assignments requires an administrator. See [Permissions](Backend-Settings#permissions).

Central list notifications currently support **local shopping, Bring! and to-do lists**. Inventory lists are not offered in this assignment page. For booking, replenishment or scanner feedback, use an inventory [Script connection](Script-Connection).

From **1.0.0b10**, saved entries from [Alexa input](Alexa) can trigger the target shopping list's configured add/count-change notifications like other saved changes. Alexa input and outbound delivery are separate settings. The offline Alexa Test does not change the list or trigger automatic delivery.

## 1. Create a destination

On **Destinations**, choose **Create destination**.

![Complete Create destination dialog with a persistent HA notification example, name, format, enabled switch and actions](images/en/notification-destination.png)

*This unsaved example uses Home Assistant's notification area. Other providers display their own target controls. No message was sent for the screenshot.*

| Field | Meaning |
| --- | --- |
| Name | A readable destination name, such as Household updates. |
| Delivery type | Choose the provider below. |
| Target | Depending on the delivery type, select the configured Telegram chat, notify entity, Ntfy entity or separate notify service. The persistent HA provider needs no target. |
| Open on tap | Optional URL/path for a matching Companion App target under Notify entity. It is not supported for arbitrary notify destinations. |
| Title | Optional fixed title. Without one, manual list delivery uses the list name. |
| Message format | Choose a format offered for that provider; actual rendering and length limits depend on the destination. |
| Destination enabled | Disabled destinations remain saved but are not used for delivery. |

| Provider | Available format choices / prerequisite |
| --- | --- |
| Telegram | Text, HTML or Markdown; choose the chat of your configured Telegram bot. |
| Notify entity (devices, services) | Text; requires an available non-Telegram notify target. |
| HA notification area | Text or Markdown. The message remains in HA until dismissed. |
| Separate notify service | Text, Markdown or HTML; configure the legacy service in HA first and confirm it supports the chosen format. Telegram, Mobile App, Ntfy and persistent destinations have their own delivery types. |
| Ntfy | Text or Markdown; requires the Ntfy integration and target. |

For a bot message, choose **Delivery type → Telegram**, then select **Telegram chat**. Configured Telegram chat entities are offered in this dedicated selection rather than the general Notify entity or Separate notify service choices. Telegram does not use the Companion App's **Open on tap** field.

New destinations start with **Text**. For Telegram, **Message format** also offers **HTML** and **Markdown**. The selected format is sent explicitly for this destination and **overrides the bot's default format**; it is not inherited from the bot's configuration.

Save the destination. **Test** on its row sends a real test message; it is not a dry run and does not establish a list assignment.

## 2. Assign it to a list

Open **Assign lists**, expand a list and tick the destination. Expand its **Settings**:

| Assignment option | Meaning |
| --- | --- |
| Offer for manual sending | Includes it in the card's Share destination selection. |
| Automatic content: Off | No automatic delivery; manual delivery can still be enabled. |
| Collected changes | Sends a summary of batched changes. |
| Full list | Sends the current open entries after a qualifying change. |
| Changes and full list | Sends both. |
| Wait time | 0–86,400 seconds. New assignments start at 15 seconds; 0 sends immediately. |
| Notify on | Added, edited, completed, reopened and deleted; shopping/Bring! also offer count increased/decreased. |

Choose **Save assignment** for that list. These settings are per list **and** destination: the same phone could receive changes from Groceries but manual-only messages from Household tasks.

**Send now** sends to the list's enabled manual destinations using saved assignments. To use the card, also enable its Share button; the card then offers assigned manual destinations for selection. Selecting a destination in a settings draft is not the same as saving its assignment.

## 3. Understand automatic delivery

The wait period restarts as saved changes accumulate. For example, with a 15-second wait, adding Milk and then Bread five seconds later normally produces a combined message 15 seconds after the later change. This is a debounce delay, not a daily schedule or a due-date reminder.

The batch keeps the initial and final state of an entry. Returning an entry to its initial state can remove it from the pending changes. Once a selected change has enrolled that entry in a batch, subsequent changes to the same entry can update its final state even if those later change types are not individually selected.

Waiting automatic batches are stored in the database and rescheduled when the integration starts again. A failed automatic send is logged and scheduled for another attempt after five minutes. This differs from the script hook, which does not provide a persistent retry queue. Delivery still depends on Home Assistant and the external provider; it is not an exactly-once external messaging guarantee.

Full-list notifications include **open entries only**, grouped by category. They are independent of a card's current search/filter. Shopping output includes counts and the offer condition; to-do output includes description, due information and repeat interval. PDF exports have their own content rules and include completed entries too.

Automatic notifications react to **saved entry changes**, not merely time passing until a task becomes due. Use a separate HA automation/script if you need a timed reminder; the card's due-warning colors do not schedule one.

## 4. A small setup example

1. Create an enabled persistent HA destination called Household updates.
2. Assign it to Groceries and enable manual sending.
3. Set automatic content to Collected changes, wait 15 seconds, and select Added and Count increased. Save the assignment.
4. If you intend to test real delivery, add Milk and increase its count. Wait for the resulting notification and check its contents.
5. Use Share for a deliberate manual list message, or disable automatic content while retaining manual sending.

Changing entries during this test still changes the real list. The optional [script test example](Script-Connection#3-try-the-notification-example) is a different feature; creating that script does not configure these destinations.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Share button absent | Card option enabled, destination enabled and saved manual assignment present. |
| Test succeeds but changes do not notify | Test only checks the destination. Review the list assignment, automatic mode, selected events and wait time. |
| HTML appears as unsupported content | Choose a format actually supported by the selected notify service. |
| Tap link fails | It requires the corresponding Companion App service; generic notify targets do not support this option. |
| No message exactly when a task becomes due | Automatic list delivery responds to saved changes, not a clock-based due trigger. |

**Next:** [Script Connection](Script-Connection) · [Backend Settings](Backend-Settings) · [To-do Lists](To-do-Lists).
