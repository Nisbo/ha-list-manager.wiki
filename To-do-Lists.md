# To-do Lists

**English** · [Deutsch](To-do-Lists-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Categories](Categories) · [Script Connection](Script-Connection)

A to-do list records **what needs doing**: take out the bins, check smoke alarms or update a server. Tasks have their own descriptions, categories, labels, due dates and repeat intervals. They do not create product records, book inventory or require barcodes.

Normal signed-in users can create, edit, complete, reschedule and remove tasks in the card. Backend list configuration and script/notification setup require an administrator. See [Permissions](Backend-Settings#permissions).

This guide uses **Household tasks** as an example. Screenshots show the English interface with neutral example tasks and template settings.

Tasks from the original card can be copied with their categories, configured chips, due dates and supported repeat intervals using [Import from the Original Card](Data-Import). The result is a new local To-do list, with no product records.

## 1. Create and configure the backend list

As an administrator, open **HA List Manager → Lists**, choose **Create list** and select **Task list**. Enter a name, review the available content and save.

![Complete Create task list dialog with category, label and template availability and bottom actions](images/en/todo-list-b11.jpg)

### Backend list options

| Option | What it controls |
| --- | --- |
| Name | The shared backend list name. A dashboard card can use a separate display title. |
| List type | Choose Task list when creating it. The type cannot be changed afterwards. |
| Icon | An optional list icon; otherwise the list-type icon is used. |
| Capitalize the first letter of free items | Off by default. Capitalizes task names when creating or editing them; enabling it does not retroactively rename tasks. |
| Global categories | Offers saved categories available to all list types. |
| Categories of this list type | Offers categories defined for to-do lists. The list's own categories remain available. |
| Global labels | Offers labels defined for all lists. |
| Labels for this list type | Offers to-do-type labels. The list's own labels remain available. |
| Templates for all to-do lists | Offers shared task templates in addition to this list's own templates. Shopping/inventory item chips are separate and are not offered as task templates. |

This capitalization setting belongs to the backend list, so it applies when creating or editing free task names even without a dashboard open. For example, `clean the fridge` can become **Clean the fridge**. It creates no product record. See the [shared list-setting explanation](Shopping-Lists#capitalize-free-item-names).

Open the saved list to reach its **Overview** and **Entries**. The overview contains its own categories, labels and templates, available-content switches and dashboard usage. Use **Edit list** for configuration, **Create entry** for a task and **Script connection** for its optional script.

Disabling category or label scopes can affect existing assignments. Read the impact confirmation before saving. It does not delete the shared definitions.

These are HA List Manager's **backend task lists**. You do not need to select an ordinary Home Assistant `todo.*` entity. The separate [Bring! connection](Shopping-Lists#9-bring-lists) is a shopping workflow.

## 2. Connect a dashboard card

Choose the **HA List Manager To-do card** in the dashboard card picker and select the desired list by its readable name in the entity field. Several cards can show the same tasks.

| Card option group | Typical choices |
| --- | --- |
| Header and layout | Custom title, icon and icon color; normal/large view; collapsible display. |
| Task display | Description and label visibility, font size, divider visibility and spacing. |
| Categories | Order, counters, due-date hints and warning symbols. |
| Label grouping | Optional toolbar switch between category and label sections, with a browser-saved view. |
| Task order and completion | Due date, alphabetical or manual order; show, hide or move completed tasks to the end. |
| Search and filters | Input search, temporary opening of matching groups, initial date filter and optional filter button. |
| Actions | Default action and what a short click or long press does. See the action table below. |
| Templates | Visibility, position, filtering, grouping and the input-field popup button. |
| Advance warning times | Separate minute values for hourly, daily, monthly and non-repeating tasks; 0 disables orange advance warning and a date-only red-warning option is available. |
| Optional outputs | Share and PDF buttons. Notification destinations and scripts are configured in the backend. |

For example, **120 minutes means two hours** of advance warning. These settings control the card's visual indication; they do not by themselves schedule a phone notification. Hiding a description or label in one card does not remove it from the task.

### Add a link to a task

Since **1.2.0b3**, enter an HTTP or HTTPS address in **URL (optional)** when creating or editing a task. Turn on **Show link icon next to task name** in the card editor to open the address in a new tab directly from the task row. The option is off by default.

### Optional label view

Open **General → Switchable label grouping** in the card editor. Choose **Disabled** (the default), **Enabled – initially categories** or **Enabled – initially labels**. An enabled setting adds a button to the options bar. Its last selection is saved for this card in the current browser and takes precedence over the initial view.

For example, **Check smoke alarms** can appear under both **Monthly** and **Safety** while keeping its original category. Completing, editing, rescheduling or deleting it updates every representation of that same task. The overall task count does not double. Label sections use the labels' icons and colors, and tasks without labels appear under **Without label**. The expand/collapse-all button follows the active grouping; category and label sections keep separate saved states. See [Label grouping](Labels#group-by-labels) and the [worked example](Categories-and-Labels-Example). PDF and list notifications keep their existing category-based output.

Colored category and label headings automatically use a readable light or dark foreground. This also keeps white labels readable; see [Header colors](Categories#header-colors-and-search-results).

### Search inside collapsed groups

**General → Automatically open groups while searching** is enabled by default in the native card editor. It applies when **Filter tasks while typing** filters the list entries; template filtering alone does not activate it.

For example, searching for **smoke alarms** opens a previously collapsed **Home maintenance** section when it contains a match. Category and label views both support this. Clearing the input, with the clear button or keyboard, restores the previous state: sections that were closed close again, while previously open sections stay open. The saved browser state is not changed by the search. During temporary opening, matching groups stay open and the collapse-all control is unavailable.

Disable **Automatically open groups while searching** to keep sections in their saved state during a search. This does not disable the list filter itself.

Task filtering is off by default on the To-do card. Enable **Filter tasks while typing** if the input should also filter existing tasks.

## 3. Create and edit tasks

Type a name in the card and choose **Add** or press Enter. This opens the task form; review it and choose **Create task** to save. Click an existing task's name to edit it.

![Complete dashboard task editor with quick icons, due date, recurrence and separate collapsible category and label sections](images/en/todo-editor-b9.jpg)

**Category** and **Labels** are separate collapsible sections. Click a heading to open or close only that section; the category heading does not open its drop-down. The browser remembers each state for this card and user. A closed heading shows the category or label count. Quick icons still change the selection while closed, without losing the draft or disabling the unsaved-change check.

The **Check smoke alarms** example includes a description, an optional due date/time and a repeat interval. It is a task, not an inventory product. On narrow screens, date and time use separate full-width rows; the recurrence value and unit stay aligned.

![Complete mobile task editor with separate date and time rows, aligned recurrence fields and pending-change indicator](images/en/todo-editor-mobile-b8.jpg)

*Check smoke alarms is due on 1 December at 09:00, repeating every six months. The edited description is still a draft.*

The three quick icons below the title open **category**, **labels** and **Save as template**. **Show edit shortcuts** in the native card editor is on by default. Disabling it keeps the normal category/label fields and the template action at the bottom.

When an existing task changes, **Not saved yet** appears. **Cancel** or Close asks whether to discard the pending changes; canceling that question keeps the draft, focus and scroll position. Saving updates the task without an extra discard question. Changing date, time, recurrence, category or labels counts as an edit too.

**Save as template** from the editor uses the current draft, including its description, category, labels and recurrence. Returning from the template form, after saving or canceling it, preserves the task draft. Saving a template does not save the edited task or create another task; choose **Save** in the task form separately.

### The corresponding backend form

Open **Lists → Household tasks → Entries** and create or edit an entry there:

![Complete backend task editor with saved and dynamic categories, due date, time, interval, labels and actions](images/en/backend-todo-editor-b7.jpg)

| Task field | Example and meaning |
| --- | --- |
| Name / Task (`Name` / `Aufgabe`) | Check smoke alarms. |
| Description | Instructions or notes for this task. |
| Category | One effective category, such as Home maintenance. |
| Dynamic category | A list-only category name when no saved category fits. In the card this is typed into the category field; the backend has a separate dynamic-name field. |
| Due date (`Fällig am` / `Fälligkeit`) | The date on which the task is due; optional. |
| Time | Optional, and available once a date is selected. Leave it empty for a date-only task. |
| Repeat every | An optional positive whole number, with Hours, Days or Months as its unit. Leave it empty for no repeat interval. |
| Labels | Several additional properties, such as Upstairs and Safety. |

A task can have a due date without repeating, or an interval without an initial due date. **The interval alone does not create a starting date**: set a date before using either next-due action.

### Categories, dynamic categories and labels

Available definitions follow **Global → To-do lists → This list**, with higher priority to the right. Same-name definitions are resolved into the effective choice. The list's scope switches determine which shared definitions are available.

A dynamic category belongs to this list; it is not automatically a saved global or type-wide definition. In the backend, **Save permanently** makes it reusable. Labels provide additional properties across categories and are selected from saved definitions. See [Categories](Categories) and [Labels](Labels).

Both search fields have a **tap/hand button** for the drop-down and a **grid button** for a searchable chip popup. Select one category directly; toggle several labels and use **Apply selection**. These choices update only the task draft until you save its parent form. Canceling the popup leaves the previous selection unchanged. The same controls are available in the backend task/template editors. See [Categories](Categories#select-a-category-on-an-entry) and [Labels](Labels#assign-labels).

Status and error banners have a right-hand **X**. Closing a message does not complete, reopen or delete a task. See [Dismiss a message](Concepts#dismiss-a-message).

## 4. Choose the right task action

The checkbox-shaped **action box** can either open a menu or execute a configured shortcut. **It is not always a simple completion checkbox.** Check the card editor's **Default action** and **Action box behavior**.

| Behavior | Short click | Long press, about 0.6 seconds |
| --- | --- | --- |
| Open menu | Opens the action menu. | No separate shortcut. |
| Click: menu / long: default action | Opens the menu. | Executes the configured default action. |
| Click: default action / long: menu | Executes the configured default action. | Opens the menu. |

In menu mode, select an action and choose **Run**. Opening the menu alone does not perform the selected action.

![Complete task action menu with completion, edit, save template, due-date actions, delete and bottom actions](images/en/todo-actions.png)

*The menu offers only actions applicable to the selected task. The card's action-box configuration determines whether a click or long press opens it.*

| Action | Result |
| --- | --- |
| Mark complete / Reopen (`Als erledigt markieren` / `Wieder öffnen`) | Changes completion only. It does not automatically advance a repeat interval. |
| Edit task | Opens the task's editable fields. |
| Save as template | Opens a separate form for a reusable task shortcut; it does not create another task immediately. |
| Remove due date | Clears the due date while retaining the interval and completion state. Requires an existing due date. |
| Set next due date | Advances from the previous due date by the interval until a future occurrence is reached, and leaves the task open. Requires a date and interval. |
| Next due date from now | Adds one interval to the time of the action, and leaves the task open. Requires a date and interval. |
| Delete task | Opens a separate deletion confirmation. |

Unavailable due-date actions are disabled. The next-due actions **update the same task**; they do not create an occurrence history or a new task for each missed interval.

### Record checks and pause monitoring

Since **1.1.0**, completing a task or setting its next due date records **Last checked**. The action menu can also set that time directly. The card editor controls whether it appears and whether it shares a line with the due date. Use **Pause monitoring** on an individual task to keep its due date while excluding it from due warnings and the next-due calculation.

### QR actions for existing tasks

Since **1.1.0**, choose **Create QR code…** in a task's action menu. Select completion, the next due date from today or from the previous date, or **Set only Last checked to now**. You can copy, download or print the QR code. It continues to refer to the task if you rename it.

Use the camera button in the To-do toolbar to scan the code. Camera scans ask for confirmation by default. The card editor lets you enable direct execution. Registered scanners run the action centrally from their assigned workflow, including when the To-do card is closed. A paused task remains paused.

### Manual task order

Since **1.1.0**, the card editor offers **Manually with drag & drop** for local tasks. Move entries within a category with the grip or arrow keys. Filtering preserves hidden entries' positions. The drag grips are available in category view. The default sort is still by due date.

### Example: keep a schedule or restart the interval

Suppose **Check smoke alarms** was due **1 November at 10:00**, repeating every **7 days**, and you perform the action on **3 November at 15:00**:

- **Set next due date:** the next date is **8 November at 10:00**. The previous schedule remains the reference.
- **Next due date from now:** the next date is **10 November at 15:00**. The new interval starts at the time of the action.
- **Mark complete:** the task is completed and its date stays **1 November at 10:00**. Reopen it or use a next-due action when appropriate.

For a date-only task, daily and monthly rescheduling remain date-only. Months are calendar-month increments, not fixed 30-day periods; dates near a month end can roll into the following month. Use a day interval if you need a fixed number of days.

## 5. Find due tasks and manage completed work

The card can indicate **due**, **due soon** and future tasks. A date-only task is due on its chosen day; a task with a time becomes due at that time. Completed tasks do not produce the same active due warning.

### Date-only red warnings and optional orange advance warning

Open **Advance warning times** in the native card editor. **Mark date-only tasks red after the day ends** is **off by default**.

| Setting | Task with a date but no time | Task with an explicit time |
| --- | --- | --- |
| Off | Turns red from the start of its local due day. | Turns red at its exact deadline. |
| On | Turns red at the next local midnight, after its due day has ended. | Keeps its exact deadline. |

For a task dated **15 May** without a time, enabling this option postpones the red marking until **16 May, 00:00**. It changes the card's warning calculation, not the saved due date, recurrence actions or the date filters below.

![Complete Advance warning times section in the To-do card editor, with the date-only day-end option and per-task-type minute values](images/en/todo-due-options-b10.jpg)

The separate orange warning values are in **minutes**. Initial values are **10** for hourly repeats, **120** for daily repeats, **1,440** for monthly repeats and **120** for tasks without a repeat interval. Set the relevant value to **0** to disable only that type's orange advance warning. Red overdue marking remains active. With the day-end option enabled, a 120-minute warning for a date-only task starts two hours before the next midnight.

These settings do not send notifications or guarantee that today's date stays white: orange warnings are a separate choice. Use 0 for that task type if you want no orange advance warning either.

| Filter | Tasks selected by date |
| --- | --- |
| All | With or without a date. |
| Today | Dates falling today. |
| Overdue | Dates before today. |
| Overdue including today | Dates before tomorrow, including today's later appointments. |
| Upcoming | Dates from tomorrow onward. |
| With due date | Any dated task. |
| Without due date | Undated tasks. |

The **Today** filter is not limited to tasks already due at this minute. Likewise, **Overdue** is a date filter for previous days; a timed task already due earlier today is still part of Today.

The filter popup can remember a choice **for this list in this browser**. It does not change the backend list for other users. Search can match task name, description, category and label names; date filtering and completed-item visibility still apply.

**Delete completed tasks** asks for confirmation and removes completed entries from the list, including completed entries outside the current search result. Hiding completed tasks is only a display choice. Use Reopen if you need a completed task again instead of deleting it.

## 6. Create reusable to-do templates

Open **Chips & templates → To-do templates** in the backend, then **Create template**. A template can apply to **all to-do lists** or **one specific to-do list**. Enable shared templates on the target list when needed.

![Complete backend Smoke alarms template with due-on-click rule, six-month recurrence, scope and bottom actions](images/en/backend-todo-template-b7.jpg)

*The unsaved **Smoke alarms** template creates **Check smoke alarms**, due on the day the chip is clicked, with no fixed time. Its repeat interval is **six months**, and **Edit first** opens the task form before creation. The explanation below the due-rule field describes its full meaning.*

| Template option | Meaning |
| --- | --- |
| Chip name | The shortcut's visible name, for example Bins on Monday. |
| Task name | The created task's name, for example Take out the bins. It can differ from the shortcut name. |
| Icon and color | Appearance of the template. Use **Use default color** to clear a backend color override. |
| Description, category and labels | Values copied to the new task, subject to the target list's available definitions. |
| Due rule | Calculates the initial date when the template is used. See the rules below. |
| Repeat interval | Copied to the new task for its later next-due actions; separate from the initial due rule. |
| On click | **Add directly** creates the task immediately; **Edit first** opens its form for review. New templates default to Edit first. |
| Scope | All to-do lists or one selected task list; shared template configuration requires an administrator. |

### Initial due-date rules

- **No due date:** no date or time.
- **On the day it is clicked:** today, optionally at the configured time.
- **On the following day:** tomorrow, optionally at that time.
- **After an interval:** a chosen number of hours, days or months from use; an optional time can override the time component.
- **Next selected weekday:** the next occurrence of that weekday. Using a Monday template on Monday means **the following Monday**, not today.

The **initial due rule** and **repeat interval** solve different problems. In the shown Smoke alarms example, using the template creates a task due that same day, without a fixed time. Its six-month interval is then available for rescheduling that task. Completion alone does not advance it.

Each use can create another task; a template is not a link to one unique recurring task. Review existing tasks before adding the same template again.

### Save an existing task as a template

Use **Save as template** in the task's editor or action menu. Review the separate template name, task name, scope and click behavior. The summary shows the inherited description, category, labels and interval.

Normal users can save a template **only for the current list**. Administrators can also choose the shared scope for all To-do lists. The backend template editor and its shared settings remain admin-only; the backend screenshots on this page show the administrator view.

The task's concrete date is **not** copied as a permanent template date. Configure a relative initial due rule in the backend afterwards if needed. Changing a template does not retroactively edit tasks already created from it.

In the card, templates can appear as chips or in the popup opened from the input field. Long-pressing a template offers its **Important** marker for that list. This marker and the card's template display/filter options do not change the task's due date.

## 7. Share, export or call a script

| Feature | Where to configure it |
| --- | --- |
| Share | Enable a notification destination in backend Notifications, assign it to this list for manual sending and enable the card's Share button. Review the destination selection before sending. |
| Automatic list notifications | Backend notification assignments define their events, content and delay. Card warning colors alone do not send these notifications. |
| PDF export | Enable the card's PDF button. Output includes task completion, descriptions, due dates and repeat information. It uses the full list, rather than only the current on-screen search/filter result. |
| Script connection | Select one optional script for this list and the relevant events. Completion, reopening and a due-date edit are distinct changes. See [Script Connection](Script-Connection). |

Share/PDF actions can appear in the header's compact menu on a narrow card. A PDF is a document, not a synchronized task list or database backup.

A full-list **notification** contains open tasks only, whereas PDF includes completed tasks too. See [Notifications](Notifications) for destination formats, per-list event choices, delays and retry behavior.

The date/interval **Copy** and **Paste** buttons in the task editor are another browser-local convenience. They also carry the category name. Review the pasted values before saving; this is not a shared template or a full task copy.

## Example: a monthly maintenance task

1. Create **Check smoke alarms** in Household tasks.
2. Add the description, select Home maintenance and optional labels such as Safety.
3. Set **7 November 2026, 10:00**, repeating every **1 month**.
4. After the check, choose **Set next due date** to retain its schedule, or **Next due date from now** to restart the interval from the action time.
5. If you only want to archive the task as done, use **Mark complete** instead. Review before using Delete completed tasks.

**Next:** [Categories](Categories) · [Labels](Labels) · [Script Connection](Script-Connection) · [Shopping Lists](Shopping-Lists).
