# Seeed Wio Tracker L1 Pro

✅ Tested on hardware · nRF52840 · [install with UF2](../install/nrf52-uf2.md)

nRF52840, SX1262 LoRa, L76K GPS, piezo buzzer, a five-way joystick and a Back button. Cairn has four images for it: three companion builds for different screens, and a room server.

## Which file

Download from the [latest release](https://github.com/cvhviz/CAIRN/releases/latest) · [every board's files](../downloads.md)

| Your L1 has… | File |
|---|---|
| the stock SH1106 OLED (most units) | `MeshCore-WioL1Pro-CairnN-<date>.uf2` |
| a 2.42" SSD1309 OLED on the Grove port ("DV1") | `MeshCore-DV1-CairnN-<date>.uf2` |
| a 2.13" e-ink panel | `MeshCore-WioL1Eink-CairnN-<date>.uf2` |
| a room server role (no phone app; SH1106 OLED) | `MeshCore-WioL1RoomServer-CairnN-<date>.uf2` |

Install, update and recovery all use the same file: double-tap **Reset** and copy the `.uf2` onto the drive that appears ([details](../install/nrf52-uf2.md)). Updating keeps your identity, contacts, channels and settings. Switching between the screen variants keeps them too.

## L1 Pro 1W

Experimental · in the [latest release](https://github.com/cvhviz/CAIRN/releases/latest) from Cairn 142 (Cairn 141: [a pre-release](https://github.com/cvhviz/CAIRN/releases/tag/experimental-wio-l1-1w-141)) · not yet run on a board

The 1 W version (Seeed's "Wio Tracker L1 Pro 1W", board v1.2) has the same screen, joystick and GPS with Seeed's Wio-SX1262-1W radio module (SX1262 and a SKY66122 front end, up to 30 dBm out, 902-928 MHz) and a 2300 mAh battery. It needs its own files: the L1 Pro's never switch its radio on.

| Role | File |
|---|---|
| companion, the phone app over Bluetooth | `MeshCore-WioL1Pro1W-CairnN-<date>-ble.uf2` |
| companion, the app over USB | `MeshCore-WioL1Pro1W-CairnN-<date>-usb.uf2` |
| repeater | `MeshCore-WioL1Pro1W-CairnN-<date>-repeater.uf2` |
| room server | `MeshCore-WioL1Pro1W-CairnN-<date>-room.uf2` |

Install the same way: double-tap **Reset** and copy the `.uf2` onto the drive.

- **Transmit power** is the radio chip's setting: 4 to start (about 23 dBm at the antenna), 12 at most (about 29 dBm). Seeed's datasheet recommends 12 at most and warns of damage above 15. The app shows the power at the antenna. Keep to your local limits, and never transmit without the antenna.
- `get radio.vdet` (USB console or the app's command line) gives the radio's power detector at the peak of the last transmission, in mV: about 1500 at 16 dBm out, 3100 at 30.6 dBm (Seeed's datasheet).
- The Grove port's 5 V supply is off.

## Buttons

| Button | Does |
|---|---|
| Joystick up / down / left / right | move between pages and items |
| Joystick press | select |
| Back (menu) | back out of a page or menu |
| Reset | restart; **double-tap** for the UF2 drive |

## Features

- Works with the official MeshCore apps over Bluetooth (PIN on the screen).
- Cairn splash with the build number and build stamp.
- Page tabs along the bottom or down the side (Settings > Page tabs). With the side rail, up and down step between pages and left and right switch the page's own view.
- Settings in six categories: Radio, Connect, Location, Display, Sound and System (from Cairn 113). System › About shows the build, MeshCore version, node name and key prefix.
- Messages sent from the phone app appear on the L1 as yours, and a delivered direct message shows a ✓ (from Cairn 113). With CairnOS, messages sent on the L1 also appear in the app. This needs a CairnOS version with sent-message sync (TestFlight).
- GPS: position, a compass and a GPS data view with satellites, HDOP, the grid square and the fix age (from Cairn 113). A click of the joystick steps through them. Eco mode, also from the app.
- **Path hash** (1 to 3 bytes per hop) and **Units** (imperial or metric) in Settings (from Cairn 113). 12-hour clock.
- A thin line under the title flashes when the radio sends or receives (OLED builds, from Cairn 113).
- On the Settings page, the joystick's Left and Right change pages (fixed in Cairn 116; before, only a reboot got you out: [#20](https://github.com/cvhviz/CAIRN/issues/20)).
- From Cairn 119: posting to a room you just logged in to works (no more "Recipient gone"), and messages waiting for the phone app survive a reset, a flat battery or a reflash.
- **From Cairn 129** (files `MeshCore-WioL1Pro-Cairn129-2026-11-07.uf2`, `MeshCore-DV1-Cairn129-2026-11-07.uf2` and `MeshCore-WioL1Eink-Cairn129-2026-11-07.uf2`): **the time zone the Cairn app sets now shows** on the clock. It used to write a field the screen never read, so the clock stayed on UTC. CairnOS 1.5 sets the zone from your phone each time it connects, daylight saving included. Not yet checked on an L1.
- **From Cairn 128** (files `MeshCore-WioL1Pro-Cairn128-2026-11-07.uf2`, `MeshCore-DV1-Cairn128-2026-11-07.uf2` and `MeshCore-WioL1Eink-Cairn128-2026-11-07.uf2`): **Settings › Display › Joystick** (Normal / Right 90 / Upside down / Left 90) turns the stick's four directions for a case that mounts the board another way round; any direction steps the choice while it is being picked, so a wrong map cannot trap you. **Flip screen** sits beside it on the OLED builds too. **Firmware updates from the Cairn app over Bluetooth** no longer hang on an unbonded link.
- **From Cairn 127** (files `MeshCore-WioL1Pro-Cairn127-2026-11-03.uf2`, `MeshCore-DV1-Cairn127-2026-11-03.uf2` and `MeshCore-WioL1Eink-Cairn127-2026-11-03.uf2`): **block a node**: Enter on a node in Nodes, then Block, or **Block sender** at the end of a message's replies; **Settings › Radio › Blocked** lists them and unblocks one.
- **From Cairn 126** (files `MeshCore-WioL1Pro-Cairn126-2026-11-01.uf2`, `MeshCore-DV1-Cairn126-2026-11-01.uf2` and `MeshCore-WioL1Eink-Cairn126-2026-11-01.uf2`): the battery percent uses Seeed's table, so it agrees with the app ([#36](https://github.com/cvhviz/CAIRN/issues/36)). It reads higher than before in the lower half: 3.7 V is 57 % (was 15 %). This hasn't been checked against a full discharge yet. On e-ink, **Settings › Display › Flip screen** turns the panel 180 degrees ([#33](https://github.com/cvhviz/CAIRN/issues/33)).
- **From Cairn 122** (files `MeshCore-WioL1Pro-Cairn122-2026-10-25.uf2`, `MeshCore-DV1-Cairn122-2026-10-25.uf2`, `MeshCore-WioL1Eink-Cairn122-2026-10-25.uf2` and `MeshCore-WioL1RoomServer-Cairn122-2026-10-25.uf2`): **RX sync and queue sync** (with CairnOS build 18 or later): the app catches up on what the radio heard during a dropped link, as far back as its 4 KB journal reaches (a few dozen to about 100 packets), and a message stays queued on the radio until the app has stored it; anything the radio had to drop is counted in the app. The official MeshCore apps get the same frames as before. A radio change no longer leaves the node deaf until it next sends, and `set tx` answers an error outside -9 to 22 instead of saving it. Room server: its TX power screen takes -9 to 22 and shows the power at the antenna. Going back to Cairn 121 loses the messages waiting for the app. **Not yet checked on a device:** nothing new in 122 has run on hardware yet; it builds and passes the firmware's automated tests.
- Room server image with the CLI over USB serial.

## Known issues

- The three-color e-ink panel isn't supported: every refresh is a ~15 s full flash. Use a black-and-white 2.13" panel.
- Check the release notes of each build for anything new.

Problems? [Report a bug](https://github.com/cvhviz/CAIRN/issues/new?template=bug_report.yml) with the image name and the build number from the splash.
