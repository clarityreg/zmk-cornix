# Cornix LP ZMK config

ZMK firmware for the PandaKB Cornix LP (48 keys + 2 knobs), laid out to match the Sofle RGB config.
Board definitions come from [hitsmaxft/zmk-keyboard-cornix](https://github.com/hitsmaxft/zmk-keyboard-cornix).

## Layout

- **Base**: QWERTY, home-row mods (GUI/Alt/Shift/Ctrl), Hyper on `'`, Esc tap / `` ` `` hold, Tab tap / Globe (Fn) hold.
- **Lower** (left thumb): symbols, right-hand numpad, Hyper shortcuts on A O D S.
- **Raise** (right thumb): navigation and editing keys.
- **Adjust** (middle thumbs): numbers on the Q-P row, F-keys on the bottom row, modifiers as on Base.
- **System** (Lower + Raise): Bluetooth profiles, USB/BLE output, bootloader.
- Left knob: volume, press mutes. Right knob: page up/down, press is middle click.

Keymap: `config/cornix.keymap`. Settings: `config/cornix.conf`. Build targets: `build.yaml`.

## Build

Push to GitHub. Actions builds `cornix_left`, `cornix_right` and `cornix_reset` UF2 files.

## Flash

1. Unpair the keyboard from every host first.
2. Double-tap the reset button on a half; it mounts as a USB drive.
3. First time, and whenever pairing misbehaves: drag `cornix_reset.uf2` onto **both** halves.
4. Drag `cornix_left.uf2` onto the left half and `cornix_right.uf2` onto the right half.
5. Reset both halves together, then pair from the host.

## Going back to stock RMK / Vial

Stock PandaKB firmware V1.12 is kept in `~/Development/cornix-stock-firmware/` and published at
<https://github.com/PandaKBLab/Cornix-Split-Low-Profile-Wireless-Keyboard>. Older versions are in `rmkfw/`.
Double-tap reset and drag `cornix-left.uf2` / `cornix-right.uf2` onto the matching half.
The bootloader is never changed, so this always works. `bootloader/` holds recovery files for a half
that no longer enters UF2 mode.

## LEDs

The `cornix_indicator` shield is enabled. LED 1 shows battery (green / yellow / red, breathing green
while charging). LED 2 shows connection (colour per Bluetooth profile, pulsing while pairing, red when
disconnected, magenta when the halves lose each other). Power to the LEDs is cut one second after they
go idle. Remove the shield lines from `build.yaml` to turn them off.

## Battery-powered SSD1306 dongle

The `codex/battery-oled-dongle` build adds a Pro Micro nRF52840/nice!nano-compatible
central with a 128x64 SSD1306 I2C OLED at address 0x3c. It shares
`config/cornix.keymap` through `config/cornix_dongle_adapter.keymap`; all existing
key bindings and encoder actions are retained. GitHub Actions builds the UF2s.

Wiring: OLED SDA to P0.20, SCL to P0.17, VCC to regulated 3.3V and GND to GND.
Protected 3.7V battery positive goes through a switch to B+; negative goes to B-.
Leave the charger BOOST jumper open. With this switch placement, charging requires
the switch to be on. USB can still power the device with the battery disconnected.

### Files to flash

| Device | Settings reset | Application |
| --- | --- | --- |
| New Pro Micro dongle | `cornix_dongle_reset.uf2` | `cornix_dongle_ssd1306.uf2` |
| Cornix left half | `cornix_reset.uf2` | `cornix_left_for_dongle.uf2` |
| Cornix right half | `cornix_reset.uf2` | `cornix_right.uf2` |

1. Keep the original firmware and any Studio-edited keymap as a backup. These builds
   preserve the repository keymap, not unexported edits stored on the keyboard.
2. Enter each device's UF2 bootloader. On the Pro Micro, briefly connect RST to GND
   twice; the Cornix halves use their reset buttons.
3. Flash the matching settings-reset file to each device. This clears old pairing
   information and saved settings. Re-enter the bootloader afterwards.
4. Flash the matching application from the table. Do not swap dongle and half files.
5. Power-cycle all three devices together. Forget the old Cornix host pairing, then
   pair `Cornix Dongle` to the computer or phone.
6. Existing System-layer Bluetooth profile and USB/BLE output bindings now run on
   the dongle. For wireless testing while USB supplies power, select BLE output.

The dongle's display blanks after 10 minutes idle. Deep sleep is disabled on the
central because it has no physical keys to wake it; use the battery switch to turn
it off. Both keyboard halves require the dongle in this configuration. Restore
`cornix_left.uf2` plus `cornix_right.uf2` and reset pairing to return to direct use.

The dongle and its reset use the ordinary nice!nano UF2 flash layout, matching the
common stock SuperMini bootloader. The Cornix halves retain their existing
no-SoftDevice layout. No bootloader replacement is part of these instructions.
A dongle with a previously modified no-SoftDevice bootloader needs matching builds
instead; inspect its INFO_UF2.TXT before changing flash layouts.

The dongle shows its own battery as well as peripheral battery levels. On these
clones the battery reading can jump while USB is connected, so assess charge level
on battery power. Firmware compilation cannot verify physical wiring or radio range.

### Display behaviour and always-on option

`cornix_dongle_ssd1306.uf2` blanks after ten minutes without key/encoder activity.
Activity received from connected keyboard halves wakes it. USB power is not an
explicit exemption from display blanking in this pinned ZMK version. The central
remains awake even when the display is blank.

`cornix_dongle_ssd1306_always_on.uf2` disables idle display blanking on both battery
and USB. It is useful during setup and requires no screen-wake button, but consumes
more battery. Flash either application to the dongle; switching between these two
variants does not require a settings reset or reflashing the halves.

The upper-left symbols show USB and Bluetooth host outputs, with the active
Bluetooth profile number and status. Battery percentages at the upper right are
for the dongle and the two peripherals (peripheral order follows connection slots,
not guaranteed left/right). An unreported/zero battery may be hidden. The bottom
shows modifier/lock indicators, the active layer and the Bongo Cat typing animation.
These icons are not a list of paired keyboard halves. A photo is needed to identify
an unexpected displayed symbol precisely.

### Diagnosing connected halves that do not type

The pinned ZMK commit includes PR #3216, and the central's generated configuration
has `CONFIG_BT_ATT_TX_COUNT=10`; do not assume issue #3156 is present just because
the build uses Zephyr 4.1.

`cornix_dongle_ssd1306_debug.uf2` keeps the screen on and exposes USB debug logs,
with Studio disabled to keep RPC traffic out of the log serial port. It retains
battery fetching, the keymap and the SDA20/SCL17 wiring. Flash it only to the
dongle without resetting settings, then capture logs while resetting each half
and pressing a few test keys. Restore either normal dongle image afterwards.
Logs can contain key positions; capture only deliberate test keystrokes.
