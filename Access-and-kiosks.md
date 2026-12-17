The page has three kinds of access: admin, family and friends, and kiosk tablets. Admins set them up in Settings, on the **Who can use this page** and **Admin** cards.

| Who | What they can do |
|---|---|
| Admin | Everything: Wi-Fi, connection, pairing, switches, remote access, updates, passwords and kiosks |
| Family and friends | See the page, switch things, dim lights, use the air conditioner, and change the colours and light or dark |
| Kiosk | A tablet that stays on in the van as a control panel: the same as family and friends, and always signed in |

## Who can use this page

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-who.png" width="320" alt="The Who can use this page card"></p>

- **Anyone:** anyone on the caravan Wi-Fi can see the page and switch things, without signing in.
- **View only:** anyone on the caravan Wi-Fi can look, but not switch.
- **Nobody:** only kiosks and admins can open the page.

## Access password

An optional second password for family and friends. Tap **Set** next to **Access password**. While it is on, everyone else signs in once on each device with it. **Change** or **Turn off** signs out everyone who used it.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-who-access-open.png" width="320" alt="Setting an access password"></p>

## Kiosk tablets

On the tablet, sign in as admin, then tap **Add this device** next to **Kiosks**, give it a name like "Lounge tablet" and tap **Make this device a kiosk**. The tablet stays signed in, switches things and changes the colours, and can't change settings. Remove it from another device with **Remove** next to its name.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-who-kiosk-open.png" width="320" alt="Making a tablet a kiosk"> <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/kiosk-settings.png" width="260" alt="Settings on a kiosk"></p>

To keep the tablet on the page, use Guided Access on an iPad, screen pinning on Android, or a kiosk browser app.

## Admin password and backup codes

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-admin.png" width="320" alt="The Admin card"></p>

- **Admin password:** chosen during [[Setup]]. Admin sign-in lasts 15 minutes after your last change. **Change** sets a new one.
- **Backup codes:** 8 one-time codes, shown when you first set the admin password. Each signs you in as admin once if you forget it. **New codes** makes a fresh set.
- **Sign out others** signs out every other device except kiosks.

Without admin, Settings shows only the colours and a box to sign in as admin:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/guest-settings.png" width="260" alt="Settings before signing in as admin"> <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/signin.png" width="260" alt="The sign-in page"></p>

The sign-in page appears when Who can use this page is **Nobody**, or an access password is set.

## Lost everything

Hold the unit's button for 10 seconds, then let go: the front of an AtomS3 Lite or AtomS3R, or BOOT on a Freenove board. Both passwords, the codes, kiosks and sign-ins are cleared. No light shows that it worked, so open the page to check. On an AtomS3R, the screen counts down and says when to let go.

Full guide: [Access, passwords and kiosks](https://github.com/shanelord01/caravan-openarc-esphome/blob/caravan/docs/sign-in.md).
