# Entity History

**English** · [Deutsch](Entity-History-DE)

[Home](Home) · [History Card](Entity-History-Card) · [Backend Settings](Backend-Settings) · [Backup and Restore](Backup-and-Restore)

Entity History stores HA entity reports in a backend archive and provides its own dashboard card. It is separate from product inventory and the panel's current-count Statistics page.

The backend controls **what is recorded and retained**. The [History Card](Entity-History-Card) controls **which saved values are displayed and how**. Adding a card does not start recording or import older history.

## Record selected entities

As an administrator, open **Entity inventory** in the backend. The **Add** tab selects an existing Home Assistant entity; choose **Record** to start archiving it. After activating recording, the panel opens **Manage** and asks **Add history?**. Enabling a source while HA is running captures its available current state and then new reports, subject to its recording filter. Older data is not automatically backfilled.

| Choice | Result |
| --- | --- |
| Complete | Requests the entire period still available in Recorder and HA long-term statistics, subject to the import limits below. |
| Selection | Opens the import dialog to choose dates and sources before starting. |
| No | Leaves recording enabled without importing older measurements. |

![Choice after recording is activated: Complete, Selection or No](images/en/history-import-choice.png)

Closing the prompt also leaves recording enabled. Resuming a paused source does not show this question. Selecting an already configured entity does not create a second archive.

For a standard HA `todo.*` entity, the recorded state is the number of incomplete tasks. This can chart changes such as **5 → 4 → 6 open tasks**. The archive stores the entity state and its attributes; it does not request or manage individual task contents, create products or convert the entity into a HA List Manager task list. See [To-do Lists](To-do-Lists) for that separate workflow.

![Complete Add tab with entity selection and recording explanation](images/en/history-setup-b6.jpg)

*The complete Add tab shows entity selection and the default recording filter. Existing archives are on the separate Manage tab; its Fill action opens the import options in a popup.*

### Identical values and restarts

The archive stores states, attributes and HA timestamps in the integration's own database, independently of Recorder retention. Separate new reports remain separate even when their value and attributes are identical. For example, **85 kg at 08:30 and again at 18:30** remains two measurements. This also works when a device writes its value into an HA number helper.

Nothing is recorded while Home Assistant is starting. Restoring the startup state, reloading the integration or renaming a tracked entity does not create an extra measurement. Restored placeholder states are ignored, and replaying an already stored report does not add it again. A new report actively sent by an integration after startup still counts: the archive cannot infer whether it represents another physical measurement.

### Ignore unknown and unavailable

**Do not record unknown and unavailable** is enabled by default for each entity. Set it when adding the source, or change it later under **Manage → Measurements**. While enabled, new live reports and history imports skip these two states entirely. Turn it off if availability changes are part of what you want to archive. Changing this setting does not resume a paused source or add a measurement.

The checkbox does **not** hide values that were already saved. In **Measurements**, choose **Hide existing unknown/unavailable values** and confirm **Hide values** to hide them together. This button appears only when the archive contains matching visible, recorded or imported values; it is available even if the checkbox was already enabled.

Original data and import identities are retained, so importing the same points again does not make them visible. Manually added values and measurements corrected to a normal value are left alone. Use **Show hidden values** to find a hidden point and restore it individually through its editor.

![Complete measurement dialog with the recording filter and action for hiding existing status values](images/en/history-recording-b6.jpg)

![Confirmation before hiding existing status values; originals remain stored](images/en/history-hide-b6.jpg)

## Manage tracked entities

The **Manage** tab searches by friendly name or entity ID. An archived entity that no longer exists in HA remains searchable by its stored ID. Each row shows its visible data-point count, any hidden-point count, detected value type and recorded period.

![Compact Manage tab with name/ID search and the Fill action on an archive row](images/en/history-manage.png)

| Action | Effect |
| --- | --- |
| Measurements | Browse, add, correct or hide individual saved values. |
| Fill | Opens the history-import popup for this entity. |
| Pause / Resume | Stops or resumes new recording; existing archived values remain available. |
| Delete archive | Requires confirmation and removes this integration's stored archive, corrections and hidden-value markers. It does not delete the HA entity or its Recorder history. |

## Fill earlier history

On the **Manage** tab, choose **Fill** on the intended entity row. Its popup contains the import settings; opening it does not start an import:

| Option | Meaning |
| --- | --- |
| From / Through inclusive | Optional date range. Empty fields use the history still available in HA. |
| Recorder states and attributes | Imports available historical state records; selected by default. |
| Add long-term statistics | Supplements available data with aggregated hourly statistics; off by default in the custom selection. |

![Complete import popup with entity context, date range and source options](images/en/history-import-options.png)

Select at least one source, then choose Fill inside the popup. Results and errors stay in that popup; Cancel starts no import. The entity name and ID identify which archive is affected. Your last confirmed custom selection is reused when reopening the popup within the current panel session; Complete does not overwrite it.

