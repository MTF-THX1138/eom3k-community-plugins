# EOM3K Community Plugins

Independent community plugins for the Maus-Tec Edge-o-Matic 3000.

**Target firmware:** v2.1.0-rc.1  
**SDK:** @maustec/mt-sdk 1.1.0

These plugins are not affiliated with or endorsed by Maus-Tec.

Installable packages are available only from the **Releases** page. The JSON files in this repository are pretty-printed for easy browsing in the browser. Do not copy them directly to the device; use the minified `plugin.json` from the release ZIP.

Note: all plugins are coded at or very near the capacity of the EoM 3K to run them, no additional elements can be added without dropping existing functions.

## Features

| Plugin | Version | Editions | Description |
|--------|---------|----------|-------------|
| Random Deny-Permit-Ruin-POT Suite | 0.1.8 | Hydraulic, Dominant, Empathic, Impersonal | Four-outcome session plugin with 3 s ramp |
| Random Edge-Permit-POT Routine | 0.2.1 | — | Single-path edge-permit-POT session routine |
| Depletion Edging Permit POT | 1.0.25 | — | Depletion-style cut during edging; permit ramps to Max Permit Speed |
| Oscillation Edging Permit POT | 1.0.17 | — | Triangle-wave oscillation; post-detect is steady hold then jump to POT Hold Speed |

## Drivers

| Plugin | Version | Description |
|--------|---------|-------------|
| Lovense Gush 2M | 1.0.0 | Bluetooth driver for Gush 2M |
| Lovense Max 2 | 0.1.0 | Bluetooth driver for Max 2 (vibration + air) |
| Nobra Driver | 1.0.0 | Bluetooth driver matching Nobra name prefix |

## Repository Layout

```
features/
├── random-deny-permit-ruin-pot-suite-v0.1.8/
│   ├── hydraulic/
│   ├── dominant/
│   ├── empathic/
│   └── impersonal/
├── random-edge-permit-pot-routine-v0.2.1/
├── depletion-edging-permit-pot-v1.0.25/
└── oscillation-edging-permit-pot-v1.0.17/
drivers/
├── lovense-gush-2m/
├── lovense-max2/
└── nobra-driver/
```

Author: M-T Fan THX-1138
