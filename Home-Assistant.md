Home Assistant finds the unit by itself. Open Settings, **Devices and services**, and add the ESPHome device it offers. Add it within an hour of the unit starting: after that, a unit with no key refuses new connections until it restarts.

Every reading, tank and switch appears in Home Assistant. Switches are named by where they are wired, like **Module 2 Output 6**, so rename them in Home Assistant. Units updated from 1.06 or earlier had them as **Rogue 2 Output 6**: Home Assistant lists the new names as new entities, so move automations and dashboards to them and delete the old ones. The page's Settings, **Switches** shows which is which.

The daily battery and solar readings go into Home Assistant's long-term statistics, so they stay beyond the display's own month of [[History]].

Full guide: [Home Assistant](https://github.com/shanelord01/caravan-openarc-esphome/blob/caravan/docs/home-assistant.md).
