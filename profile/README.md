# Compatible player for Xibo CMS

Open source digital signage players for Linux that connect to your [Xibo CMS](https://xibosignage.com). Use a ready-made kiosk image, or install a player on the Linux you already have. Code licence: AGPL-3.0-or-later.

> Community project, not affiliated with Xibo Signage Ltd. Xibo is a trademark of Xibo Signage Ltd.

## Kiosk images

Based on Fedora 45, with the Electron and Chromium players. At the first start a setup window asks for the address and key of your CMS.

| For | Image | Notes |
|---|---|---|
| PC or laptop | `netinstall` `.iso` | Write it to a USB stick. The installation needs a network and erases a disk of the PC |
| PC, disk written directly | `x86_64` `.raw.xz` | Write it to the SSD or eMMC. UEFI only |
| Raspberry Pi 4 or 5 | `aarch64` `.raw.xz` | Write it to an SD card of 32 GB or more. [Read this first](https://github.com/xiboplayer/xiboplayer-kiosk#raspberry-pi) |
| Virtual machine | `.qcow2` | Choose UEFI firmware |

**[Download the latest images](https://github.com/xiboplayer/xiboplayer-kiosk/releases/latest)** | [First-boot guide](https://www.xiboplayer.org/guide/first-boot) | [Installation without a network](https://github.com/xiboplayer/xiboplayer-kiosk#quick-start)

The login at the computer is `xibo` / `xibo`. Change the password after the first start. To change the player or the CMS later, press Ctrl+R.

## Install on your Linux

**Fedora 45**

```bash
sudo dnf install https://dl.xiboplayer.org/rpm/fedora/45/noarch/xiboplayer-release-45-8.fc45.noarch.rpm
sudo dnf install xiboplayer-kiosk xiboplayer-chromium
```

**Debian 13 (trixie) and Ubuntu 24.04**

```bash
REPO=debian/trixie    # on Ubuntu: REPO=ubuntu/24.04
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://dl.xiboplayer.org/deb/DEB-GPG-KEY-xiboplayer | sudo tee /etc/apt/keyrings/xiboplayer.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/xiboplayer.asc] https://dl.xiboplayer.org/deb/$REPO ./" | sudo tee /etc/apt/sources.list.d/xiboplayer.list
sudo apt update && sudo apt install xiboplayer-kiosk xiboplayer-chromium
```

For the Electron player, write `xiboplayer-electron` in place of `xiboplayer-chromium`.

## Projects

| Project | What it is | Packages |
|---|---|---|
| [xiboplayer-electron](https://github.com/xiboplayer/xiboplayer-electron) | Player with its own browser engine (Electron) | RPM and DEB, x86_64 and ARM64 |
| [xiboplayer-chromium](https://github.com/xiboplayer/xiboplayer-chromium) | Smaller package that uses the Chromium of the system | RPM and DEB, any architecture |
| [arexibo](https://github.com/xiboplayer/arexibo) | Player in Rust and Qt 6. Not all Xibo features work yet | DEB, x86_64 and ARM64 |
| [xiboplayer-kiosk](https://github.com/xiboplayer/xiboplayer-kiosk) | The kiosk session and the images | RPM, DEB and images |
| [xiboplayer](https://github.com/xiboplayer/xiboplayer) | The TypeScript SDK and the web player inside the Electron and Chromium players | npm, as `@xiboplayer/...` |

Website: [www.xiboplayer.org](https://www.xiboplayer.org) | [Downloads](https://www.xiboplayer.org/downloads/)
