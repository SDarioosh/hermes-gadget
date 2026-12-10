# LilyGo T-Watch Ultra

Experimental board profile `lilygo-t-watch-ultra`. Tested on one watch: display, touch, microphone, speaker, Wi-Fi, tailnet and pairing work. Battery life, doze/light sleep, the RTC, the haptic motor, GNSS, NFC, LoRa and the SD card are not used or tested.

| Part | Driver |
|---|---|
| ESP32-S3, 16 MB flash, 8 MB quad PSRAM | USB Serial/JTAG console |
| CO5300 2.06" AMOLED, 410x502, QSPI | `AmoledPanel::Co5300_410` |
| CST9217 touch (0x1A, INT GPIO 12) | `TouchController::Cst9217` |
| T3902 PDM microphone (CLK 17, DATA 18) | PDM on I2S0 |
| MAX98357A amplifier (BCLK 9, WS 10, DOUT 11) | I2S1 |
| AXP2101 PMIC | ALDO1, ALDO2, ALDO4 and BLDO2 switched on at boot |
| XL9555 expander (0x20) | P0.7 display enable, P1.0 touch reset |

Pins come from LilyGo's `LilyGoLib` (`variants/lilygo_twatch_ultra/pins_arduino.h`). The display offsets (`gap_x`, `gap_y`), the 470-row drawn height and `corner_inset` were tuned by eye on one watch to clear the rounded corners.

## Build

ESP-IDF v6.1.1 (the version CI uses):

```bash
git clone -b v6.1.1 --recursive --shallow-submodules --depth 1 https://github.com/espressif/esp-idf ~/esp/esp-idf
~/esp/esp-idf/install.sh esp32s3
. ~/esp/esp-idf/export.sh

cd firmware/esp32
rm -f sdkconfig.twu
idf.py -B build-twu -DSDKCONFIG=sdkconfig.twu \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;boards/lilygo-t-watch-ultra/sdkconfig.defaults" \
  set-target esp32s3
idf.py -B build-twu -DSDKCONFIG=sdkconfig.twu \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;boards/lilygo-t-watch-ultra/sdkconfig.defaults" build
```

The first build downloads components and takes several minutes. Delete `sdkconfig.twu` before rebuilding after you change the board's `sdkconfig.defaults`, or the configuration check stops the build.

## Flash

Plug the watch into USB. It shows up as an Espressif device (`303A:1001`). The first time, write everything:

```bash
python -m esptool --chip esp32s3 --port <PORT> -b 460800 write-flash \
  --flash-mode dio --flash-size 16MB --flash-freq 80m \
  0x0 build-twu/bootloader/bootloader.bin \
  0x8000 build-twu/partition_table/partition-table.bin \
  0xf000 build-twu/ota_data_initial.bin \
  0x20000 build-twu/hermes_gadget.bin
```

To update later and keep the saved Wi-Fi and pairing, write only `0x20000 build-twu/hermes_gadget.bin`.

If you build on one machine and flash from another, copy those four files over. `<PORT>` is `COMx` on Windows or `/dev/ttyACM0` on Linux. If you open the serial port yourself, set DTR and RTS before opening it. Toggling them after the open can put the chip in download mode.

## Reach Hermes over Tailscale

The watch joins your tailnet itself, so it works on any Wi-Fi. This board enables it (`b.tailnet = true` and the `CONFIG_HG_TAILNET` lines in its `sdkconfig.defaults`). Read [tailnet.md](tailnet.md) first. It is experimental, uses more battery than a direct connection, and keeps the auth key unencrypted in the watch's flash.

`CONFIG_ESP_NETIF_BRIDGE_EN=y` in the board's defaults is required on ESP-IDF 6.1. Without it, the WireGuard network interface crashes the network callback right after "initializing WireGuard", and the watch reboots in a loop.

1. **Hermes server.** It must be on your tailnet. Find its address with `tailscale ip -4`, then:

   ```bash
   hermes config set platforms.gadget.enabled true
   hermes config set platforms.gadget.extra.host <server tailnet IP>
   ```

   Restart the gateway if it doesn't pick the change up. `hermes gadget info` prints the device URL: `ws://<server tailnet IP>:8765/gadget`.

2. **Auth key.** In the Tailscale admin console, under Settings, Keys, create a key with Reusable off and Ephemeral off. Turn Pre-approved on if your tailnet needs device approval. Tag it `tag:gadget` if you use tags, and use the access rule from [tailnet.md](tailnet.md#prepare-your-tailnet).

3. **Put the settings on the watch**, over the USB console (115200 baud) or the phone setup page (join the watch's `Hermes-XXXX` network, open `http://192.168.4.1`):

   ```text
   wifi add "<your 2.4 GHz network>" "<password>"
   set server ws://<server tailnet IP>:8765/gadget
   set ts_key <auth key>
   set tailnet on
   wifi join "<your 2.4 GHz network>"
   ```

   Don't paste the key or the password into chat tools, issue trackers or shell history you share. Enter them yourself.

4. **Pair.** The watch shows a code. Check that it matches, then run `hermes gadget pair` on the server and approve it. Speech needs the Hermes audio setup in [connect-hermes.md](connect-hermes.md#4-enable-speech).

## Troubleshooting

- **Black screen after flashing:** reset the watch. If it stays black, the display offsets or the ALDO2 rail are the first suspects.
- **Boot loop with a `Guru Meditation Error`:** read the serial log for 45 seconds (DTR high, RTS low, set before open) and decode the `Backtrace:` with `xtensa-esp32s3-elf-addr2line -pfiaC -e build-twu/hermes_gadget.elf <addresses>`.
- **Corners clipped:** raise `corner_inset`, lower the drawn `height`, and raise `gap_y` and `touch.offset_y` together, in this board's `make()` in `main/board.cpp`.
- **Touch does nothing but the picture is fine:** check touch reset (XL9555 P1.0) and the INT line (GPIO 12).
