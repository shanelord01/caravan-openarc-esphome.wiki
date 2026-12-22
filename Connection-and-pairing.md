The display can only talk to one Bluetooth device at a time: this unit or the RedVision phone app.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-connection.png" width="320" alt="The Bluetooth settings"></p>

**Connect to the display** in Settings, **Display**, **Bluetooth**:

- **Always on:** for a kiosk tablet, or Home Assistant and dashboard data 24/7. The RedVision app can't connect while this is on.
- **Connect when in use:** for people who still use the RedVision app sometimes. Connects whenever the page or Openarc Remote is open, and lets go about 2 minutes after you close them. Also checks for a few seconds every few minutes to update Home Assistant, unless the RedVision app has the display.
- **Off (phone app):** leaves the display to the phone app.

**Connect now** connects straight away.

## Pairing

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-pair.png" width="320" alt="The Pair with the display card"></p>

Pairing is needed once. On the display, open **Settings**, **Bluetooth**. Tap **Pair now** on the page, then type the 6-digit code the display shows. It sends by itself on the sixth digit. The card shows the display seen nearby and the paired display's address.
