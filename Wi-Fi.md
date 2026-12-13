The unit can remember up to three Wi-Fi networks, for example the van's router, a phone hotspot and your home Wi-Fi.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-redvision-esphome/images/set-wifi.png" width="320" alt="The Wi-Fi networks card"></p>

It joins the first network on the list that it can find, and moves down the list if one drops out. The network it was first set up with is always kept as the last choice. **Save and restart** saves the list. The unit is back in about a minute.

## Setup hotspot

If no saved network can be reached, the unit starts its own hotspot, **Caravan Atom Setup**, with no password, during the first hour after it starts. Join it from your phone, and a page opens to choose a network. If you miss the hour, unplug the unit for a few seconds.

Find the page at `http://caravan-atom.local`, or the unit's address from your router, like `http://192.168.2.124`. Always type `http://`.
