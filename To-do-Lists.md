# To-do Lists

[Home](Home) · [Quick Start](Quick-Start) · [Categories](Categories) · [Script Connection](Script-Connection)

A to-do list records **what needs doing**: take out the bins, check smoke alarms or update a server. Tasks have their own descriptions, categories, labels, due dates and repeat intervals. They do not create product records, book inventory or require barcodes.

Normal signed-in users can create, edit, complete, reschedule and remove tasks in the card. Backend list configuration and script/notification setup require an administrator. See [Permissions](Backend-Settings#permissions).

This guide uses **Household tasks** as an example. Screenshots show the German development interface. The list, task and template forms contain unsaved examples; the action menu shows an existing test task.

## 1. Create and configure the backend list

As an administrator, open **HA List Manager → Lists** (`Listen`), choose **Create list** (`Liste anlegen`) and select **Task list** (`Aufgabenliste`). Enter a name, review the available content and save.

![Complete Create task list dialog with category, label and template availability and bottom actions](images/todo-list-complete-de.png)

### Backend list options

| Option | What it controls |
| --- | --- |
| Name | The shared backend list name. A dashboard card can use a separate display title. |
| List type (`Listentyp`) | Choose Task list when creating it. The type cannot be changed afterwards. |
| Icon (`Symbol`) | An optional list icon; otherwise the list-type icon is used. |
| Global categories | Offers saved categories available to all list types. |
| Categories of this list type | Offers categories defined for to-do lists. The list's own categories remain available. |
| Global labels | Offers labels defined for all lists. |
| Labels for this list type | Offers to-do-type labels. The list's own labels remain available. |
| Templates for all to-do lists (`Vorlagen für alle To-do-Listen`) | Offers shared task templates in addition to this list's own templates. Shopping/inventory item chips are separate and are not offered as task templates. |

Open the saved list to reach its **Overview** (`Übersicht`) and **Entries** (`Einträge`). The overview contains its own categories, labels and templates, available-content switches and dashboard usage. Use **Edit list** (`Liste bearbeiten`) for configuration, **Create entry** (`Eintrag anlegen`) for a task and **Script connection** (`Skript-Anbindung`) for its optional script.

Disabling category or label scopes can affect existing assignments. Read the impact confirmation before saving. It does not delete the shared definitions.

These are HA List Manager's **backend task lists**. You do not need to select an ordinary Home Assistant `todo.*` entity. The separate [Bring! connection](Shopping-Lists#9-bring-lists) is a shopping workflow.

## 2. Connect a dashboard card

Choose **HA List Manager – To-do-Liste** in the dashboard card picker and select the desired backend list. Several cards can show the same tasks.

| Card option group | Typical choices |
| --- | --- |
| Header and layout | Custom title, icon and icon color; normal/large view; collapsible display. |
| Task display | Description and label visibility, font size, divider visibility and spacing. |
| Categories | Order, counters, due-date hints and warning symbols. |
| Task order and completion | Due date, alphabetical or manual order; show, hide or move completed tasks to the end. |
| Search and filters | Input search, initial date filter and optional filter button. |
| Actions | Default action and what a short click or long press does. See the action table below. |
| Templates | Visibility, position, filtering, grouping and the input-field popup button. |
| Due warnings | Separate advance-warning times for hourly, daily, monthly and non-repeating tasks, entered in minutes. |
| Optional outputs | Share and PDF buttons. Notification destinations and scripts are configured in the backend. |

For example, **120 minutes means two hours** of advance warning. These settings control the card's visual indication; they do not by themselves schedule a phone notification. Hiding a description or label in one card does not remove it from the task.

## 3. Create and edit tasks

Type a name in the card and choose **Add** (`Hinzufügen`) or press Enter. This opens the task form; review it and choose **Create task** (`Aufgabe anlegen`) to save. Click an existing task's name to edit it.

![Complete dashboard Create task dialog with description, date, time, monthly interval, category, labels and actions](images/todo-card-task-complete-de.png)

The example **Check smoke alarms** has a description, a due date of **7 November 2026 at 10:00**, and a repeat interval of **one month**. It is a task, not an inventory product.

### The corresponding backend form

Open **Lists → Household tasks → Entries** and create or edit an entry there:

![Complete backend Create task form with saved and dynamic categories, due date, time, interval, labels and actions](images/todo-backend-complete-de.png)

| Task field | Example and meaning |
| --- | --- |
| Name / Task (`Name` / `Aufgabe`) | Check smoke alarms. |
| Description (`Beschreibung`) | Instructions or notes for this task. |
| Category | One effective category, such as Home maintenance. |
| Dynamic category | A list-only category name when no saved category fits. In the card this is typed into the category field; the backend has a separate dynamic-name field. |
| Due date (`Fällig am` / `Fälligkeit`) | The date on which the task is due; optional. |
| Time (`Uhrzeit`) | Optional, and available once a date is selected. Leave it empty for a date-only task. |
| Repeat every (`Wiederholen alle`) | An optional positive whole number, with Hours, Days or Months as its unit. Leave it empty for no repeat interval. |
| Labels | Several additional properties, such as Upstairs and Safety. |

A task can have a due date without repeating, or an interval without an initial due date. **The interval alone does not create a starting date**: set a date before using either next-due action.

### Categories, dynamic categories and labels

Available definitions follow **Global → To-do lists → This list**, with higher priority to the right. Same-name definitions are resolved into the effective choice. The list's scope switches determine which shared definitions are available.

A dynamic category belongs to this list; it is not automatically a saved global or type-wide definition. In the backend, **Save permanently** (`Dauerhaft speichern`) makes it reusable. Labels provide additional properties across categories and are selected from saved definitions. See [Categories](Categories) and [Labels](Labels).

## 4. Choose the right task action

The checkbox-shaped **action box** can either open a menu or execute a configured shortcut. **It is not always a simple completion checkbox.** Check the card editor's **Default action** (`Standardaktion`) and **Action box behavior** (`Verhalten der Aktionsbox`).

| Behavior | Short click | Long press, about 0.6 seconds |
| --- | --- | --- |
| Open menu | Opens the action menu. | No separate shortcut. |
| Click: menu / long: default action | Opens the menu. | Executes the configured default action. |
| Click: default action / long: menu | Executes the configured default action. | Opens the menu. |

In menu mode, select an action and choose **Run** (`Ausführen`). Opening the menu alone does not perform the selected action.

![Complete task action menu with completion, edit, save template, due-date actions, delete and bottom actions](images/todo-actions-complete-de.png)

*This test card uses Next due date from now as its shortcut. A long press opens the menu shown here. Your card can use a different default.*

| Action | Result |
| --- | --- |
| Mark complete / Reopen (`Als erledigt markieren` / `Wieder öffnen`) | Changes completion only. It does not automatically advance a repeat interval. |
| Edit task (`Aufgabe bearbeiten`) | Opens the task's editable fields. |
| Save as template (`Als Vorlage speichern`) | Opens a separate form for a reusable task shortcut; it does not create another task immediately. |
| Remove due date (`Fälligkeit entfernen`) | Clears the due date while retaining the interval and completion state. Requires an existing due date. |
| Set next due date (`Nächste Fälligkeit setzen`) | Advances from the previous due date by the interval until a future occurrence is reached, and leaves the task open. Requires a date and interval. |
| Next due date from now (`Nächste Fälligkeit ab jetzt`) | Adds one interval to the time of the action, and leaves the task open. Requires a date and interval. |
| Delete task (`Aufgabe löschen`) | Opens a separate deletion confirmation. |

Unavailable due-date actions are disabled. The next-due actions **update the same task**; they do not create an occurrence history or a new task for each missed interval.

### Example: keep a schedule or restart the interval

Suppose **Check smoke alarms** was due **1 November at 10:00**, repeating every **7 days**, and you perform the action on **3 November at 15:00**:

- **Set next due date:** the next date is **8 November at 10:00**. The previous schedule remains the reference.
- **Next due date from now:** the next date is **10 November at 15:00**. The new interval starts at the time of the action.
- **Mark complete:** the task is completed and its date stays **1 November at 10:00**. Reopen it or use a next-due action when appropriate.

For a date-only task, daily and monthly rescheduling remain date-only. Months are calendar-month increments, not fixed 30-day periods; dates near a month end can roll into the following month. Use a day interval if you need a fixed number of days.

## 5. Find due tasks and manage completed work

The card can indicate **due**, **due soon** and future tasks. A date-only task is due on its chosen day; a task with a time becomes due at that time. Completed tasks do not produce the same active due warning.

| Filter | Tasks selected by date |
| --- | --- |
| All (`Alle`) | With or without a date. |
| Today (`Heute`) | Dates falling today. |
| Overdue (`Überfällig`) | Dates before today. |
| Overdue including today (`Überfällig inkl. heute`) | Dates before tomorrow, including today's later appointments. |
| Upcoming (`Zukünftig`) | Dates from tomorrow onward. |
| With due date (`Mit Fälligkeit`) | Any dated task. |
| Without due date (`Ohne Fälligkeit`) | Undated tasks. |

The **Today** filter is not limited to tasks already due at this minute. Likewise, **Overdue** is a date filter for previous days; a timed task already due earlier today is still part of Today.

The filter popup can remember a choice **for this list in this browser**. It does not change the backend list for other users. Search can match task name, description, category and label names; date filtering and completed-item visibility still apply.

**Delete completed tasks** asks for confirmation and removes completed entries from the list, including completed entries outside the current search result. Hiding completed tasks is only a display choice. Use Reopen if you need a completed task again instead of deleting it.

## 6. Create reusable to-do templates

Open **Chips & templates → To-do templates** (`Chips & Vorlagen → To-do-Vorlagen`) in the backend, then **Create template** (`Vorlage anlegen`). A template can apply to **all to-do lists** or **one specific to-do list**. Enable shared templates on the target list when needed.

![Complete backend To-do template dialog with task fields, next-weekday rule, recurrence, scope, color and bottom actions](images/todo-template-complete-de.png)

*This unsaved example uses Next selected weekday, Monday at 08:00, a seven-day repeat interval and Review before adding. The narrow date-rule control abbreviates its selected label; the explanatory text below it describes the full rule.*

| Template option | Meaning |
| --- | --- |
| Chip name (`Chipname`) | The shortcut's visible name, for example Bins on Monday. |
| Task name (`Aufgabenname`) | The created task's name, for example Take out the bins. It can differ from the shortcut name. |
| Icon and color | Appearance of the template. Use Standard color to clear a backend color override. |
| Description, category and labels | Values copied to the new task, subject to the target list's available definitions. |
| Due rule | Calculates the initial date when the template is used. See the rules below. |
| Repeat interval | Copied to the new task for its later next-due actions; separate from the initial due rule. |
| On click (`Beim Anklicken`) | Add directly, or open the task form for review first. New templates default to review first. |
| Scope (`Bereich`) | All to-do lists or one selected task list; shared template configuration requires an administrator. |

### Initial due-date rules

- **None:** no date or time.
- **On the day of clicking:** today, optionally at the configured time.
- **On the following day:** tomorrow, optionally at that time.
- **After an offset:** a chosen number of hours, days or months from use; an optional time can override the time component.
- **Next selected weekday:** the next occurrence of that weekday. Using a Monday template on Monday means **the following Monday**, not today.

The **initial due rule** and **repeat interval** solve different problems. In the example, using the template on Wednesday creates a task for the coming Monday at 08:00. Its seven-day interval is then available for rescheduling that task. Completion alone does not advance it.

Each use can create another task; a template is not a link to one unique recurring task. Review existing tasks before adding the same template again.

### Save an existing task as a template

Use **Save as template** in the task's editor or action menu. Review the separate template name, task name, scope and click behavior. The summary shows the inherited description, category, labels and interval.

Normal users can save a template **only for the current list**. Administrators can also choose the shared scope for all To-do lists. The backend template editor and its shared settings remain admin-only; the backend screenshots on this page show the administrator view.

The task's concrete date is **not** copied as a permanent template date. Configure a relative initial due rule in the backend afterwards if needed. Changing a template does not retroactively edit tasks already created from it.

In the card, templates can appear as chips or in the popup opened from the input field. Long-pressing a template offers its **Important** marker for that list. This marker and the card's template display/filter options do not change the task's due date.

## 7. Share, export or call a script

| Feature | Where to configure it |
| --- | --- |
| Share (`Teilen`) | Enable a notification destination in backend Notifications, assign it to this list for manual sending and enable the card's Share button. Review the destination selection before sending. |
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
