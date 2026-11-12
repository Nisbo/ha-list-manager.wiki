# Entity History Card

**English** · [Deutsch](Entity-History-Card-DE)

[Home](Home) · [Entity History Backend](Entity-History) · [Backend Settings](Backend-Settings)

Display the entity archive as a chart or chronological list, with up to **five entities** on one card. Recording, importing and editing values happen in the [Entity History backend](Entity-History); the card reads those saved values.

Screenshots show the native English HA editor and neutral temperature examples. Complete scrollable editor sections are shown as continuous images without repeated content.

## Add the card

1. As an administrator, start recording the desired entity under **Entity inventory** in the backend.
2. Edit your dashboard, open the card picker, search for **HA List Manager** and choose **HA List Manager – Entity inventory**.
3. Select the tracked entity. Configure the sections below, then save the card.

Selecting an entity here does not activate recording or import its Recorder history. An empty archive must be filled or receive new reports before values can be shown.

Archive management requires administrator access. Reading saved values respects HA’s normal read permissions for the selected entity; hidden originals remain excluded from ordinary card queries.

![Complete history card with a connected series, a points-only series, a reference line and the expanded legend](images/en/history-chart.png)

*Room temperature connects its points; Outdoor temperature shows only markers. Comfort temperature is a reference line at 22 °C. The documentation archive includes manually added examples (diamonds) and live reports (filled circles).*

## Entities and connecting points

Select the main **Entity** first. Expand **1st entity – primary series** for its display options. The four optional entity sections have the same options plus their own entity selector.

![Complete primary-series editor with name, attribute, icon, color and Connect measurement points](images/en/history-series-editor.png)

| Option | Behavior |
| --- | --- |
| Series name | Custom name in the legend and list; otherwise uses the HA name. |
| Attribute | Uses a numeric snapshot attribute instead of state. Nested paths such as `battery.level` are supported. Leave empty for the entity state. |
| Icon / icon color | Display icon and series color. These do not change the HA entity itself. |
| Connect measurement points | **On by default for each entity.** Turn it off to show only that series' point markers. Other series retain their own setting. |

The connection switch works for numeric and categorical charts. It changes neither the saved measurements nor the chronological list. Aggregated import values use the same solid connection style as other points; their hollow markers identify their source.

## Reference lines

The **Reference lines** section is **above Filter** in the visual HA editor. Add up to **ten** horizontal guides, each with a numeric value, optional label and color.

![Complete Reference lines section with value, label, color, remove/add controls and Filter immediately below](images/en/history-reference-editor.png)

A reference at **22** draws a guide at 22; it does not exclude measurements above or below it. Reference lines can extend the shared numeric axis so the guide remains visible. Their labels and values appear in the legend. They do not appear on text/boolean timelines.

```yaml
reference_lines:
  - value: 22
    label: Comfort temperature
    color: [67, 160, 71]
```

Use the separate numeric **Filter** fields when you intend to exclude values.

## Filters, time and record limits

| Section / option | Behavior |
| --- | --- |
| Filter: minimum / maximum | Inclusive numeric bounds for all series, applied in the backend **before** selecting the latest matching records. Empty means no bound. |
| Time and count: latest values | Optional count from **1 to 20,000 per series**. When specified, this takes precedence over Hours to show. |
| Time and count: hours | Used when no fixed latest-value count is specified; default **168 hours** (seven days). |

For example, `min_value: 1` and `values_to_show: 30` select the latest 30 matching values for each entity, rather than fetching 30 records and then discarding zeros. Hidden originals are already excluded by the backend.

Deliberately choosing a time window, count or filter does **not** produce an incomplete-data warning merely because other archived values exist. A compact warning is reserved for technical query limits that may prevent the requested selection from being complete. Narrow the selection if it appears. Card filters never delete archive data.

