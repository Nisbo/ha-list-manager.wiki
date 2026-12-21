# Link Lists

**English** · [Deutsch](Link-Lists-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Backend Settings](Backend-Settings) · [Categories](Categories) · [Labels](Labels)

Available in **HA List Manager 1.2.0b3**. Use link lists to keep websites and Home Assistant destinations together, with a choice of categories, labels and display layouts.

## Create and display a list

1. As an administrator, open **HA List Manager → Lists → Link lists** and select **Create list**.
2. Enter a name, optionally choose an icon, and review the category, label, sidebar and availability-check settings.
3. Add entries directly in the list’s **Entries** tab or add the **HA List Manager · Link Lists** card to a dashboard and select the list by name. Both views use the same entries.

The **Lists** page has separate tabs for each list type. Use the **Link lists** tab for sidebar settings and certificate exceptions.

### Open link lists from the Home Assistant sidebar

In **Lists → Link lists → Link lists in the sidebar**, turn on **Show in the sidebar**. Choose an overview of all available lists or a specific list as the start page. With one available list, the sidebar opens it directly. With several, use the list selector or **All link lists** to switch.

Each list has its own **Show in Link lists** setting, on by default. Turning it off removes the list from the sidebar view and its start-list selector. The list is still available in administration and on dashboards. If a configured start list becomes unavailable, the sidebar falls back to the available lists.

## Choose a destination

| Destination | What happens when opened |
| --- | --- |
| **Web address** | Opens the HTTP or HTTPS address in a new tab. If you leave the title blank, the card tries to read the page title and falls back to the address when needed. |
| **Search link** | Asks for a search term, then opens the results page in a new tab. |
| **Dashboard** | Opens a dashboard or a particular view in the same tab. |
| **HA page or settings** | Opens an available Home Assistant page in the same tab. Examples include an individual Tools tab and **Dashboards · Open resources**. |
| **Device** | Opens the device page. |
| **Automation or script** | Choose **Run** or **Show**. New links default to **Run**, marked with ▶. Running an automation behaves like **Run actions** in HA and skips its conditions. |
| **Entity** | Opens the entity's Home Assistant detail dialog. |

For a specific subpage, choose **HA page or settings → Custom HA path (deep link)**. Use a path such as `/config/tools/template` or paste a full URL from the same Home Assistant address you are using. Query parameters and fragments are retained. The card checks whether the destination panel is available to the signed-in user, and Home Assistant applies its own permissions when the page opens. Automation and script actions are offered to administrators.

### Create a search link

Search the website for a sample word and copy the results-page URL, for example `https://www.google.com/search?q=example`. Choose **Search link**, paste that address into **Example URL**, select `example` in the address, then choose **Use as search field**. The preview shows where the search term goes. Optionally enter one suggestion per line. Suggestions appear in a dropdown below the search field when the link is opened.

## Work with entries

- Add a title, optional note, icon and icon color, one category and any applicable labels. Links with blank titles can use the website title when available.
- The three-dot menu or a long press opens entry actions. Web addresses and internal links show the full address below the menu title, with **Copy URL** and **Show QR code** actions. In the card, both the name and the address open the destination. Long addresses fit on one line, and the full address is available on hover.
- Pin a link to the top of its group. **Copy to new entry** in the editor carries over the fields, category and labels. Save to create the new entry. A duplicate destination in the same list is flagged as you enter it, and you can confirm **Save anyway**.
- Paste a web address into the card’s search field and choose **Add link** or press Enter to use it in the form. The optional **Show clipboard icon** setting adds a shortcut. Your browser may ask you to confirm Paste before it fills the address.

## Display, sort and filter

Choose **List**, **Tiles** or **Automatic** in the card editor. Automatic uses a list in narrow cards and tiles in wider cards. The editor also controls the heading and icon, address, notes, website icons, new-tab indicator, fullscreen, and optional in-card scrolling with a maximum height.

Use the filter button to filter by labels and change sorting or direction. **By domain / IP** sorts domain names alphabetically and IPv4/IPv6 addresses numerically, ignoring scheme, port and path. In manual mode use the drag handles to move links. The filter menu can hide the handles or the three-dot buttons. Long press still opens the menu. The toolbar can group by labels and expand or collapse all groups.

## Check availability

Administrators can start a manual HTTP check from the status dot, the link menu or the editor. **Check all links** asks for confirmation before checking the eligible entries in the list. Checks run from Home Assistant's network.

| List setting | Behavior |
| --- | --- |
| **Check by default** | Links using **List default (Yes)** can be checked. Individual links can opt out with **No**. |
| **Do not check by default** | Links using **List default (No)** are excluded. Individual links can opt in with **Yes**. |
| **Disable availability checks** | Hides the check actions and status dots for this list and blocks checks, including individual **Yes** overrides. Saved overrides apply again when checks are re-enabled. |

The dot shows success, failure, a pending check or a result that has expired. Hover for the result and timestamp. The card considers results current for **5 minutes** by default. Set **Check result valid for (minutes)** to **0** to keep showing the last result.

### Review a certificate warning

On a certificate warning for an HTTPS address, choose **Review certificate**. Compare its fingerprint and details with a trusted source, such as the device’s management interface or certificate export, before confirming. The exception applies to that certificate for the same host and port across link lists. To remove it, use **Lists → Link lists → Certificate exceptions**. When you open the link, your browser still applies its own certificate rules.

[Back to Home](Home)
