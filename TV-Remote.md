# TV Remote

**English** · [Deutsch](TV-Remote-DE)

**Requires HA List Manager 1.1.0b9 or later.**

Use TV Remote to switch stations directly from your Home Assistant dashboard. It shares TV destinations, stations, and station mappings with the [TV Guide](TV-Guide).

## Set up the card

1. In the admin panel, select your stations under **TV Guide → Sources**. Under **Station mappings**, create a list with the values your app or device expects.
2. Under **TV destinations**, create a destination for a media player or script and link the list. Use **Test** in the mapping table to try a value. [Set up TV destinations and station mappings](TV-Guide#set-up-tv-destinations)
3. Add the **TV Remote** card to your dashboard. It works in a regular dashboard section or a Panel view.
4. In the card editor, choose a **Fixed destination** for a remote dedicated to one device, or a **Preselected destination** to start with one device and switch to others on the card.

TV Remote shows selected stations with a mapped value for the current destination. It follows the order set under **TV Guide → Station order**. Tap a station tile to send the channel command.

## Power and extra buttons

Open the destination in the admin panel under **TV destinations**.

- For **Power**, choose a controllable entity such as a switch, a media player, or an input boolean helper. You can also choose separate scripts for turning the device on and off. An optional state entity tells the card which button to show. When the state is unknown, the card shows both **On** and **Off**.
- With **Extra buttons**, you can toggle a light, switch, or fan, run a script, or open, close, or stop a cover such as a projector screen. The editor has an icon picker. Choose an icon to leave the name blank. Extra button changes save immediately. Removing a button asks for confirmation.
- In the card editor, place the power buttons in the header or at the top left of the card body. Put the extra buttons on the left or right, above or below the station tiles. At the top, they share a row with any power buttons in the card body.

## Appearance and last channel command

- The card editor controls the title, icon, icon color, destination name, and station text size. Station tiles show both logo and name by default. You can show either one on its own or add a light background to make dark logos easier to see.
- When collapsing is enabled, select the title to expand or collapse the card. The browser remembers its state.
- **Highlight last sent channel command** shows which station button was last used for this destination across dashboards and devices. Home Assistant saves the last command sent from TV Remote even when the highlight is off. The card does not read the station currently playing on the device.
- **Use media artwork as card background** is off by default. When the media player provides an image, the card can use it as a subtle background.