Error and technical-limit banners have an **X on the right**. It hides that message without deleting archived measurements, changing the filter or lifting the query limit. New failures/status changes can show a message again. See [Dismiss a message](Concepts#dismiss-a-message).

## Chart and chronological list

**Chart** is the initial view by default. **List** displays values newest first, grouped by day, with the series name, timestamp and source/correction information. With the view switch enabled, you can change between them on the card.

![Complete chronological list view with neutral temperature series, measurement times and source information](images/en/history-list.jpg)

Numeric series share one axis. Use comparable units: the card does not convert °C into °F or temperature and humidity into a common scale. A numeric attribute has no automatically inferred unit.

A single nonnumeric entity uses a categorical step chart for up to eight distinct states. With more categories, the chart area falls back to a compact list of the latest 30 values. Multiple series containing nonnumeric values show a chart notice instead. Use the chronological List view to read all selected series and their values.

## Point symbols and the information button

In chart view, the legend explains only the source types present in the **currently loaded selection**:

| Symbol | Meaning |
| --- | --- |
| Filled circle | An individual live or Recorder measurement. |
| Hollow circle | **Aggregated import value** from HA long-term statistics. A correction to an aggregate retains this marker. |
| Diamond | A manually added or corrected individual measurement. |
| Dotted horizontal guide | A configured reference line. |

When aggregated values are present, an **ⓘ button sits immediately after “Aggregated import value”**. Clicking it opens the explanation below the legend; initially it is hidden. There is no extra visible question or long explanation beside the icon.

The explanation describes hourly HA statistics: a mean, state or sum rather than an original individual measurement. No aggregate marker or information button appears when the selected data contains only individual measurements.

Two newly reported equal temperatures still count as two measurements. Importing older hourly statistics cannot reconstruct the separate original measurements. See [recording and imports](Entity-History).

## Legend and card collapse

Reference-line labels, point-symbol explanations and series values belong to one **Legend**. Under **Appearance**, configure:

| Option | Default |
| --- | --- |
| Legend collapsible | On |
| Legend initially collapsed | On |

![Complete card with its legend collapsed](images/en/history-legend-collapsed.png)

Each card remembers the chosen legend state **in that browser**. The initial default applies only when there is no remembered state. Changing that default does not override an existing browser choice. Disabling collapse keeps the legend visible.

Under **Card behavior**, the whole card is collapsible by default and initially expanded. Its browser memory is independent of the legend. The entity icon opens the larger view.

## Appearance options

| Option | Default / effect |
| --- | --- |
| View | Chart; List is also available. |
| Show view switch | On. |
| Header value | Main entity; choose another configured entity or hide it. |
| Value decimals | Leave empty to use the entity's enabled HA display precision; otherwise the fallback is up to **2** decimal places. An explicit value overrides that default for the header, legend and list. |
| Fixed value decimals | Off; enable to retain trailing zeros. |
| Axis decimals | Up to **2** decimal places, independent of value formatting. |
| Fixed axis decimals | Off. |
| List rows before scrolling | **8**; configurable from 3 to 100. Longer lists get an internal scroll area. |

Decimal settings affect formatting, not saved values. Choose up to six decimal places where needed. For example, the backend's enabled HA precision might supply **2** decimal places; explicitly setting the card to **1** shows **21.3**, while **3** shows **21.350** with fixed value decimals enabled. Clear the card's decimal field to use the backend preference again.

HA precision is resolved separately for each entity's state. Attribute-based series use the card's explicit value decimals, or the two-place fallback; they do not inherit the state sensor's precision. Axis decimals remain independent. See [Display precision](Entity-History#display-precision).

## YAML examples

The visual editor covers these settings. YAML is optional. Replace the entity IDs below with entities you have already enabled in the backend.

### One entity as a chronological list

```yaml
type: custom:ha-list-manager-history-card
title: Room temperature
entity: sensor.room_temperature
view: list
values_to_show: 20
list_rows_before_scroll: 8
```

### Two entities with different connection settings

```yaml
type: custom:ha-list-manager-history-card
title: Temperature history
entity: input_number.room_temperature
series_name: Room temperature
icon: mdi:thermometer
icon_color: [3, 169, 244]
connect_points: true
entity_2: input_number.outdoor_temperature
series_name_2: Outdoor temperature
icon_2: mdi:thermometer
icon_color_2: [255, 152, 0]
connect_points_2: false
values_to_show: 30
view: chart
legend_collapsible: true
legend_initially_collapsed: true
reference_lines:
  - value: 22
    label: Comfort temperature
    color: [67, 160, 71]
```

The main series uses unsuffixed settings such as `connect_points`. Additional series use `_2` through `_5`, for example `attribute_2`, `series_name_2` and `connect_points_2`.

## Refresh and current limitations

The card refreshes periodically, approximately every **60 seconds**, and responds to source updates. After correcting or hiding values in the backend, wait for refresh or reload the card. Pausing recording does not remove existing archived values.

Fixed-count and time-window queries have safety caps; the card cannot display an unlimited archive at once. Missing/unavailable series and query errors are identified. Bar charts and trend overlays are not supported.

**Next:** [Manage and import archived measurements](Entity-History) or [include the archive in a backup](Backup-and-Restore).
