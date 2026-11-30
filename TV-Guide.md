# TV Guide

**English** · [Deutsch](TV-Guide-DE)

**Preview for HA List Manager 1.1.0 Beta 8.**

The TV Guide card shows listings for your selected stations on a timeline. You can search the loaded listings, save personal TV favorites, and run a Home Assistant script to tune to a station.

## Set up feeds and stations

1. As an administrator, open **HA List Manager → TV Guide**. Choose a country and an Open-EPG feed, then select **Add listings**.
2. For a different provider, open **Custom XMLTV source**. Enter a name and the direct URL of an XMLTV file. The URL can point to plain XML or a gzip-compressed file. The country is optional.
3. Select your stations and save the settings. You can use multiple feeds together. Clear **Show in TV Guide** to hide a feed and keep its station selection.
4. Add the **TV Guide** card to your dashboard.

The integration downloads visible feeds daily at about 20:30 in the Europe/Berlin time zone. Select **Refresh now** to download the listings immediately. The available dates depend on the source. An update replaces that source's stored listings. Past broadcasts are searchable while they are still present in the loaded listings.

## Use the card

- The grid opens at **Now**. Use the date controls to switch days and the zoom buttons to change the time scale. The card saves your text size in the browser. Use the Home Assistant **Panel** view for a full-width grid or the card's fullscreen button to fill the screen. The card editor also controls whether the title row is visible in Panel view and fullscreen.
- **Tonight** jumps to one hour before your prime time start. With the start field blank, it jumps to 19:00. A start time shows a dashed vertical marker. Adding an end time shows a bar above the marked period. Set the marker color in the card editor.
- Open a broadcast for its description and timing. The card also shows a preview image, production year, genres, and production countries when the feed provides them.
- Use the search icon in the toolbar to search all loaded listings or the icon next to a broadcast title to find other airings of that title. Select **Also search descriptions** to include descriptions. Results open at the current or next matching broadcast when available. **Earlier results** takes you to earlier airings. Use **Show in TV guide** to jump to a broadcast.
- With a [Watchlist TMDB token and streaming region](Watchlist#set-up-the-card) configured, open a broadcast and choose **Search TMDB**. You can search all titles, films or series. Select the matching result to see **Where to watch?** or add it to your Watchlist. The EPG production year can help rank results with the same title.

## TV favorites

Use the star in the programme details to save a favorite to your Home Assistant account. If the title contains a colon, you can save the part before it to match other episodes or save the full title.

- **Overview** shows the next broadcast for each favorite. Saved favorites stay listed when they have no upcoming broadcast.
- **Timeline** shows upcoming broadcasts individually, in chronological order. Each day has a heading. The current day reads **Today**. Use **More broadcasts** to load the next entries.

Select a programme title to open its details. The search icon finds other airings, the arrow jumps to the time grid, and the star removes the favorite after confirmation.

## Run a script with Open live

1. Open **Settings → Automations & scenes → Scripts → Create script → Create new script**.
2. Open the three-dot menu and choose **Edit in YAML**. Replace the editor contents with the [copy-ready TV Guide demo script](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/tv-guide-live-notification.yaml). Paste the full block starting with `alias:` and save it.
3. Select **HA List Manager · TV Guide Live Demo** under **HA List Manager → TV Guide → Open live**. Enter destination names such as `Living room` and `Bedroom`, one per line, and save.
4. Open a broadcast, choose **Open live**, select a destination, and select **Open channel**. You can set a default destination in the card editor.

The demo shows the received values in a persistent Home Assistant notification. In your own script, map the stations and destinations to your hardware or app.

Use the feed identifier together with the station identifier if you use multiple sources. Each source defines its own station identifiers.

| Script variables | Value |
| --- | --- |
| `action`, `player` | The `tune` action and the selected destination |
| `station_name`, `station_id` | Station display name and XMLTV identifier |
| `feed_name`, `feed_id` | Feed name and identifier |
| `title`, `subtitle`, `episode`, `description` | Programme title and available episode and description text |
| `start`, `end` | ISO 8601 broadcast times with a time zone offset |
| `is_live`, `airing_status` | Boolean for a live broadcast and the `past`, `live`, or `future` status |
| `year`, `genres`, `countries`, `image_url` | Available production and image data from the feed |

## Backups

The EPG settings, listings, and TV favorites are stored in Home Assistant's configuration storage. A Home Assistant backup that includes the configuration covers that storage. The [HA List Manager database backup](Backup-and-Restore) covers the integration's SQLite database.
