# EOM3K Community Plugins

Independent community plugins for the **Edge-o-Matic 3000** running firmware **v2.1.0-rc.1**.

These are not affiliated with or endorsed by Maus-Tec Electronics.

## About the files in this repository

- The `.mtp` files are the original source.
- The `.json` files shown here are **pretty-printed** so they are easy to read in the browser.
- The downloadable release zips contain the **minified** `plugin.json` that the Edge-o-Matic 3000 requires.  
  (The device’s JSON parser has a tight token limit; the minified version is the one that loads reliably.)

Always install plugins from the [Releases](https://github.com/mtf-thx1138/eom3k-community-plugins/releases) page, not by copying the pretty-printed JSON directly onto the device.

## Installation (all plugins)

1. Download the desired `.zip` from the [Releases](https://github.com/mtf-thx1138/eom3k-community-plugins/releases) page.
2. Unzip it. You will get a folder containing `plugin.json` (and usually the `.mtp` source + a PDF guide).
3. Copy that folder into the `plugins/` directory on your Edge-o-Matic 3000 SD card.
4. Restart the device and enable the plugin in the menu.

**Target firmware:** Edge-o-Matic 3000 **v2.1.0-rc.1** (`eom3k ~> 2.1.0`).  
Always end a session with the **Stop** button so settings are restored correctly.

---

## Drivers

Bluetooth device drivers (`@type "ble_driver"`).

| Plugin | Version | Notes |
|--------|---------|-------|
| Lovense Gush 2M | 1.0.0 | BLE driver for Lovense Gush 2 |
| Lovense Max 2 | 0.1.0 | BLE driver for Lovense Max 2 |
| Nobra Driver | 1.0.0 | BLE driver for Nobra control boxes |

**Note on drivers:**  
The Lovense Gush 2M, Lovense Max 2, and Nobra drivers are minor community modifications of the original Maus-Tec reference drivers. They are provided independently and are not affiliated with or endorsed by Maus-Tec Electronics or the device manufacturers.

## Features

Session behavior and automation plugins (`@type "feature"`).

| Plugin | Version | Notes | User guide |
|--------|---------|-------|------------|
| Random Deny-Permit-Ruin-POT Suite | 0.1.6 | Four style editions (Hydraulic, Dominant, Empathic, Impersonal) | [PDF](features/random-deny-permit-ruin-pot-suite-v0.1.6/Random_Deny-Permit-Ruin-POT_Suite_User_Guide.pdf) |
| Random Edge-Permit-POT Routine | 0.2.0 | Edge → Permit → Post-orgasm routine | [PDF](features/random-edge-permit-pot-routine-v0.2.0/Random_Edge-Permit-POT_Routine_User_Guide_v0.2.0.pdf) |

---

Source (`.mtp`) and compiled (`plugin.json`) files are included in the repository so you can read them directly in the browser.

New plugins can be added under the `drivers/` or `features/` folders and listed in the tables above.
