For an AtomS3R that already has Openarc on it.

You have 30 minutes from plugging it in to set the admin password. If you run out of time, unplug it, plug it back in and carry on.

## 1. Plug it in and scan the screen

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-setup-wifi.png" width="260" alt="The unit's screen: SET UP WI-FI, a QR code and the name Openarc Setup"></p>

Plug the unit into USB power within a few metres of your RedVision display.

Scan the QR code on its screen with your phone's camera and join **Openarc Setup**. There's no password.

No QR code? Unplug the unit for a few seconds and plug it back in.

## 2. Pick your van's Wi-Fi

A page opens on your phone. Choose your van's Wi-Fi and type its password. If no page opens, go to `http://192.168.4.1`.

## 3. Open the unit's page

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-open-page.png" width="260" alt="The unit's screen: OPEN THE PAGE, a QR code and the unit's address"></p>

1. Put your phone back on the van's Wi-Fi.
2. Press the unit's screen until it says **OPEN THE PAGE**.
3. Scan the code on your unit, not the example above. Or go to `http://openarc.local`.

If the code says **Openarc Setup**, the Wi-Fi password was wrong. Scan it and try again.

If the screen says **Not on Wi-Fi**, wait two minutes for the **Openarc Setup** code to come back.

## 4. Pair with RedVision

1. Close the RedVision app on every phone and tablet nearby.
2. On the RedVision display, open **Settings**, **Bluetooth**.
3. On your phone, tap **Next**, **Use this display**, then **Next** again.
4. Tap **Pair now** and type in the 6-digit code from the display. Then tap **Next**.
5. Tap **Read names now** if it's there. Pick your [[van template|Van templates]], or **No template**, and tap **Next**.
6. Choose how it connects:
   - **Always on** for a kiosk tablet, or for Home Assistant and dashboard data 24/7. The RedVision app can't connect while this is on.
   - **Connect when in use** if you still use the RedVision app sometimes. The unit connects whenever its page or Openarc Remote is open, and lets go about 2 minutes after you close them.
7. Tap **Next**.

[[Setup]] has a picture of each step.

## 5. Set your admin password

Choose a password and save the backup codes. You only see them once.

## The screen

Press the screen to change pages.

**Holding it for 10 seconds clears the passwords.**

| Battery | Charging |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-battery.png" width="220" alt="Battery page: 86%, 13.37 V, charging at 10.4 A"> | <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-charging.png" width="220" alt="Charging page: solar 260 W, car and mains off"> |
| **Tanks** | **Connections** |
| <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-tanks.png" width="220" alt="Tanks page: three water tanks and grey water"> | <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-connections.png" width="220" alt="Connections page: display, Wi-Fi, VPN and Home Assistant"> |

Brightness, night mode and the rest are on the [[Screen]] page.

## Away from the van

Use [[Tailscale|Remote access]]. Openarc Remote is an optional paid app that reaches the unit with no Tailscale account. You don't need it: the unit's web page is free and will stay free, on the van's Wi-Fi and over Tailscale. The app is on the [App Store](https://apps.apple.com/app/id6848922802) and [Google Play](https://play.google.com/store/apps/details?id=app.openarc.remote), and details are at [openarc.au](https://openarc.au).

> The Openarc firmware is a community project, and Openarc Remote is an independent app. Neither is made, supported or endorsed by REDARC or Zone RV. Use them at your own risk.
