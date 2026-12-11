# TV Remote

**English** · [Deutsch](TV-Remote-DE)

**Requires HA List Manager 1.1.0 or later.**

Use TV Remote to switch stations directly from your Home Assistant dashboard. It shares TV destinations, stations, and station mappings with the [TV Guide](TV-Guide).

![TV Remote with station logos, power control, and extra buttons](images/en/tv-remote-overview.png)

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

## Power on when switching

Open **TV Guide → TV destinations**, edit a destination, and go to its power settings. **Power on when switching** controls what both TV Remote and TV Guide do when you request playback on a destination that is off.

- **No status check** (default) sends the command immediately.
- **Ask before turning on** shows that the destination is off. Choose **Turn on and continue** to start the device and continue with the requested action.
- **Turn on automatically** starts the device when needed and runs the requested action after the delay.

The check needs an entity that reliably reports the device’s power state. When an entity controls power, Home Assistant reads that entity unless you select a separate status entity. When two scripts control power, select a separate status entity for the check. The power-on rules apply when the state is `off` or `standby`. If the state is unknown, the card attempts the command as usual when the destination is available.

**Startup delay in seconds** defaults to 5 and can be set from 0 to 300 for each destination. Set a longer delay if your TV or receiver takes more time to be ready.

Home Assistant runs the countdown. After you confirm power-on or automatic startup begins, the pending action continues if you lock your phone or leave the card. **Cancel** stops the pending action and leaves a device that has already turned on powered on. Choosing another station for the same destination replaces the pending request without restarting the countdown. **Off** in TV Remote also cancels a waiting request for that destination.

## Appearance and last channel command

- The card editor controls the title, icon, icon color, destination name, and station text size. Station tiles show both logo and name by default. You can show either one on its own or add a light background to make dark logos easier to see.
- When collapsing is enabled, select the title to expand or collapse the card. The browser remembers its state.
- **Highlight last sent channel command** shows the last channel command sent to this destination across dashboards and devices. This includes channel commands sent using **Open live** in TV Guide for the same configured destination. Home Assistant saves these commands even when the highlight is off. An app-only launch leaves the highlight as it was. The highlight tracks the command independently of what is playing. You can also outline the station row for the same fixed destination in TV Guide. [Highlight the last selected channel in TV Guide](TV-Guide#highlight-the-last-selected-channel)
- **Use media artwork as card background** is off by default. When the media player provides an image, the card can use it as a subtle background.
