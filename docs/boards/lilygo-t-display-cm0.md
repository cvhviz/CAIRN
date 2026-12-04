# LilyGO T-Display CM0

Experimental: not yet run on a CM0 · Raspberry Pi Compute Module Zero (Linux, arm64) · LR2021 radio · installed over SSH · from Cairn 140

The T-Display CM0 has the same 4.1" AMOLED (568×1232, touch), LR2021 radio and keyboard base as the [T-Display K230 kit](lilygo-t-display-k230.md), around a Raspberry Pi Compute Module Zero. Cairn's CM0 build is the K230's (tested on a K230 kit), with the parts that differ written for the Pi: the screen through the Pi's display driver, the keys and the battery through the drivers LilyGO's image loads, and Wi-Fi through the Pi's NetworkManager. It is for the CM0 with the LR2021 (830–945 MHz), on LilyGO's Raspberry Pi OS image.

| Part | In Cairn 140 (experimental) |
|---|---|
| Screen and touch | the K230's layouts, portrait or landscape; the panel's own brightness control; a tap, a key or the power key wakes it |
| Power key | the user button: a press wakes or darkens the screen; a 3 s hold still powers off (LilyGO's service) |
| Radio | LR2021 LoRa: send and receive, the Spectrum page; Spectrum's Live view and Listen on the chip's ROM 1.24; the interrupt line found at startup |
| GPS | the nRF9151 on its USB port, on and off with the Quick panel's GPS tile |
| Keyboard base | typing, F1–F6 for the side tabs, the LilyGO key for Home (twice: the Apps), the Mic key for the Recorder; the three LEDs: Caps Lock, unread messages, LoRa activity |
| Battery | when LilyGO's battery drivers see one: percent, charging, a Battery page |
| Wi-Fi | scanning and joining through NetworkManager; a connection Cairn didn't make (an SSH session) is left alone; online maps |
| Sound | alerts and the music player through the board's ES8389; the Recorder on its mic |

**Not in this build:** the camera, Bluetooth, the key light, online updates.

## Which file

Download from the [CM0 experimental 3 release](https://github.com/cvhviz/CAIRN/releases/tag/experimental-tdisplay-cm0-140-3): it isn't in the main release and no online update offers it.

| File | Use |
|---|---|
| `MeshCore-TDisplayCM0-Cairn140-<date>.tar.gz` | the program, its installer and its service: unpack it on the board and run `sudo sh install.sh cairn-bin` |
| `MeshCore-TDisplayCM0-Cairn140-<date>-cairn-bin` | the program on its own, to update: `/root/cairn-bin` |

The installer stops LilyGO's launcher and `meshtasticd` (which holds the same radio) and starts Cairn in their place at every boot; `sudo sh install.sh --uninstall` starts them again. The release notes have the steps and what to send back.
