The unit checks for a new version twice a day. When there is one, the home page shows **Update ready**.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/set-software.png" width="320" alt="The Software card"> <img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/update.png" width="280" alt="Update ready"></p>

Open Settings, **Software**, check **What's new**, and tap **Install update**. It takes a minute or two, and switches and settings stay as they are. **Check now** checks straight away. Updates need the admin password.

From version 1.08.00, the unit restarts first and installs the update with Bluetooth off, which leaves the most memory for the download. The page and the display link drop for about a minute, and the AtomS3R's screen shows **UPDATING**. If that start can't install the update, the unit restarts normally on the version it had.

If an update doesn't finish, the unit keeps running its old version. If a new version installs but can't start properly, the unit goes back to the version it had.

On version 1.07.00, a Freenove or AtomS3R can run short of memory for the download, so the update fails or the unit doesn't see the new version. Unplug the unit's power for a few seconds, then install the update as soon as the page is back. If it still fails, reinstall over USB from the web installer with **Install**. Version 1.07.01 and later fix this.

New firmware comes only from the project's releases on GitHub. There is no way to upload firmware over the network. You can always reinstall over USB from the [web installer](https://shanelord01.github.io/caravan-openarc-esphome/).

Versions are numbered like `1.04.01`: the last two digits go up for fixes, the middle two for new features. Release notes are on the [releases page](https://github.com/shanelord01/caravan-openarc-esphome/releases).
