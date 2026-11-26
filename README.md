# Calculator_NX-Overlay

An updated **Nintendo Switch Tesla / Ultrahand Overlay** fork of [Calculator_NX](https://github.com/EmmmaTech/Calculator_NX), rebuilt with [`libultrahand`](https://github.com/ppkantorski/libultrahand) for compatibility with **Horizon OS 18.0–20.0+** and **Ultrahand Overlay**.

> **Scope:** This repository only maintains and builds the `.ovl` overlay (`overlay/`). The standalone `.nro` app and forwarder from the original repository are not included.

## Installation
1. Download `ovl-Calculator_NX.ovl` from the [Releases](../../releases) page.
2. Copy `ovl-Calculator_NX.ovl` to `/switch/.overlays/` on your Switch SD card.
3. Open **Ultrahand Overlay** (or Tesla Menu) and select **Calculator_NX**.

## Building from Source

### Prerequisites
* [devkitPro](https://devkitpro.org/wiki/Getting_Started) (`devkitA64`, `libnx`, `switch-tools`)
* Required `dkp-pacman` packages:
  ```bash
  sudo dkp-pacman -Syu switch-dev switch-curl switch-zlib switch-mbedtls
  ```

### Compile
```bash
git clone --recursive https://github.com/zuhayermasud/Calculator_NX-Overlay.git
cd Calculator_NX-Overlay/overlay
make
```
The compiled overlay will be output at `overlay/ovl-Calculator_NX.ovl`.

## Credits
* Original project by **[EmreTech / EmmmaTech](https://github.com/EmmmaTech/Calculator_NX)**
* Modern overlay library **[libultrahand](https://github.com/ppkantorski/libultrahand)** by **ppkantorski**

## License
MIT License — see [LICENSE.md](LICENSE.md) for details.
