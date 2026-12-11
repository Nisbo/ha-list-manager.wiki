# Watchlist

**English** · [Deutsch](Watchlist-DE)

The Watchlist is available in **HA List Manager 1.1.0**. The dashboard card manages movies, collections and TV shows. TMDB supplies title information, cast and air dates. Streaming offers come from JustWatch via TMDB.

## Set up the card

1. As an administrator, open **HA List Manager → Watchlist → Settings**.
2. Enter and save a [TMDB read access token](https://www.themoviedb.org/settings/api). Read access is sufficient for searching.
3. Use the country configured in Home Assistant or select a streaming country on the same tab. This determines the provider catalog.
4. Edit your dashboard and add **HA List Manager · Watchlist** from the card picker. In the editor you can set the title, icon, color and the expand and fullscreen behavior. You can hide the title row in Panel view and fullscreen.

## Find titles and continue watching

![Watchlist with Continue watching, New episodes, and the series library](images/en/watchlist-dashboard.png)

- The search field finds saved titles. **Search online** searches TMDB. Open a preview and choose **Add to Watchlist**.
- Select the star on a poster to add a personal favorite. Open the filter menu to filter by genre, label or availability, or sort by **Recently added**. Administrators manage Watchlist labels under **Labels → Watchlist**.
- Mark movies, episodes, seasons or entire shows as watched. The card asks for confirmation before changing the watched status of a season or show. The administrator sets the default shared or personal progress mode and can allow a different mode for individual titles.
- **Continue watching** opens the episode list at your next episode based on which episodes you marked as watched.
- Choose **Add to Continue watching** from the three-dot menu for a show, season or episode. The card asks for confirmation before replacing a different position. The **X** on a Continue watching tile removes it after confirmation and keeps your watched history.
- If TMDB offers another **Episode order**, it appears in the show's menu. Changing the order preserves your watched episodes.

**New episodes** appears in the **Series** tab with an empty search and no active filters. It applies to ongoing shows with at least one episode marked watched in the current progress mode. It shows the next announced unwatched episode and may include the most recently aired episode if it is unwatched and the original air date was within the past seven days. Select an episode to open it in its season. Dates are original air dates from TMDB.

## Cast and streaming

![TV show details with synopsis, streaming offers, seasons and cast](images/en/watchlist-details.png)

The overview shows up to twelve cast members. **Show all** loads the cast supplied by TMDB and stores it locally for saved titles. Select a person to open their filmography, including titles outside your Watchlist. For TV shows you can open the credited appearances. Coverage depends on the series and episode credits recorded in TMDB.

Choose your providers under **My subscriptions**. Selected providers appear first in that list. Direct subscriptions and add-on channels, such as Paramount+ through Amazon, are separate entries. Free offers appear under **Where to watch?** without selecting a subscription. In the overview filters, you can select **Free** and **Free with ads** separately.

Under **Where to watch?**, matching subscriptions appear first. If the administrator turns on **Show household subscriptions**, matching subscriptions from other users appear in a separate group without usernames. This setting is off by default. Open **More providers** for additional subscription, rental and purchase offers. The card shows offers for the title in the selected country. To check individual episodes, follow the provider details link to the relevant offer.

## Updates

Under **HA List Manager → Watchlist → Updates**, an administrator can set the start time and intervals. By default, Home Assistant checks ongoing shows daily and ended shows and movies every seven days. The scheduled run starts at 03:00 in the Home Assistant time zone and checks due titles in sequence. **Update now** checks all saved titles and shows progress. The **Update log** lists changes and errors. TV show details show when title metadata was last updated. You can refresh streaming offers from **Where to watch?**.

## Open on TV

1. Under **Watchlist → Settings → Open on TV**, select a Home Assistant script and enter TV destinations such as `Living room` and `Bedroom`, one per line.
2. Under **Local sources**, you can add entries such as `Kodi`, `Emby` or `Blu-ray` the same way.
3. Open the three-dot menu for a movie, show or episode and select **Open on TV** when available. Choose the destination and provider or local source, then run the script.

A **Fixed TV destination** in the card editor preselects that destination each time. You can change it in the dialog. With the field empty, the card suggests the last available destination used in that browser. The script receives the title, TMDB ID and destination, plus the season, episode, IMDb ID and source details when available. Your script can open an app, start playback or perform actions such as making an announcement and dimming the lights.

### Add the demo script in the Home Assistant editor

1. Go to **Settings → Automations & scenes → Scripts → Create script → Create new script**.
2. Open the three-dot menu in the top right and select **Edit in YAML**. Replace the editor contents with the [demo script](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/watchlist-tv-notification.yaml). The block starts with `alias:`.
3. Save the script and select **HA List Manager · Watchlist TV Demo** in the Watchlist settings.

The demo displays the received values in a persistent Home Assistant notification. Home Assistant loads the script when you save it. The [TV Guide demo](TV-Guide#run-a-script-with-open-live) uses station and broadcast details.
