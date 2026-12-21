# TV Guide

**English** · [Deutsch](TV-Guide-DE)

**Requires HA List Manager 1.1.0 or later.**

The TV Guide card shows listings for your selected stations on a timeline. You can search the loaded listings, save personal TV favorites, and tune to a station with **Open live** on a configured [TV destination](#set-up-tv-destinations). Use the [TV Remote](TV-Remote) to switch stations directly from the dashboard.

## Set up feeds and stations

1. As an administrator, open **HA List Manager → TV Guide → Sources**. Choose a country and an Open-EPG feed, then select **Add listings**.
2. For a different provider, open **Add custom XMLTV source**. Enter a name and the direct URL of an XMLTV file. The URL can point to plain XML or a gzip-compressed file. The country is optional.
3. Select your stations and save the settings. You can use multiple feeds together. Clear **Show in TV Guide** to hide a feed and keep its station selection.
4. Add the **TV Guide** card to your dashboard.

Use **Daily refresh time** to schedule downloads for all visible feeds. The default is 20:30 in the time zone configured in Home Assistant’s system settings. You can view, copy, or change a saved custom feed URL under **Edit custom source**. Select **Refresh now** to download the listings immediately. The available dates depend on the source. An update replaces that source's stored listings. Past broadcasts are searchable while they are still present in the loaded listings.

The administration panel confirms your station selection as soon as it is saved. Home Assistant loads listings for newly selected stations in the background and keeps the existing listings for stations that stay selected. Deselecting stations takes effect without a new download. You can leave the page while loading continues. If you stay on the page, the message changes once the update finishes.

### Choose a channel name format

Since **1.2.0b3**, open a source under **TV Guide → Sources** and choose **Display name** above the channel grid. The formats follow the order of the XMLTV source’s display names. For example, a feed can list `DE • ZDF`, `ZDF` and `DE - ZDF` in that order. The grid previews the selected format with the channel logos. If a channel has no name in that position, it uses **Format 1**. The chosen name appears in the TV Guide and TV Remote. Channel selection and existing assignments are kept.

## Detect stations while switching channels

Expand the feed under **TV Guide → Sources**, select **Detect stations**, and choose the media player you are watching.

1. Switch channels using your usual remote. While the dialog is open, it refreshes the matches whenever the player reports a change.
2. Check or uncheck the stations you want. The list includes stations you have yet to select and can show several matches, such as simulcasts or SD and HD versions.
3. Close the dialog to stop detection. Your changes remain in the station selection. Select **Save settings** to apply them.

Detection compares the reported programme title with listings airing now in the selected feed. The media player needs to report a title. Each match shows the broadcast times from that feed. Simulcasts and time-shifted playback can make the exact station ambiguous.

## Set the station order

**TV Guide → Station order** shows your selected stations from all visible feeds in one list. Drag a station by its handle on desktop or mobile, use the up and down buttons, or enter its new position. To reorder with the keyboard, focus the handle and press ↑ or ↓. Each change saves automatically and applies to TV Guide and TV Remote.

## Use the card

![TV Guide with current broadcasts and highlighted favorites](images/en/tv-guide-overview.png)

- The grid opens at **Now**. Use the date controls to switch days and the zoom buttons to change the time scale. The card saves your text size and collapsed state in the browser. Use the Home Assistant **Panel** view for a full-width grid or the card's fullscreen button to fill the screen. The card editor also controls whether the title row is visible in Panel view and fullscreen.
- **Tonight** jumps to one hour before your prime time start. With the start field blank, it jumps to 19:00. A start time shows a dashed vertical marker. Adding an end time shows a bar above the marked period. Set the marker color in the card editor.
- Open a broadcast for its description and timing. The card also shows a preview image, production year, genres, and production countries when the feed provides them.
- Use the search icon in the toolbar to search all loaded listings or the icon next to a broadcast title to find other airings of that title. Select **Also search descriptions** to include descriptions. Results open at the current or next matching broadcast when available. **Earlier results** takes you to earlier airings. Use **Show in TV guide** to jump to a broadcast.
- With a [Watchlist TMDB token and streaming region](Watchlist#set-up-the-card) configured, open a broadcast and choose **Search TMDB**. You can search all titles, films or series. Select the matching result to see **Where to watch?** or add it to your Watchlist. The EPG production year can help rank results with the same title.

## Highlight the last selected channel

Set **Destination selection** to **Fixed destination**, choose a destination configured under **TV destinations**, and turn on **Highlight last selected channel** in the card editor. The outline follows the last channel command sent from TV Guide or TV Remote to that destination. Home Assistant remembers it across dashboard reloads. Changing channels with a physical remote is outside this highlight.

The option is off by default. **Outline color for the last selected channel** defaults to a muted green. Both controls are visible in the card editor. The outline applies only to a configured fixed TV destination.

## TV favorites

Use the star in the programme details to save a favorite to your Home Assistant account. If the title contains a colon, you can save the part before it to match other episodes or save the full title.

- **Overview** shows the current or next broadcast for each favorite. Saved favorites stay listed when they have no upcoming broadcast.
- **Timeline** shows current and upcoming broadcasts individually, in chronological order. Each day has a heading. The current day reads **Today**. Use **More broadcasts** to load the next entries.

Select a programme title to open its details. The search icon finds other airings, the arrow jumps to the time grid, and the star removes the favorite after confirmation.

Favorited broadcasts have a yellow star next to the title in the grid and search results. **Highlight favorites in the programme grid** is on by default in the card editor. You can change the border and background tint. A favorite airing now keeps the **Now** background.

## Set up TV destinations

Open **TV Guide → TV destinations → New TV destination**. Give each destination a name and a Home Assistant entity. It can also use a station mapping list. To make changes later, open the destination’s edit page using the pencil button in the overview.

- **Send URL to media player** calls `media_player.play_media`. Place `{sender}` in the path, query, or fragment of an HTTP or HTTPS URL. For example, with MagentaTV the pattern `https://www.magenta.tv/streamen-tv/{sender}` and the value `rtl` produce `https://www.magenta.tv/streamen-tv/rtl`. Direct tuning depends on the player and app.
- **Script** runs the selected script entity and passes the variables listed below. The mapped value is available as `station_value`.
- For a media player, **App or source without mapping (optional)** can be set to a source such as `MagentaTV`. When a station has no mapping, **Open live** can open the app. TV Remote shows only stations with mapped values for that destination.

Each destination can have its own [power controls and extra buttons](TV-Remote#power-and-extra-buttons) and [power-on behaviour](TV-Remote#power-on-when-switching). The power-on settings apply to both TV Guide and TV Remote.

## Destination selection and programme details

In the card editor, **Destination selection** controls what happens when you choose **Open live**.

- **Preselected destination** (default) opens the destination dialog. You can change the selected **TV destination** there. With no destination configured on the card, the dialog preselects the most recently used destination or the only available destination.
- **Fixed destination** sends the command directly to the configured **TV destination**. If it is unavailable, the card shows an error for that destination.

The picker includes devices and scripts set up under **TV destinations**, along with existing destinations from the **Script** tab. If two destinations share a name, the one set up under **TV destinations** takes precedence, even when it is unavailable.

Under **Close programme details**, choose when **Open live** closes the programme window.

| Setting | Behaviour |
| --- | --- |
| **Never** (default) | Keep the programme details open. |
| **Only after a channel command** | Close after Home Assistant successfully sends a direct channel command. |
| **After a successful command** | Also close after an app launch or script call. |

A script call counts as its own command for this setting, even if the script switches channels internally. The programme details stay open after an error. A red message shows the destination and the reason when available. Check the Home Assistant log for details of failed actions. A channel or app confirmation reports that Home Assistant completed the request. Actual playback depends on the player.

Home Assistant handles the startup countdown after you confirm or automatic startup begins. The request continues if you lock your phone or close the programme details. An open details window shows any playback error. Once the window is closed, you can find failed playback actions in the Home Assistant log. [Set the startup delay and learn how to cancel](TV-Remote#power-on-when-switching).

## Create and test station mappings

1. Open **TV Guide → Station mappings** and create a list. Name it for the app or device, such as **MagentaTV** or **Satellite receiver**.
2. Enter the value your app or device expects next to each EPG station. Multiple destinations can share a list. Save it and select it for each destination that should use it.
3. Select a **Test destination** above the table, or select **Test** on a row and choose a destination in the dialog. The test sends the value currently entered in that row to the device or script. You can try a value before saving the list.

The table picks up the stations you select under **Sources**. Stations with the same name across feeds normally share one row and value, with the feed names listed below the station. To assign different values by feed, use the text format `source | station=value`. Stored values stay visible when a station is deselected and the entry is marked as inactive or missing. To remove an assignment, clear the value and save the list. Empty value fields for selected stations have a subtle red border.

Use **Show as text** to copy and share mappings. Paste shared text into that section, select **Apply to table**, review the rows, and save. For example, for MagentaTV:

```text
Das Erste=das-erste
RTLZWEI=rtl2
Kabel Eins=kabel-1
ZDFneo=zdf-neo
MTV=mtv-hd
```

## Run a script with Open live

1. Open **Settings → Automations & scenes → Scripts → Create script → Create new script**.
2. Open the three-dot menu and choose **Edit in YAML**. Replace the editor contents with the [copy-ready TV Guide demo script](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/tv-guide-live-notification.yaml). Paste the full block starting with `alias:` and save it.
3. Under **TV Guide → TV destinations**, create a destination with **Script** as its playback method and select **HA List Manager · TV Guide Live Demo**. If you already use a shared script with one destination name per line, you can still manage it under the **Script** tab.
4. Open a broadcast, choose **Open live**, select a destination, and select **Open channel**. A **fixed destination** skips the picker. See [Destination selection and programme details](#destination-selection-and-programme-details).

The demo shows the received values in a persistent Home Assistant notification. Your script can use the station and destination to switch channels, open an app, or run other actions. Link a mapping list to the destination to pass channel numbers or app-specific values to the script.

Use the feed identifier together with the station identifier if you use multiple sources. Each source defines its own station identifiers.

| Script variables | Value |
| --- | --- |
| `action`, `player` | The `tune` action and the selected destination |
| `station_name`, `station_id` | Station display name and XMLTV identifier |
| `feed_name`, `feed_id` | Feed name and identifier |
| `station_value` | Mapped value for a script destination. Empty when a destination has no matching value. The shared script configuration omits this field. |
| `test` | `true` when testing from the mapping table. This call carries no broadcast details. |
| `title`, `subtitle`, `episode`, `description` | Programme title and available episode and description text |
| `start`, `end` | ISO 8601 broadcast times with a time zone offset |
| `is_live`, `airing_status` | Boolean for a live broadcast and the `past`, `live`, or `future` status |
| `year`, `genres`, `countries`, `image_url` | Available production and image data from the feed |

## Backups

The EPG settings, listings, TV favorites, destinations, and station mappings are stored in Home Assistant's configuration storage. A Home Assistant backup that includes the configuration covers that storage. The [HA List Manager database backup](Backup-and-Restore) covers the integration's SQLite database.
