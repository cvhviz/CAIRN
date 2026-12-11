# Downloads

Every file for every board, grouped by maker. Pick your board, note its file names, and download them from the **[latest release](https://github.com/cvhviz/CAIRN/releases/latest)**. This link always opens the newest Cairn release, so it never goes out of date.

From Cairn 142 every board is in that release, 🧪 preview and experimental ones included. Two boards are still separate: the B&Q Station G3, until its build has run on a G3, and the T-Display CM0, a Linux package of its own. Both are listed on [Experimental builds](experimental.md).

Files are named `MeshCore-<Board>-Cairn<N>-<date>[-<variant>].<ext>`, so in the tables below `CairnN-<date>` stands for the release's build and date: in Cairn 123, `MeshCore-WioL2Pro-CairnN-<date>-update.bin` is `MeshCore-WioL2Pro-Cairn123-2026-10-25-update.bin`. GitHub lists a release's files alphabetically; your browser's find (Ctrl+F or ⌘F) on the board's name finds them quickly. `SHA256SUMS.txt` in each release covers every file in it.

What the file types are for:

| File | Chip | Use | Keeps your data? |
|---|---|---|---|
| `.uf2` | nRF52840 | install, update and recovery alike: double-tap Reset and copy it ([UF2 guide](install/nrf52-uf2.md)) | yes |
| `-full.bin` | ESP32 | first install or recovery, at `0x0` after a full erase ([ESP32 guide](install/esp32-s3.md)) | **no: erases everything** |
| `-update.bin` | ESP32, SF32 | update: over Wi-Fi on the boards that have it, or over USB at `0x10000` (ESP32) | yes |
| `-install.zip` | SF32 | install or update over USB with the included installer ([SF32 guide](install/sf32.md)) | yes |

Status: ✅ tested on hardware · ✅ beta: tested, new to Cairn · 🧪 preview: not yet tried on hardware · experimental: written for the board, waiting for a first report ([what that means](experimental.md)).

## LilyGO

| Board | Status | File | Use |
|---|---|---|---|
| [T-Deck / T-Deck Plus](boards/lilygo-t-deck.md) | ✅ | `MeshCore-TDeckPlus-CairnN-<date>-full.bin` | first install or recovery, at `0x0` (erases everything, and removes an SD-card launcher) |
| | | `MeshCore-TDeckPlus-CairnN-<date>-update.bin` | update over Wi-Fi, over USB at `0x10000`, or from a launcher's SD card |
| [T-LoRa Pager](boards/lilygo-t-lora-pager.md) | ✅ | `MeshCore-TLoraPager-CairnN-<date>-full.bin` | SX1262 (most units): first install or recovery, at `0x0` (erases everything) |
| | | `MeshCore-TLoraPager-CairnN-<date>-update.bin` | SX1262: update over Wi-Fi, or over USB at `0x10000` |
| | | `MeshCore-TLoraPagerLR1121-CairnN-<date>-full.bin` | LR1121: first install or recovery, at `0x0` (erases everything) |
| | | `MeshCore-TLoraPagerLR1121-CairnN-<date>-update.bin` | LR1121: update over Wi-Fi, or over USB at `0x10000` |
| [T-Display SF32 + keypad board](boards/lilygo-t-display-sf32.md) | ✅ | `MeshCore-TDisplaySF32-CairnN-<date>-install.zip` | install or update over USB: unzip, double-click the installer |
| | | `MeshCore-TDisplaySF32-CairnN-<date>-update.bin` (and `.sha256`) | the Wi-Fi update; the board fetches it itself |

- **T-Display K230 Kit** (✅ beta): in the release from Cairn 142 (beta 5), `MeshCore-TDisplayK230-CairnN-<date>-cairn-bin`, `-S99zz_cairn`, `-cairn-switch` and the optional `-nrf52840-bridge.uf2` / `.zip`, installed by hand as on [its page](boards/lilygo-t-display-k230.md). Betas 1 to 4 were pre-releases of its own (Cairn 140 and 141).
- **T-Display CM0:** an experimental release of its own from Cairn 140, now [experimental 4](https://github.com/cvhviz/CAIRN/releases/tag/experimental-tdisplay-cm0-141) on Cairn 141 (`MeshCore-TDisplayCM0-…`: a `.tar.gz` with the program and its installer); see [its page](boards/lilygo-t-display-cm0.md).
- **T5 E-Paper S3 Pro** (experimental): `MeshCore-T5EpaperPro-CairnN-<date>-full.bin` / `-update.bin`. In the release from Cairn 142, so it updates over Wi-Fi from then on; see [Experimental builds](experimental.md).
- **T-Deck USB companion:** `MeshCore-TDeckPlusUSB-CairnN-<date>-full.bin` / `-update.bin`, from Cairn 142. A board name of its own, so the online update keeps it on the USB build. Cairn 141's pre-release named it `MeshCore-TDeckPlus-…-usb-full.bin`: that build's online update installs the Bluetooth build, so move it over by writing the `TDeckPlusUSB` `-update.bin` once by hand.
- **T-Echo, T-Echo Lite** (experimental, e-ink): `MeshCore-TEcho-CairnN-<date>-ble.uf2`, `MeshCore-TEchoLite-CairnN-<date>-ble.uf2`.

🧪 Preview: T-Beam (SX1262, SX1276), T-Beam Supreme, T-Beam 1W, T3S3 (SX1262, SX1276), T-LoRa V2.1-1.6 and T-Impulse Plus. Their files are listed on [Preview boards](boards/preview-boards.md#boards-and-files).

## Seeed

| Board | Status | File | Use |
|---|---|---|---|
| [Wio Tracker L2 Pro](boards/wio-tracker-l2-pro.md) | ✅ | `MeshCore-WioL2Pro-CairnN-<date>-full.bin` | first install or recovery, at `0x0` (erases everything) |
| | | `MeshCore-WioL2Pro-CairnN-<date>-update.bin` | update over Wi-Fi, or over USB at `0x10000` |
| [Wio Tracker L1 Pro](boards/wio-tracker-l1-pro.md) | ✅ | `MeshCore-WioL1Pro-CairnN-<date>.uf2` | companion, stock SH1106 OLED (most units) |
| | | `MeshCore-DV1-CairnN-<date>.uf2` | companion, 2.42" SSD1309 OLED on the Grove port ("DV1") |
| | | `MeshCore-WioL1Eink-CairnN-<date>.uf2` | companion, 2.13" e-ink |
| | | `MeshCore-WioL1RoomServer-CairnN-<date>.uf2` | room server (no phone app; SH1106 OLED) |

- **Wio Tracker L1 Pro 1W** (experimental): `MeshCore-WioL1Pro1W-CairnN-<date>-ble.uf2`, `-usb.uf2`, `-repeater.uf2`, `-room.uf2`. In the release from Cairn 142; see [its section](boards/wio-tracker-l1-pro.md#l1-pro-1w). The L1 Pro's files never switch the 1W's radio on.
- **SenseCAP MeshPager X2** (experimental): `MeshCore-MeshPagerX2-CairnN-<date>-full.bin` / `-update.bin`. In the release from Cairn 142, so it updates over Wi-Fi from then on; see [Experimental builds](experimental.md).
- 🧪 Preview: XIAO ESP32-S3, and the XIAO ESP32-S3 + Wio-SX1262 kit.
- 🧪 Preview, new in Cairn 142 ([their section](boards/preview-boards.md#headless-boards-from-cairn-142)): XIAO nRF52840 + Wio-SX1262 (`XiaoNrf52`, and `XiaoNrf52Oled` with an SSD1306 OLED), XIAO ESP32-C3 (`XiaoC3`), XIAO ESP32-C6 (`XiaoC6`), XIAO RP2040 (`XiaoRP2040`), SenseCAP Card Tracker T1000-E (`T1000E`), SenseCAP Solar P1 (`SenseCapSolar`), Wio Tracker WM1110 (`WioWM1110`).

## Heltec

| Board | Status | File | Use |
|---|---|---|---|
| [V4-R8 + Expansion Kit V2 (touch)](boards/heltec-v4-touch.md) | ✅ | `MeshCore-HeltecV4Touch-CairnN-<date>-full.bin` | first install or recovery, at `0x0` (erases everything) |
| | | `MeshCore-HeltecV4Touch-CairnN-<date>-update.bin` | update over Wi-Fi, or over USB at `0x10000` |
| [V4 + Expansion Kit V1 (touch)](boards/heltec-v4-kit-v1.md) | ✅ | `MeshCore-HeltecV4KitV1-CairnN-<date>-full.bin` | first install or recovery over USB, at `0x0` (erases everything). In the normal release from Cairn 130 |
| | | `MeshCore-HeltecV4KitV1-CairnN-<date>-update.bin` | update over Wi-Fi, or over USB at `0x10000` |
| [Mesh Node T096](boards/heltec-t096.md) | ✅ | `MeshCore-HeltecT096-CairnN-<date>-ble.uf2` | companion over Bluetooth (the main build) |
| | | `MeshCore-HeltecT096-CairnN-<date>-usb.uf2` | companion over USB serial (no Bluetooth, no GPS page) |
| [Mesh Node T096 repeater](boards/compact-repeater.md) | ✅ | `MeshCore-HeltecT096-CairnN-<date>-repeater.uf2` | compact repeater |
| [Mesh Node T114](boards/heltec-t096.md#from-cairn-133) | ✅ beta | `MeshCore-HeltecT114-CairnN-<date>-ble.uf2` | companion over Bluetooth, in color, the T096's interface (in the normal release from Cairn 133; experimental before) |
| Vision Master T190 companion | experimental | `MeshCore-HeltecT190-CairnN-<date>-ble-full.bin` / `-ble-update.bin`, and the same with `-usb` | in the release from Cairn 142 (pre-releases from Cairn 130) |
| [T114 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecT114-CairnN-<date>-repeater.uf2` | compact repeater |
| [WiFi LoRa 32 V2 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecV2-CairnN-<date>-repeater-full.bin` / `-repeater-update.bin` | compact repeater: first install at `0x0` / update at `0x10000` |
| WiFi LoRa 32 V3 companion | experimental | `MeshCore-HeltecV3-CairnN-<date>-ble-full.bin` / `-ble-update.bin`, and the same with `-usb` | in the release from Cairn 142 (pre-releases from Cairn 130) |
| [WiFi LoRa 32 V3 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecV3-CairnN-<date>-repeater-full.bin` / `-repeater-update.bin` | compact repeater |
| [WiFi LoRa 32 V4 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecV4-CairnN-<date>-repeater-full.bin` / `-repeater-update.bin` | compact repeater |
| [V4-R8 (OLED) companion](boards/heltec-one-button.md) | ✅ beta | `MeshCore-HeltecV4R8-CairnN-<date>-ble-full.bin` | first install or recovery, at `0x0` (erases everything). From Cairn 131 |
| | | `MeshCore-HeltecV4R8-CairnN-<date>-ble-update.bin` | update over USB at `0x10000` (no Wi-Fi updates) |
| [V4-R8 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecV4R8-CairnN-<date>-repeater-full.bin` / `-repeater-update.bin` | compact repeater |
| [Wireless Tracker V1 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecTracker-CairnN-<date>-repeater-full.bin` / `-repeater-update.bin` | compact repeater |
| [Wireless Tracker V2 companion](boards/heltec-one-button.md) | ✅ beta | `MeshCore-HeltecTrackerV2-CairnN-<date>-ble-full.bin` | first install or recovery, at `0x0` (erases everything). From Cairn 131 |
| | | `MeshCore-HeltecTrackerV2-CairnN-<date>-ble-update.bin` | update over USB at `0x10000` (no Wi-Fi updates) |
| [Wireless Tracker V2 repeater](boards/compact-repeater.md) | 🧪 | `MeshCore-HeltecTrackerV2-CairnN-<date>-repeater-full.bin` / `-repeater-update.bin` | compact repeater |

- **V4 (OLED), the plain V4, and the V4 in the non-touch Expansion Kit** (experimental): `MeshCore-HeltecV4-CairnN-<date>-ble-full.bin` / `-ble-update.bin` and the same with `-usb`; `MeshCore-HeltecV4ExpKit-CairnN-<date>-ble-full.bin` / `-ble-update.bin`. See [Experimental builds](experimental.md).
- **USB builds of the V4-R8 (OLED) and Wireless Tracker V2 companions:** `MeshCore-HeltecV4R8-CairnN-<date>-usb-full.bin` / `-usb-update.bin`, `MeshCore-HeltecTrackerV2-CairnN-<date>-usb-full.bin` / `-usb-update.bin`.
- **MeshPocket** (experimental, e-ink): `MeshCore-HeltecMeshPocket-CairnN-<date>-ble.uf2`.
- **Which V4?** `esptool chip-id` reports *Embedded PSRAM 8MB* on a V4-R8 and *2MB* on a standard V4. The Kit V2 touch build needs the V4-R8; on a standard V4 it boot-loops ([details](boards/heltec-v4-touch.md)).
- 🧪 Preview companions: V2 with its OLED, Wireless Tracker V1, and T1. Their files have `-ble` or `-usb` in the name, where the repeaters above have `-repeater`. The Wireless Tracker V2 and V4-R8 (OLED) companions are in the normal release from Cairn 131.

## Elecrow ThinkNode

| Board | Status | File | Use |
|---|---|---|---|
| [ThinkNode M9](boards/thinknode-m9.md) | ✅ | `MeshCore-ThinkNodeM9-CairnN-<date>-full.bin` | first install or recovery, at `0x0` (erases everything); also the way in from Elecrow's firmware, Meshtastic or stock MeshCore |
| | | `MeshCore-ThinkNodeM9-CairnN-<date>-update.bin` | update over Wi-Fi, or over USB at `0x10000` |
| ThinkNode M9 USB companion | ✅ | `MeshCore-ThinkNodeM9USB-CairnN-<date>-full.bin` / `-update.bin` | the app protocol over the USB cable as well as Bluetooth ([#52](https://github.com/cvhviz/CAIRN/issues/52)). The `-full.bin` at `0x0`, the `-update.bin` at `0x10000`. A board name of its own, so online update keeps it on the USB build; in the CairnOS app set Firmware Update › Build to USB cable (the radio can't say which build it runs). This name is from Cairn 139. Releases 136 to 138 (and the [experimental release](https://github.com/cvhviz/CAIRN/releases/tag/experimental-m9usb-131) before) named it `MeshCore-ThinkNodeM9-CairnN-<date>-usb-full.bin` / `-usb-update.bin`: those builds' online update installs the Bluetooth build, so move one over by writing the `ThinkNodeM9USB` `-update.bin` once by hand |

- **ThinkNode M1, M8** (experimental, e-ink): `MeshCore-ThinkNodeM1-CairnN-<date>-ble.uf2`, `MeshCore-ThinkNodeM8-CairnN-<date>-ble.uf2`.
- **ThinkNode M5** (experimental, e-ink): `MeshCore-ThinkNodeM5-CairnN-<date>-ble-full.bin` at `0x0` for a first install, `-ble-update.bin` at `0x10000` over Cairn.

🧪 Preview: ThinkNode M2.

## Other boards (🧪 preview)

All in the release from Cairn 142, with each file listed on [Preview boards](boards/preview-boards.md#boards-and-files):

- **nRF52840 (`.uf2`):** RAK4631, RAK3401, RAK WisMesh Tag (new in 142), ProMicro, B&Q Nano G2 Ultra, GAT562 Mesh Tracker Pro, GAT562 Mesh Watch13, Meshtiny, Keepteen LT1.
- **GAT562 30S Mesh Kit on the L1 Pro's interface** (experimental, the whole joystick, [#45](https://github.com/cvhviz/CAIRN/issues/45)): `MeshCore-GAT562MeshKit-CairnN-<date>-ble.uf2` and `-usb.uf2`.
- **ESP32-S3 (`.bin`):** Station G2, Meshnology W12, Ebyte EoRa-S3. The **Station G3** (companion and repeater) is still a pre-release, [experimental-boards-142](https://github.com/cvhviz/CAIRN/releases/tag/experimental-boards-142), until its build has run on a G3.
- **Original ESP32 (`.bin`):** MeshAdventurer (SX1262, SX1268).

## Older and test builds

- Earlier Cairn releases: [all releases](https://github.com/cvhviz/CAIRN/releases). Each one's notes list its files.
- Experimental builds: [Experimental builds](experimental.md) · [all experimental releases](https://github.com/cvhviz/CAIRN/releases?q=experimental&expanded=true).
- Wio Tracker L1 Pro builds 40 to 98, from before Cairn: [archived builds](https://github.com/cvhviz/CAIRN/releases?q=cvhbuild&expanded=true).

Back to the [README](../README.md).
