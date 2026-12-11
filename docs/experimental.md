# Experimental builds

Experimental builds are for testing: a new board brought up before it has been on the bench, or a change that needs trying on someone's hardware before it goes into a release. **From Cairn 142 the experimental boards are built and published in every normal `cairn-vN` release**, labeled experimental, so each release brings them every fix. Only a board that can't ship yet is published as a GitHub **pre-release**, tagged `experimental-<board>-<N>` (a group of boards shares one, as `experimental-boards-142`).

**[All experimental builds](https://github.com/cvhviz/CAIRN/releases?q=experimental&expanded=true)** · [regular downloads](downloads.md)

## What "experimental" means

- **It may not work at all.** The screen may stay dark, a button may do the wrong thing, or the board may not stay on. Nothing in a Cairn build can damage the hardware, and you can always flash something else.
- **Online updates only from the release.** The online updater reads only the latest normal release. An experimental board in the release (the T5 E-Paper S3 Pro and MeshPager X2 from Cairn 142) updates like any other; a pre-release build is never offered one, so flash the next one by hand.
- **Keep a copy of your current firmware** to go back to, and back up your node's identity first (see [Before a first install](install/esp32-s3.md#before-a-first-install-back-up-your-identity)).
- Each release's notes say what to test and what to send back. Most ask for a **serial log**: the build prints what it finds as it starts, and every button press, over USB.

Compared with 🧪 **preview** boards (built from the same tree in every normal release, untried on hardware), an experimental build is a one-off made to answer specific questions; once a board works, it moves into the normal releases. The ThinkNode M9 USB companion did that in Cairn 136 ([the M9 page](boards/thinknode-m9.md)). The Heltec Mesh Node T114 companion did that in Cairn 133 ([the T096 page](boards/heltec-t096.md#from-cairn-133)). The Heltec V4 + Expansion Kit V1 did that in Cairn 130 ([its page](boards/heltec-v4-kit-v1.md)). The LilyGO T-LoRa Pager did that in Cairn 125 ([its page](boards/lilygo-t-lora-pager.md)); its first test build stays in [the experimental releases](https://github.com/cvhviz/CAIRN/releases/tag/experimental-tlora-pager-124).

## Current

**In the normal release** (from Cairn 142, labeled experimental in the [board list](../README.md#supported-boards) and on the [downloads page](downloads.md)): the six e-ink boards (Heltec MeshPocket, Elecrow ThinkNode M1, M5 and M8, LilyGO T-Echo and T-Echo Lite), the Heltec WiFi LoRa 32 V4 OLED companion and the V4 in the non-touch Expansion Kit, the GAT562 30S Mesh Kit, the Heltec Vision Master T190 and WiFi LoRa 32 V3 companions, the LilyGO T5 E-Paper S3 Pro, the Seeed SenseCAP MeshPager X2, the Seeed Wio Tracker L1 Pro 1W, and the USB builds of the Heltec V4-R8 OLED, Wireless Tracker V2 and T-Deck. The 🧪 preview companions ([their page](boards/preview-boards.md)) are there too, with nine small boards new in Cairn 142. The LilyGO T-Display K230 (✅ beta) is in the release from Cairn 142 as well.

**Still pre-releases:**

| Board | Build | Date | What it is for |
|---|---|---|---|
| B&Q Station G3 (BQESP32V1M MCU board): companion and repeater | [Cairn 142](https://github.com/cvhviz/CAIRN/releases/tag/experimental-boards-142) | 11 Dec 2026 | TX power at the antenna from B&Q's measurements, BOOT as Back, a supply monitor from the motherboard's INA219 ([files](boards/preview-boards.md#boards-and-files)). Built and unit-tested; it moves into the release once a build has run on a G3 |
| LilyGO T-Display CM0 (LR2021) | [Cairn 141, experimental 4](https://github.com/cvhviz/CAIRN/releases/tag/experimental-tdisplay-cm0-141) | 8 Dec 2026 | The K230's Cairn on the CM0 (a Raspberry Pi Compute Module Zero with the same AMOLED, LR2021 and keyboard base), the screen, keys, power key, LEDs, battery, sound, GPS and Wi-Fi written for the Pi from LilyGO's own device tree and image ([board page](boards/lilygo-t-display-cm0.md)). Experimental 4 fixes what the first log from a CM0 (experimental 3, a tester's) showed: Wi-Fi joins, slow page motion, the clock, the log. Not yet run on a CM0: the release notes say what to send back |

## Sending a log

1. Flash the `-full.bin` at `0x0` ([ESP32-S3 guide](install/esp32-s3.md)).
2. Open a serial console on the board's USB port at **115200** baud: the [web flasher](https://espressif.github.io/esptool-js/)'s Console, Arduino IDE's Serial Monitor, `screen`, PuTTY.
3. Unplug and replug the board so the log starts from power-up, then do what the release notes ask.
4. [Open an issue](https://github.com/cvhviz/CAIRN/issues/new/choose) (**Bug report**) with the build's tag, the log, and a photo of the screen. "It works" is a useful report too.
