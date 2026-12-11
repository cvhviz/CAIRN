# LilyGO T-Display K230 Kit

✅ Beta: tested on hardware, new to Cairn · Kendryte K230 (RISC-V, Linux) · LR2021 radio · installed from the board's console · from Cairn 140

Cairn's own interface and MeshCore run as one Linux program on the K230 kit's 1232×568 AMOLED (rounded corners, touch), with LilyGO's keyboard base. The kit's radio is the LR2021: this build is not for other K230 boards. LilyGO's launcher stays installed, one key away.

| Part | In Cairn 142 (beta 5) |
|---|---|
| Screen and touch | landscape layouts made for the wide screen: an eight-tile Home with a clock, date and eight readings in its header, Battery, Nodes, Spectrum (with a Live view), Radios, the Player and Recorder |
| Radio | LR2021 LoRa: send and receive, the Spectrum page, extra spreading factors (`set extra.sf`) |
| Keyboard base | typing (straight into a chat); F1–F6 pick the side tabs; the Mic key opens the Recorder; the LilyGO key goes Home (twice: the Apps; hold it for LilyGO's launcher); the key light (dark 10 s after the last key); three LEDs: Caps Lock, unread messages, LoRa activity |
| Batteries | the base's two cells: percent, charging, and a Battery page with current, power, temperature, capacity, health, cycles and the USB input |
| Sound | alerts and the music player through the base's speaker or the headphone jack (Settings › Sound › Output: the board can't detect a plug); the Recorder on the board's mic |
| GNSS | the base's nRF9151: connect the kit's antennas (with them it saw 12 satellites; without them almost none). A fix every 10 s, held steady between updates |
| Bluetooth | a scanner (Radios › Bluetooth) through the base's nRF52840 |
| Wi-Fi | joining, the app over Wi-Fi, online maps (OpenFreeMap); if the system's Wi-Fi service dies, Cairn starts it again by itself (beta 2) |
| Listen (beta 3) | an FM voice receiver from the LR2021's own signal: NOAA weather (WX1–7), FRS/GMRS, MURS, marine VHF, the 70 cm band, or any frequency 150–960 MHz; a signal meter, Scan, squelch, volume. Receive only; the mesh pauses while it is open. Tested on NOAA WX2. The 2 m ham band is below the radio's range |
| Camera (beta 3) | photos (JPEG) and 30 fps video (H.264 MP4) to the card, pro controls, a Gallery; the camera-marked power key opens it and is its shutter. BOOT0 on the top edge is the user button (wake, screen off, lock) |

**Not yet tried or not in this build:** the Bluetooth phone link (a bridge firmware for the nRF52840 is attached to the release, untested: see its notes), online updates, the data USB port, listening with the screen off.

## Which file

From Cairn 142 its files are in the **[latest release](https://github.com/cvhviz/CAIRN/releases/latest)** with every other board's; no online update offers them, so install each release by hand as below. Beta 5 (Cairn 142) is beta 4 (Cairn 141: the plain sidebar glide, a radio change made mid-frame kept, chats saved when Cairn is stopped, each start and stop logged) with Cairn 142's fixes. Neither has been run on the kit yet (beta 3 has). Betas 1 to 4 were [pre-releases](https://github.com/cvhviz/CAIRN/releases?q=experimental-tdisplay-k230&expanded=true) of their own.

| File | Use |
|---|---|
| `MeshCore-TDisplayK230-CairnN-<date>-cairn-bin` | the program: `/root/cairn-bin` |
| `MeshCore-TDisplayK230-CairnN-<date>-cairn-switch` | brings Cairn back from LilyGO's launcher: `/root/cairn-switch` |
| `MeshCore-TDisplayK230-CairnN-<date>-S99zz_cairn` | the boot script: `/etc/init.d/S99zz_cairn` |
| `MeshCore-TDisplayK230-CairnN-<date>-nrf52840-bridge.uf2` / `.zip` | optional, untested: Cairn's Bluetooth bridge for the base's nRF52840 |

## Install

It needs a Linux shell on the board: the kit's USB console (the CH342 port, 115200 baud, user root). The kit's root filesystem is on its microSD card (ext4). Set the radio preset for your region on first start, before you send anything.

1. Copy the files to the board (put the card in a Linux computer, or any way you like): `…-cairn-bin` to `/root/cairn-bin`, `…-cairn-switch` to `/root/cairn-switch`, `…-S99zz_cairn` to `/etc/init.d/S99zz_cairn`.
2. On the board's console:
   ```
   chmod +x /root/cairn-bin /root/cairn-switch /etc/init.d/S99zz_cairn
   /etc/init.d/S99zz_k230_phone_ui stop
   mv /etc/init.d/S99zz_k230_phone_ui /root/S99zz_k230_phone_ui.off
   /etc/init.d/S99zz_cairn start
   ```
   Cairn now starts at every boot. Its log is `/tmp/cairn.log`.
3. **Updating** from an earlier beta: stop Cairn (`/etc/init.d/S99zz_cairn stop`), replace `/root/cairn-bin`, `chmod +x` it, and start it again. Replace the other two files too if the release notes say they changed.
4. **To undo:** `/etc/init.d/S99zz_cairn stop; rm /etc/init.d/S99zz_cairn; mv /root/S99zz_k230_phone_ui.off /etc/init.d/S99zz_k230_phone_ui`

**Bluetooth (optional, untested):** the phone link needs Cairn's bridge on the base's nRF52840. LilyGO's firmware on our base does not accept AT+DFU, so connect the nRF52840's own USB-C port to a computer, double-tap its reset button, and copy the `.uf2` onto the drive that appears. LilyGO's original firmware goes back on the same way (their repository's `firmware/*.uf2`). With LilyGO's firmware on the chip, the scanner still works; the phone link stays off.

When sending a log, don't use `grep` or `cat` on all of `/tmp`: `/tmp/cairn.in` is a pipe and the shell will wait on it.

## Switching between Cairn and LilyGO's launcher

- **Cairn → launcher:** hold the LilyGO key about a second and choose Open, or Settings › Maintenance › LilyGO launcher.
- **Launcher → Cairn:** press the power key three times quickly.
- The board boots into whichever you used last.
