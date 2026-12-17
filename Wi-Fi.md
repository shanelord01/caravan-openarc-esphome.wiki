The unit can remember up to three Wi-Fi networks, for example the van's router, a phone hotspot and your home Wi-Fi.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-wifi.png" width="320" alt="The Wi-Fi networks card"></p>

It joins the first network on the list that it can find, and moves down the list if one drops out. The network it was first set up with is always kept as the last choice. **Save and restart** saves the list. The unit is back in about a minute.

## Setup hotspot

If no saved network can be reached, the unit starts its own hotspot, **Openarc Setup**, with no password. On a new unit, join it from your phone and a page opens to choose a network. A new unit runs it for the first hour after it starts: if you miss it, unplug the unit for a few seconds.

Once the unit has joined a network, the hotspot comes back whenever none of its networks can be reached. Once an admin password is set, anyone who joins gets the sign-in page, and changing the Wi-Fi there needs the admin password.

Find the page at `http://openarc.local`, or the unit's address from your router, like `http://192.168.2.124`. Always type `http://`.

## It won't join a new network

The hotspot only opens when none of the saved networks can be reached. If one still can, the unit stays on it. This happens when the van is parked in range of a network it already knows, such as your home Wi-Fi. Holding the unit's button clears the page's passwords, not the Wi-Fi.

If the unit is still on a network you can reach, open the page and add the new network in Settings, **Network and remote access**, **Wi-Fi networks**.

Otherwise, set it over USB:

1. Plug the unit into a computer with a USB data cable.
2. In Chrome or Edge on that computer, go to `https://web.esphome.io`. Safari and Firefox can't reach USB devices.
3. Click **Connect** and pick the unit's port.
4. Choose **Configure Wi-Fi**, pick the network and type its password.

The unit joins it straight away. After a restart it prefers networks saved on the page, so remove the old one there if it's still in range.
