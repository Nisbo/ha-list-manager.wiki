# Entity History — Development Preview

[Home](Home) · [Backend Settings](Backend-Settings) · [Backup and Restore](Backup-and-Restore)

**This feature is still in development.** It already has a backend archive and its own dashboard card, but is not presented as a finished long-term statistics product. It is separate from product inventory and the panel's current-count Statistics page.

## Record selected entities

Open **Entity inventory** (`Entity-Inventar`) in the backend. Select an existing Home Assistant entity and choose **Record** (`Protokollieren`) when you intend to start archiving it.

![Entity history setup section showing entity selection, date range and Recorder versus long-term-statistics import choices](images/entity-history-setup-de.png)

*The setup section is shown in full. Existing archive rows are below it; no tracking or import was started for this screenshot.*

The archive stores state, attributes and HA timestamps in the integration's own database. It can continue retaining selected values independently of Recorder retention. Identical restart reports do not create another identical data point.

Each tracked row shows its data-point count, detected value type and recorded period. **Pause** stops new recording while retaining the archive; **Resume** continues. **Delete archive** requires confirmation and deletes this integration's stored archive, not the HA entity or its Recorder history.

## Fill earlier history

The import section controls the **Fill** (`Auffüllen`) action on an entity row:

| Option | Meaning |
| --- | --- |
| From / Through inclusive | Optional date range. Empty fields use the history still available in HA. |
| Recorder states and attributes | Imports available historical state records. |
| Add long-term statistics | Supplements available data with aggregated hourly statistics. |

Select at least one source, then Fill for the intended entity. Imports avoid duplicating stored timestamps; actual available Recorder values can replace synthetic hourly samples. The displayed result reports imported/already stored/unchanged values and any import limit. Each source read is currently capped at 200,000 records; narrow the date range if the limit is reached.

Hourly statistics are **aggregates**, using mean where available, otherwise state or sum. They cannot reconstruct the original individual measurements or all original attributes. Data already purged from Recorder cannot be recreated merely by selecting a larger date range.

## Use the separate history card

Choose **HA List Manager – Entity-Inventar** in the card picker and select an entity that is being archived. For example, after recording your own temperature sensor:

```yaml
type: custom:ha-list-manager-history-card
entity: sensor.your_temperature
view: list
values_to_show: 20
```

Replace the placeholder with your own tracked entity. This configuration displays existing archive data; it does not start recording by itself.

| Card options | Purpose |
| --- | --- |
| Main entity and up to four additional entities | Display up to five series. Each can have a custom series name, icon and color. |
| Attribute per series | Use a numeric attribute instead of state; nested paths such as `battery.level` are supported. |
| Minimum/maximum values | Inclusive numeric bounds applied before selecting the latest matching records. They affect the query, not just the axis. |
| Latest values | Up to 20,000 matching records per series. When set, this takes precedence over Hours to show. |
| Hours to show | Time window when no fixed latest-value count is set; the query still has a record cap. |
| Chart / chronological list and toggle | Initial view and optional view switch. |
| Header value | Choose one of the configured entities or hide it. |
| Value/axis decimals | Formatting limits, with independent optional fixed trailing decimals. |
| Rows before scrolling | Gives longer chronological lists their own scroll area. |
| Collapsible / initially collapsed | Card behavior; a previously remembered browser state can override the initial setting. |

Numeric chart data, text/boolean states and attributes need appropriate display choices. Check truncated/error indications when a query reaches its limit or a series is unavailable. Card filters do not delete stored samples.

Archiving frequently changing entities can grow the database and backup files. Start with the values whose long history you need, and include the archive in your normal [backup routine](Backup-and-Restore). Further refinement of this feature remains outstanding.
