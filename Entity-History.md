# Entity History — Development Preview

[Home](Home) · [History Card](Entity-History-Card) · [Backend Settings](Backend-Settings) · [Backup and Restore](Backup-and-Restore)

**This feature is still in development.** It already has a backend archive and its own dashboard card, but is not presented as a finished long-term statistics product. It is separate from product inventory and the panel's current-count Statistics page.

The backend controls **what is recorded and retained**. The [History Card](Entity-History-Card) controls **which saved values are displayed and how**. Adding a card does not start recording or import older history.

## Record selected entities

Open **Entity inventory** (`Entity-Inventar`) in the backend. The **Add** (`Hinzufügen`) tab selects an existing Home Assistant entity; choose **Record** (`Protokollieren`) to start archiving it. After activating recording, the panel opens **Manage** (`Verwalten`) and asks **Add history?** (`Historie hinzufügen?`). Recording itself captures the available current state and new reports; it does not automatically backfill older data.

| Choice | Result |
| --- | --- |
| Complete (`Komplett`) | Requests the entire period still available in Recorder and HA long-term statistics, subject to the import limits below. |
| Selection (`Auswahl`) | Opens the import dialog to choose dates and sources before starting. |
| No (`Nein`) | Leaves recording enabled without importing older measurements. |

![Choice after recording is activated: Complete, Selection or No](images/entity-history-import-choice-de.png)

Closing the prompt also leaves recording enabled. Resuming a paused source does not show this question. Selecting an already configured entity does not create a second archive.

For a standard HA `todo.*` entity, the recorded state is the number of incomplete tasks. This can chart changes such as **5 → 4 → 6 open tasks**. The archive stores the entity state and its attributes; it does not request or manage individual task contents, create products or convert the entity into a HA List Manager task list. See [To-do Lists](To-do-Lists) for that separate workflow.

![Complete Add tab with entity selection and recording explanation](images/entity-history-setup-de.png)

*The Add tab is shown in full. Existing archives are on the separate Manage tab; its Fill action opens the import options in a popup. Recording was not started for this screenshot.*

### Identical values and restarts

The archive stores states, attributes and HA timestamps in the integration's own database, independently of Recorder retention. Every new HA report is saved, even if its value and attributes match the preceding report. For example, **85 kg at 08:30, 12:30 and 18:30** remains three separate points. This also works when a device writes its value into an HA number helper.

Merely loading an unchanged current state when tracking starts does not add a duplicate. Restored placeholder states are ignored, and replaying an already stored report does not add it again. A new report actively sent by an integration after startup still counts: the archive cannot infer whether it represents another physical measurement.

## Manage tracked entities

The **Manage** tab searches by friendly name or entity ID. An archived entity that no longer exists in HA remains searchable by its stored ID. Each row shows its visible data-point count, any hidden-point count, detected value type and recorded period.

![Compact Manage tab with name/ID search and the Fill action on an archive row](images/entity-history-manage-de.png)

| Action | Effect |
| --- | --- |
| Measurements (`Messwerte`) | Browse, add, correct or hide individual saved values. |
| Fill (`Auffüllen`) | Opens the history-import popup for this entity. |
| Pause / Resume | Stops or resumes new recording; existing archived values remain available. |
| Delete archive | Requires confirmation and removes this integration's stored archive, corrections and hidden-value markers. It does not delete the HA entity or its Recorder history. |

## Fill earlier history

On the **Manage** tab, choose **Fill** (`Auffüllen`) on the intended entity row. Its popup contains the import settings; opening it does not start an import:

| Option | Meaning |
| --- | --- |
| From / Through inclusive | Optional date range. Empty fields use the history still available in HA. |
| Recorder states and attributes | Imports available historical state records; selected by default. |
| Add long-term statistics | Supplements available data with aggregated hourly statistics; off by default in the custom selection. |

![Complete import popup with entity context, date range and source options](images/entity-history-import-options-de.png)

Select at least one source, then choose Fill inside the popup. Results and errors stay in that popup; Cancel starts no import. The entity name and ID identify which archive is affected. Your last confirmed custom selection is reused when reopening the popup within the current panel session; Complete does not overwrite it.

Imports avoid duplicating stored timestamps. Exact available Recorder values can replace uncorrected hourly aggregates at the same timestamp; saved corrections and hidden-value markers are retained. Separate Recorder timestamps remain separate even for identical values. The import cannot recover reports that Recorder did not retain.

**Import limits:** The result reports imported/already stored values and any import limit. Each source read is currently capped at **200,000 records**; narrow the date range if the limit is reached. Complete requests the entire available period, rather than removing this safety limit.

Hourly statistics are **aggregates**, using mean where available, otherwise state or sum. They cannot reconstruct the original individual measurements or all original attributes. Data already purged from Recorder cannot be recreated merely by selecting a larger date range.

## Add or correct a measurement

Choose **Measurements** (`Messwerte`) on the intended entity row. The dialog shows up to 100 measurements per page, newest first, including each measurement's source. Use **Older measurements** / **Newer measurements** to browse, or expand **Limit date range** (`Zeitraum eingrenzen`).

![Complete measurement dialog with source labels, Show hidden values and visible page controls](images/entity-history-measurements-de.png)

Choose **Add measurement** (`Messwert ergänzen`) for a missing measurement, or the pencil beside an existing measurement to correct it. Enter the state/value and its time in your browser's local time zone. Numbers accept a decimal point or comma. The optional Attributes section is for additional values or units stored in the snapshot; existing attributes are retained unless you change them.

For example, if the archive says **95 kg** but the measurement was actually **85 kg**, edit it to **85**. Its original **95** remains stored separately, and the entry is marked **Corrected**. Editing it again still retains the original snapshot. Restoring the original value, time and attributes removes the correction marker. A corrected hourly import remains identified as an aggregate (`Aggregierter Importwert`), rather than an individual weighing.

## Hide original values or delete manual values

For live, Recorder and long-term-statistics originals, the editor includes **Hidden** (`Ausgeblendet`). Hiding retains the original and any correction in the database, but excludes the point from cards and ordinary history queries **before filters, limits and pagination**. Reimporting the same timestamp does not make it visible again. Merely hiding a value does not label it as corrected.

![Original measurement editor with the Hidden checkbox](images/entity-history-original-editor-de.png)

Enable **Show hidden values** (`Ausgeblendete Werte anzeigen`) in the Measurements dialog to find them. Hidden rows have a visible marker. Edit the point and clear Hidden to show it again. This option is only available to administrators and is off by default.

For a **manually added** measurement, the editor offers a red **Delete measurement** action instead. A second confirmation identifies the value and time. Confirming permanently deletes that manual point and its corrections; correcting a manual point does not change its manual origin. Original HA measurements cannot be deleted through this action. Cancelling keeps the editor and data intact.

![Confirmation for deleting a manual measurement, showing the value and time](images/entity-history-delete-manual-de.png)

Archive edits and visibility changes appear on a card at its next refresh or reload. The card refreshes periodically; you do not need to change the live entity to refresh the display.

These actions change only this integration's archive. They do not change the HA entity's current state or its Recorder history. Repeated imports do not overwrite the correction. New manual measurements are marked separately and do not affect live-state deduplication. If a measurement already exists at the chosen time, edit it instead of adding another manual measurement at that same time.

## Use the separate history card

Choose **HA List Manager – Entity-Inventar** in the card picker and select an entity that is being archived. For example, after recording your own temperature sensor:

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

Frequently reporting entities can grow the database and backups. Start with the entities whose long history you need. Further refinement of this feature remains outstanding. Bar charts and trend overlays have been discussed but are not implemented in this preview.
