# Rolex_cheip_build

Build [Cheip OS](https://github.com/cheipstudio-cmyk/cheip-os) for the
**Xiaomi Redmi 4A (rolex)** on GitHub Actions: no computer needed to build,
a phone with a browser is enough.

**These builds are unofficial.** They are made by the porter of this phone, not
by Cheip Studio.

The workflow copies Cheip's own "Port images" workflow, so the image is the
one the official installer would give:

- the Cheip OS shell as it is in the source, no patches (unless you ask for
  [Aeri](#aeri-youtube-music))
- the postmarketOS kernel with the [Wi-Fi fix](#wi-fi-fix) and the
  [sound fix](#sound-fix) (`wifi_fix` = `false` gives the package as it is)
- the rolex device package (`devices/xiaomi-rolex/pkg`): touch, charger,
  LEDs, audio, auto-rotate, GPU firmware, front camera, suspend
- first password **147147**, the phone asks you to change it

## Status

The rolex port is part of Cheip OS since
[cheip-os#291](https://github.com/cheipstudio-cmyk/cheip-os/pull/291). The
build takes the newest Cheip OS from its own repository.

| | |
|---|---|
| Works | display, touch, USB network, Bluetooth, speaker, headphones, rotation, charging, battery, flashlight, notification LED, vibration, front camera, GPU, suspend |
| Wi-Fi | works with the [Wi-Fi fix](#wi-fi-fix), which is on by default. Without it many packets are lost; the postmarketOS kernel does not have it yet ([pmaports #5127](https://gitlab.nura.eco/nura/pmaports/-/work_items/5127)) |
| Not working | rear camera (not in the device tree, no mainline driver) |
| Not tested | modem, calls, SMS, GPS |

## Build

1. Fork this repository (or use it if it is yours).
2. **Actions** → **Build rolex (pure)** → **Run workflow**.

| Input | Default | What it does |
|---|---|---|
| `repo` | `cheipstudio-cmyk/cheip-os` | Cheip OS source |
| `ref` | `main` | Branch or commit of the source |
| `extra` | empty | Extra packages, separated by commas. `openssh` for SSH (the official image has none) |
| `modem_workaround` | `true` | Works around `soc-qcom-modem-openrc` failing to install on postmarketOS edge (December 2026). Set `false` once that is fixed |
| `wifi_fix` | `true` | Builds the kernel with the [Wi-Fi fix](#wi-fi-fix) and the [sound fix](#sound-fix). `false` takes the postmarketOS kernel package |
| `aeri` | `false` | `true` puts in [Aeri](#aeri-youtube-music), a YouTube Music app, and the changes to the shell that it needs |

The first build takes about an hour and a half, most of it for the kernel. Later
ones reuse that kernel: about 25 minutes, 40 with Aeri.

3. When it is green, download the artifact **`xiaomi-rolex-image`**. It holds
   `xiaomi-rolex.img.xz`, its `sha256` and the Cheip OS version.

Optional secrets `TG_API_ID` and `TG_API_HASH` turn on Telegram in the
shell. Without them the shell builds, Telegram is off. An image built with
your secrets carries them: do not share it publicly.

## Wi-Fi fix

The kernel gives the Wi-Fi chip of this phone (WCN3620) two settings that make
it lose most of what comes in: 60 to 100% through a phone's hotspot, 5 to 60%
on a router. So the same postmarketOS kernel is built with
[a patch](patches/linux) that changes them. On the phone that gave 0%
loss, and a few percent while Bluetooth is busy, because the two share an
antenna.

The patch is [on its way into the kernel](https://lore.kernel.org/linux-wireless/20261220-wcn36xx-wcn3620-v2-1-24904fad@gmail.com/).
Until it is in, an update would bring the old kernel back, so the image holds on
to this version in `/etc/apk/world`.

> **Do not run `apk upgrade --available` or `apk upgrade --prune` on an image
> with the fix.** No repository has this kernel. The first puts the old one back,
> and Wi-Fi loses packets again. The second may remove the kernel, and then the
> phone does not start. The updates in Cheip OS' own Settings leave it alone, and
> so does a plain `sudo apk upgrade`.

When postmarketOS has this fix and the next one, let go of it:

```
sudo sed -i 's/^\(linux-postmarketos-qcom-msm89x7\)=.*/\1/' /etc/apk/world
sudo apk upgrade
```

## Sound fix

Sound that stopped for a moment, after a seek or a gap in the network, did not
come back until the app closed the sound card: the driver refused all that came
after, and a video without sound ran too fast. Linux 7.3 and 7.4 have the fix,
but not 7.1, the one postmarketOS has for this phone. The kernel here gets
[those lines](patches/linux). On the phone the error is gone.

## Aeri (YouTube Music)

[Aeri for phones](https://github.com/Ydnerr/ytm-rs/tree/phone) is a YouTube
Music app without a browser. It is not part of Cheip OS, so the pure image
does not have it. There are two ways to get it here:

| Workflow | What comes out |
|---|---|
| **Build rolex (pure)** with `aeri` set to `true` | `xiaomi-rolex-image` with Aeri in it, and `port-shell-aarch64`, the shell that goes with it, for a phone that already runs this image |
| **Build Aeri (package)** | `aeri-apk`, the package alone, for any 64-bit phone with postmarketOS edge. About 30 minutes |

A package that is ready to install is in the
[releases of Aeri for phones](https://github.com/Ydnerr/ytm-rs/releases), and
how to install it is in
[its README](https://github.com/Ydnerr/ytm-rs/tree/phone#install).

What `aeri` changes in the image:

- the package, from [`packages/ytm-rs`](packages/ytm-rs)
- the shell, with [`patches/shell`](patches/shell). Without them Cheip OS has
  no icon for Aeri and stops the music when you leave the app. Each patch says
  at its top what it is for
- `/etc/alsa/conf.d/50-rolex.conf`: the sound card is silent with 24-bit
  sound, and this hands it 16

Aeri streams, and lost packets are heard as gaps: leave `wifi_fix` on.

To put the patches on Cheip OS' source by hand, in the folder of that source:

```
sh ../Rolex_cheip_build/patches/shell/apply.sh
```

They were made on Cheip OS 0.6.46 (`7dc9c94`). New versions are tried in
[pmos-build](https://github.com/Ydnerr/pmos-build) first and come here once
they work on the phone.

Aeri is [GPL-3.0](https://github.com/Ydnerr/ytm-rs/blob/phone/LICENSE) and made
by [grapedjuice](https://github.com/grapedjuice/ytm-rs) and its contributors;
this is a changed version, not an official one.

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
