To reach the page from home or anywhere else, use [Tailscale](https://tailscale.com), a free private network between your own devices. Nothing is opened on your router, and only devices signed into your Tailscale account can reach the van.

| Option | Needs |
|---|---|
| Tailscale on the caravan router | A router that runs Tailscale, like a Teltonika RUTX50 or RUT241 |
| Through Home Assistant | Home Assistant in the van with the Tailscale add-on |
| Tailscale on the unit | An AtomS3R or a Freenove ESP32-S3 board |

Openarc Remote is an optional paid app that reaches the unit with no Tailscale account. It needs an AtomS3R or a Freenove board. You don't need it: the unit's web page is free and will stay free, on the van's Wi-Fi and over Tailscale. The app is on the [App Store](https://apps.apple.com/app/id6848922802) and [Google Play](https://play.google.com/store/apps/details?id=app.openarc.remote), and details are at [openarc.au](https://openarc.au).

The van needs internet (4G, 5G or Starlink), left on while it is stored.

## Tailscale on the unit

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-vpn.png" width="320" alt="The Remote access card"></p>

1. In the Tailscale admin console, open **Settings**, **Keys**, **Generate auth key**. Leave **Reusable** off.
2. Sign in as admin, open Settings, **Remote access (Tailscale)**, paste the key and tap **Save key**.
3. The card shows **Connected** and the unit's Tailscale address, like `100.101.102.103`. Approve the unit under **Machines** in the admin console if it asks.
4. On your phone, with the Tailscale app on, open `http://` and that address.

**Turn off** disconnects it without removing the key. In the admin console, use **Disable key expiry** on the unit so it doesn't drop off after a few months.

Never forward a port on the router to the unit instead: its page isn't encrypted. See [[Security]].

Full guide: [Check the van from anywhere](https://github.com/shanelord01/caravan-openarc-esphome/blob/caravan/docs/remote-access.md).
