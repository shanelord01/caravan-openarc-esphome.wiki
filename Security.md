The unit only switches what RedVision already lets you switch, and reads the battery, charging and tanks. It can't change how your REDARC system is set up. It isn't on the internet by itself: the page only works on the van's Wi-Fi, with no cloud account or outside server.

| Layer | What it does |
|---|---|
| Van Wi-Fi password | Someone has to join the van's Wi-Fi first |
| Admin password | Needed for every setting except colours |
| Who can use this page | Anyone, View only or Nobody for people who haven't signed in |
| Access password | Optional, for family and friends |
| Wrong passwords | After 5 wrong tries from one device, that device waits, up to 15 minutes. Others can still sign in. |
| Setup hotspot | Once an admin password is set, anyone who joins the hotspot gets the sign-in page |
| Other websites | Changes from a page opened by an unknown web address are refused |
| Home Assistant key | Home Assistant connects with its own encryption key |
| Updates | Only from this project's GitHub releases, over https |
| Tailscale | Encrypted from your phone to the van, for your own devices only |

## For a van stored away from home

1. A strong Wi-Fi password on the van router.
2. Who can use this page set to **Nobody**, with your phones signed in or a kiosk in the van.
3. [[Remote access]] with Tailscale. Never forward a port to the unit.
4. The unit out of sight, as anyone in the van can reset its passwords with the button.
5. Backup codes kept at home.

Full guide, including what isn't encrypted: [Security](https://github.com/shanelord01/caravan-redvision-esphome/blob/caravan/docs/security.md).