Imports avoid duplicating stored timestamps. Exact available Recorder values can replace uncorrected hourly aggregates at the same timestamp; saved corrections and hidden-value markers are retained. Separate Recorder timestamps remain separate even for identical values. The import cannot recover reports that Recorder did not retain.

**Import limits:** The result reports imported/already stored values, any ignored status values and any import limit. Each source read is currently capped at **200,000 records**; narrow the date range if the limit is reached. Complete requests the entire available period, rather than removing this safety limit.

Hourly statistics are **aggregates**, using mean where available, otherwise state or sum. They cannot reconstruct the original individual measurements or all original attributes. Data already purged from Recorder cannot be recreated merely by selecting a larger date range.

## Add or correct a measurement

Choose **Measurements** on the intended entity row. The dialog shows up to 100 measurements per page, newest first, including each measurement's source. Use **Older measurements** / **Newer measurements** to browse, or expand **Limit date range**.

![Complete measurement dialog with source labels, Show hidden values and visible page controls](images/en/history-precision-b8.jpg)

### Display precision

The **Use HA display precision** checkbox applies to this entity's archive. The help below it shows the currently available HA decimal precision. For example, with two decimal places a stored **21.349999** is displayed as **21.35**. Turning the checkbox off displays the original value in this dialog; if HA has no precision information, the value is displayed unchanged.

This is a display preference: it does not round or replace stored measurements, change HA's entity settings, resume paused recording or import history. A measurement's correction form still opens its original stored value for editing.

The [history card](Entity-History-Card#appearance-options) can use this preference as its default. An explicit card setting for value decimal places takes priority.

Choose **Add measurement** for a missing measurement, or the pencil beside an existing measurement to correct it. Enter the state/value and its time in your browser's local time zone. Numbers accept a decimal point or comma. The optional Attributes section is for additional values or units stored in the snapshot; existing attributes are retained unless you change them.

For example, if the archive says **25 °C** but the measurement was actually **21 °C**, edit it to **21**. Its original **25** remains stored separately, and the entry is marked **Corrected**. Editing it again still retains the original snapshot. Restoring the original value, time and attributes removes the correction marker. A corrected hourly import remains identified as an aggregate, rather than an individual measurement.

## Hide original values or delete manual values

For live, Recorder and long-term-statistics originals, the editor includes **Hidden**. Hiding retains the original and any correction in the database, but excludes the point from cards and ordinary history queries **before filters, limits and pagination**. Reimporting the same timestamp does not make it visible again. Merely hiding a value does not label it as corrected.

![Original measurement editor with the Hidden checkbox](images/en/history-original-editor.png)

Enable **Show hidden values** in the Measurements dialog to find them. Hidden rows have a visible marker. Edit the point and clear Hidden to show it again. This option is only available to administrators and is off by default.

For a **manually added** measurement, the editor offers a red **Delete measurement** action instead. A second confirmation identifies the value and time. Confirming permanently deletes that manual point and its corrections; correcting a manual point does not change its manual origin. Original HA measurements cannot be deleted through this action. Cancelling keeps the editor and data intact.

![Confirmation for deleting a manual measurement, showing the value and time](images/en/history-delete-manual.png)

Archive edits and visibility changes appear on a card at its next refresh or reload. The card refreshes periodically; you do not need to change the live entity to refresh the display.

These actions change only this integration's archive. They do not change the HA entity's current state or its Recorder history. Repeated imports do not overwrite the correction. New manual measurements are marked separately and do not affect live-state deduplication. If a measurement already exists at the chosen time, edit it instead of adding another manual measurement at that same time.

## Use the separate history card

Choose the HA List Manager **Entity History** card in the card picker and select an entity that is being archived. For example, after recording your own temperature sensor:

```yaml
type: custom:ha-list-manager-history-card
entity: sensor.your_temperature
view: list
values_to_show: 20
```

Replace the placeholder with your own tracked entity. This configuration displays existing archive data; it does not start recording by itself.

The dedicated [History Card guide](Entity-History-Card) covers every editor section, multiple entities, per-entity connection lines, examples and limits.

## Reference lines and measurement sources

These display options are documented on the card page: [reference lines](Entity-History-Card#reference-lines), [point symbols and the information button](Entity-History-Card#point-symbols-and-the-information-button), and [the collapsible legend](Entity-History-Card#legend-and-card-collapse). They change presentation, not archived values.

## Backups and scope

The database snapshot includes tracking settings, stored points, corrections and hidden-value markers. A full restore returns them to the snapshot's state. See [Backup and Restore](Backup-and-Restore).

Frequently reporting entities can grow the database and backups. Start with the entities whose long history you need. Bar charts and trend overlays are not supported.
