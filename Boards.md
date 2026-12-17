| | AtomS3 Lite | AtomS3R | Freenove ESP32-S3-WROOM (N8R8) |
|---|---|---|---|
| Size | Tiny, in its own case | Tiny, in its own case | A bare board: needs a case |
| Page, switches, Home Assistant | Yes | Yes | Yes |
| Runs Tailscale by itself | No | Yes | Yes |
| Screen | No | Yes, see [[Screen]] | No |
| Air conditioner by infrared (Zone RV) | No | Yes, from right under the aircon | No |

The AtomS3 Lite does everything if your router runs Tailscale or you use Home Assistant. Pick an AtomS3R or Freenove board for Tailscale on the unit.

## Installing

1. Open the [web installer](https://shanelord01.github.io/caravan-openarc-esphome/) in Chrome or Edge on a computer.
2. Choose your board and plug it in (on a Freenove board, the port marked **USB-UART**).
3. Click **Install**, pick the port, and set up Wi-Fi when it offers.

Then open `http://openarc.local` on the caravan Wi-Fi and follow the [[Setup]].

Full guide: [Install and set up](https://github.com/shanelord01/caravan-openarc-esphome/blob/caravan/docs/install.md).
