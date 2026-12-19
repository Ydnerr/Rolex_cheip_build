# Rolex_cheip_build

Build [Cheip OS](https://github.com/cheipstudio-cmyk/cheip-os) for the
**Xiaomi Redmi 4A (rolex)** on GitHub Actions: no computer needed to build,
a phone with a browser is enough.

The workflow copies Cheip's own "Port images" workflow, so the image is the
one the official installer would give:

- the Cheip OS shell as it is in the source, no patches
- the postmarketOS kernel package
- the rolex device package (`devices/xiaomi-rolex/pkg`): touch, charger,
  LEDs, audio, auto-rotate, GPU firmware, front camera, suspend
- first password **147147**, the phone asks you to change it

## Status

The rolex port is in the pull request
[cheip-os#291](https://github.com/cheipstudio-cmyk/cheip-os/pull/291), not
merged yet, so the default source is the porter's fork `Ydnerr/cheip-os`.

| | |
|---|---|
| Works | display, touch, USB network, Bluetooth, speaker, headphones, rotation, charging, battery, flashlight, notification LED, vibration, front camera, GPU, suspend |
| Wi-Fi | connects but loses many packets: the fix is a kernel patch, waiting for the postmarketOS kernel package ([pmaports #5127](https://gitlab.nura.eco/nura/pmaports/-/work_items/5127)) |
| Not working | rear camera (not in the device tree, no mainline driver) |
| Not tested | modem, calls, SMS, GPS |

## Build

1. Fork this repository (or use it if it is yours).
2. **Actions** → **Build rolex (pure)** → **Run workflow**.

| Input | Default | What it does |
|---|---|---|
| `repo` | `Ydnerr/cheip-os` | Cheip OS source. Once the pull request is merged: `cheipstudio-cmyk/cheip-os` |
| `ref` | `main` | Branch or commit of the source |
| `extra` | empty | Extra packages, separated by commas. `openssh` for SSH (the official image has none) |
| `modem_workaround` | `true` | Works around `soc-qcom-modem-openrc` failing to install on postmarketOS edge (December 2026). Set `false` once that is fixed |

The first run builds the shell from scratch: about 1 to 2 hours. Later runs
reuse the Rust cache.

3. When it is green, download the artifact **`xiaomi-rolex-image`**. It holds
   `xiaomi-rolex.img.xz`, its `sha256` and the Cheip OS version.

Optional secrets `TG_API_ID` and `TG_API_HASH` turn on Telegram in the
shell. Without them the shell builds, Telegram is off. An image built with
your secrets carries them: do not share it publicly.

## Unpack

`fastboot` cannot read `.xz`. On Android:

- **ZArchiver**: tap the `.zip` → *Extract here*, then the `.img.xz` →
  *Extract here*. You get `xiaomi-rolex.img` (a few GB).
- **Termux**: `pkg install xz-utils unzip`, then
  `unzip -o xiaomi-rolex-image.zip && xz -dk xiaomi-rolex.img.xz`

## Flash

You need a fastboot host: a computer, or another phone with OTG and
fastboot (for example Termux with `android-tools`). Everything on the
Redmi 4A is erased.

1. Unlock the bootloader (Mi Unlock).
2. Get `lk2nd.img` for **msm8952** (it covers MSM8917) from the
   [lk2nd releases](https://github.com/msm8916-mainline/lk2nd/releases).
   The plain release works, no rebuilt lk2nd is needed.
3. Phone off, hold **Volume Down + Power** for fastboot, then:
   ```
   fastboot flash boot lk2nd.img
   fastboot reboot          # hold Volume Down: the lk2nd menu
   fastboot flash userdata xiaomi-rolex.img
   fastboot reboot
   ```
4. The first start takes longer. Log in with 147147.

Only `boot` and `userdata` are written. **Never** flash `aboot`, `sbl1`,
`rpm`, `tz` or `modem`: that can brick the phone.

Back to Android: fastboot (Volume Down + Power) and a MIUI fastboot ROM
with Mi Flash, or a custom recovery and ROM.
