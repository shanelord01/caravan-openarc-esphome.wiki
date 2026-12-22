How to set up an AtomS3R that already has Openarc on it. It has a screen, so you scan a QR code to get started. Setup takes about five minutes.

You have **30 minutes** from plugging the unit in to choose your admin password. If you run out of time, unplug the unit, plug it back in and carry on. It keeps the Wi-Fi you chose.

## 1. Plug it in and scan the screen

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-setup-wifi.png" width="260" alt="The unit's screen: SET UP WI-FI, a QR code and the name Openarc Setup"></p>

Plug the unit into USB power within a few metres of your RedVision display, with as little metal between them as you can.

When the screen shows **SET UP WI-FI**, scan the QR code with your phone's camera and join **Openarc Setup**. There's no password. If your camera doesn't pick it up, choose **Openarc Setup** in your phone's Wi-Fi settings.

The code shows for the first hour. If it goes before you've joined, unplug the unit for a few seconds and plug it back in.

## 2. Pick your van's Wi-Fi

A page opens on your phone. Choose your van's Wi-Fi and type its password. If no page opens, go to `http://192.168.4.1`.

The unit joins your van's Wi-Fi and **Openarc Setup** goes away. **If the password was wrong,** press the screen until it says **OPEN THE PAGE**. It shows the **Openarc Setup** code again. Scan it and try again. If you've unplugged the unit since, leave it on for two minutes first. The screen says to restart it until then, but you don't need to.

## 3. Open the unit's page

The screen changes to the battery page, with dashes until you pair with RedVision. It may also go dark. Both are normal.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-open-page.png" width="260" alt="The unit's screen: OPEN THE PAGE, a QR code and the unit's address"></p>

Put your phone back on the van's Wi-Fi. Press the unit's screen until it says **OPEN THE PAGE**, then scan the code on your unit. The one in this picture is only an example.

You can also type `http://openarc.local`. Include the `http://`, because `https://` won't open. Some Android phones don't open `.local` names, so use the QR code on those.

## 4. Pair with RedVision

1. On the RedVision display, open **Settings**, **Bluetooth**.
2. Close the RedVision app on every phone and tablet nearby. The display talks to one device at a time.
3. On your phone, tap **Use this display** when the page finds it, then **Next**.
4. Tap **Pair now**. A 6-digit code appears on the display. Type it into the page. It sends on the sixth digit.
5. Follow the next steps to read your switches, pick a [[van template|Van templates]] and choose how the unit connects. **Check periodically** suits most people.

[[Setup]] has a picture of each step.

## 5. Set your admin password

Choose an admin password and save the backup codes. You only see them once, and they get you back in if you forget the password. See [[Access and kiosks]].

Then add the page to your phone's home screen so it opens like an app.

## What the screen shows

Press the screen to go to the next page. If it's dark, the first press only wakes it. These pictures use the readings from the [demo caravan](https://shanelord01.github.io/caravan-openarc-esphome/demo/).

| Battery | Charging |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-battery.png" width="220" alt="Battery page: 86%, 13.37 V, charging at 10.4 A"> | <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-charging.png" width="220" alt="Charging page: solar 260 W, car and mains off"> |
| **Tanks** | **Connections** |
| <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-tanks.png" width="220" alt="Tanks page: three water tanks and grey water"> | <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/s3r-connections.png" width="220" alt="Connections page: display, Wi-Fi, VPN and Home Assistant"> |

Hold the screen for 1 to 3 seconds to go back to the battery page. On the aircon page, if you've turned that on, it switches the aircon on or off instead. **Don't hold it for 10 seconds unless you want to clear the passwords.** It counts down first, so you can let go.

[[Screen]] covers brightness, night mode and choosing which pages show.

## Away from the van

The page is free to use, on the van's Wi-Fi or from anywhere with Tailscale. The AtomS3R can run Tailscale by itself. See [[Remote access]].

Openarc Remote, a paid phone app, is coming soon.

> This is a community project. It is not made, supported or endorsed by REDARC or Zone RV. Use it at your own risk.
