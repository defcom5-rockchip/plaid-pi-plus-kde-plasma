<p align="center">
  <img src="logo.png" alt="Plaid Pi logo: the Greek letter pi in cream on orange, charcoal and blue tartan" width="256">
</p>
<p align="center"><em>Featuring</em></p>
<p align="center">
  <a href="https://github.com/defcom5-rockchip/rockchip-vaapi"><img src="https://raw.githubusercontent.com/defcom5-rockchip/rockchip-vaapi/v7.5.0/docs/branding/ticket-to-ride-800.png" alt="Number Nine Ticket to Ride, the hardware video decode driver: the release ticket of its version 7.5.0" width="460"></a>
</p>
<p align="center">
  <a href="https://defcom5-rockchip.github.io/pi-desktop/features.html#pure-audio"><img src="pure-audio-logo.png" alt="Pure Audio, the headless music mode: its logo, a sine wave on a round scope beside the name" width="430"></a>
</p>

# Plaid Pi Plus (KDE Plasma)

The Orange Pi 5 Plus as a desktop computer: KDE Plasma 6.6 on Ubuntu 26.04 packages, built with the Armbian build framework.

For the Orange Pi 5B or 5, use [Plaid Pi (KDE Plasma)](https://github.com/defcom5-rockchip/plaid-pi-kde-plasma): this image is not for those boards.

**Current release: [Plaid Pi Plus 9.0](https://github.com/defcom5-rockchip/plaid-pi-plus-kde-plasma/releases/latest)** (2026-12-24)

This repository holds the releases of Plaid Pi Plus (KDE Plasma). The documentation, the known issues and the issue list are in the
main repository, [pi-desktop](https://github.com/defcom5-rockchip/pi-desktop), and on the [website](https://defcom5-rockchip.github.io/pi-desktop/).

- **Board:** Orange Pi 5 Plus (RK3588)
- **Desktop:** KDE Plasma 6.6 on Mesa's open Panfrost driver and the kernel's Panthor GPU driver
- **Kernel:** 6.1.191 (Armbian's Rockchip vendor kernel merged with upstream stable Linux, plus patches)
- **Image:** `Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst` (1.36 GiB to download, 6.61 GiB written; a 16 GB card or more)

## Download and write

1. On the [release page](https://github.com/defcom5-rockchip/plaid-pi-plus-kde-plasma/releases/latest), download `Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst` and
   `Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst.sha256` into one folder.
2. Check the download. On Linux: `sha256sum -c Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst.sha256` prints `Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst: OK`.
   On Windows: `certutil -hashfile Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst SHA256`, then compare the 64-character line it prints with the first 64 characters of the
   `.sha256` file (open it in Notepad; ignore spaces and letter case).
3. Write the image to a microSD card. The [download page](https://defcom5-rockchip.github.io/pi-desktop/download.html) has the steps for GNOME Disks,
   balenaEtcher and `dd`.
4. Start the board from the card. The first boot grows the filesystem to fill the card, then asks in a text console
   for a root password, a user name, a password and a computer name. Give both passwords: the setup also accepts an
   empty one ([SYS-6](https://github.com/defcom5-rockchip/pi-desktop/blob/main/KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password)).

Installing to the eMMC: read [EMMC-INSTALL.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/EMMC-INSTALL.md) first (the guide was written for the 5B and is untested on the 5 Plus: [HW-2](https://github.com/defcom5-rockchip/pi-desktop/blob/main/KNOWN-ISSUES.md#hw-2-orange-pi-5-plus--the-board-of-the-65-image-what-was-not-tested)).

## Where everything else is

| For | Go to |
|---|---|
| What is in the image, feature by feature | [Every feature on one page](https://defcom5-rockchip.github.io/pi-desktop/features.html) |
| What does not work, and what was not tested | [KNOWN-ISSUES.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/KNOWN-ISSUES.md) |
| What changed in each release | [CHANGELOG.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/CHANGELOG.md) |
| A bug or a question | [Issues in pi-desktop](https://github.com/defcom5-rockchip/pi-desktop/issues). Say which board and release you use. |
| A security problem | [SECURITY.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/SECURITY.md) |
| Privacy | [PRIVACY.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/PRIVACY.md) |
| Licences and source code | [LEGAL.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/LEGAL.md) |
| How the image is built | [pi-desktop-recipe](https://github.com/defcom5-rockchip/pi-desktop-recipe) |

## Earlier releases

The release pages up to and including 9.0 are in [pi-desktop](https://github.com/defcom5-rockchip/pi-desktop/releases) and stay there. The 9.0 in this
repository is a copy of [pi-desktop v9.0.0](https://github.com/defcom5-rockchip/pi-desktop/releases/tag/v9.0.0): the same files with the same checksums.

## Licences and credits

The image is built from many packages, each under its own licence; [LEGAL.md](https://github.com/defcom5-rockchip/pi-desktop/blob/main/LEGAL.md) lists them and
says where the source is. The source packages of mpv, libplacebo, libdvdread, GStreamer, MPP, PipeWire and WirePlumber
are attached to the release; LEGAL.md says where the rest is. There is no warranty: see LEGAL.md.

The Plaid Pi logo and the Pure Audio logo are Plaid Pi artwork by defcom5-rockchip, CC BY-SA 4.0. The release ticket of
Number Nine Ticket to Ride is the artwork of the video driver,
[rockchip-vaapi](https://github.com/defcom5-rockchip/rockchip-vaapi): all rights reserved, loaded from the driver's
repository and shown under the terms that repository sets for its artwork
([docs/branding/README.md](https://github.com/defcom5-rockchip/rockchip-vaapi/blob/v7.5.0/docs/branding/README.md) there).

Built from Ubuntu 26.04 packages with the Armbian build framework, on Armbian's Rockchip vendor kernel; not affiliated
with or endorsed by Canonical, Armbian, Rockchip, Orange Pi or KDE. Not a Raspberry Pi product. *Number Nine*, in the
video driver's name, is a tribute to the graphics-card maker of the 1980s and 1990s; neither the driver nor Plaid Pi is
affiliated with or endorsed by Number Nine or the successors to its assets.
By defcom5-rockchip, with Claude (Anthropic's AI assistant) as co-engineer.
