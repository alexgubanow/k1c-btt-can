# k1c-btt-can

Converting a Creality K1C to BTT electronics over CAN bus: linear rails, BTT mainboard
and EBB42 toolhead board, BTT Eddy probe, BTT HDMI5 screen. Stock Creality firmware
and boards are gone; everything runs mainline Klipper.

> **Status:** work in progress. Sections marked TODO are being filled in.

## Repository layout

| Path | Contents |
|------|----------|
| `config/` | Klipper / Moonraker / KlipperScreen config, as running on the printer |
| `firmware/` | Klipper + Katapult `menuconfig` settings per board, host `can0` file, UUIDs and MCU info |
| `stl/` | Ready-to-print parts |
| `cad/` | Editable sources: STEP (any CAD) and Fusion 360 (`.f3d` / `.f3z`) |
| `docs/` | Photos, wiring, pinouts |
| `reference/stock-k1c/` | Original stock K1C config, kept for pin/parameter comparison |

## Printed parts

| File | Part | Notes |
|------|------|-------|
| `stl/carriage_k1_super.stl` | Toolhead carriage | TODO |
| `stl/super_duct.stl` | Part-cooling duct | TODO |
| `stl/duct_plate.stl` | Duct mounting plate | TODO |
| `stl/duct_spacer.stl` | Duct spacer | TODO |
| `stl/pcb_spacer.stl` | Toolhead board spacer | TODO |
| `stl/screen_frame.stl` | HDMI5 screen frame | TODO |
| `stl/screen_mount.stl` | HDMI5 screen mount | TODO |
| `cad/eddy_mount.*` | BTT Eddy probe mount (STEP + Fusion archive) | Export STL from CAD |
| `cad/btt_hdmi5_case.*` | BTT HDMI5 screen case (STEP + Fusion) | Export STL from CAD |

Print settings: TODO (material, walls, infill).

## Bill of materials

| Item | Part | Notes |
|------|------|-------|
| Mainboard | BTT Manta E3EZ (STM32G0B1) | USB-to-CAN bridge for the whole bus |
| Host | TODO (config has a `cb1_temp` sensor, so BTT CB1?) | Runs Klipper, Moonraker, Mainsail, KlipperScreen |
| Toolhead board | BTT EBB42 v1.2 CAN (STM32G0B1) | Onboard TMC2209 (extruder) and ADXL345 |
| Probe | BTT Eddy Duo (RP2040), on CAN | Runs [eddy-ng](https://github.com/vvuk/eddy-ng); also the Z endstop |
| Screen | BTT HDMI5 | KlipperScreen |
| X/Y motors | BJ42D29-30V00 | Sensorless homing |
| Z motor | BJ42D22-44V26 | Single Z motor, 64:20 belt reduction, 8 mm lead |
| Extruder | TODO ("cyclops" in config), LDO 36STH20-1004AHG motor | `rotation_distance` 4.637 |
| Hotend | TODO | EPCOS 100K thermistor, max 320 °C, 0.6 mm nozzle |
| Linear rails | TODO (size, length, brand) | |
| CAN cable | TODO (gauge, length, connectors) | |
| Camera | TODO | Crowsnest, `/dev/video0`, 640x480 |
| Fasteners | TODO | |

## Wiring

TODO: mainboard ↔ EBB42 / Eddy CAN and power harness, screen, CAN termination.

Manta E3EZ pins in use (see `config/bigtreetech-manta-e3ez.cfg`): bed PB2 / PA3, chamber
thermistor PA4, filament sensor PC5, exhaust fan PA8, side fans PB11, LED PB10,
board fans PB14 (host temp) and PB15 (driver fan). On the EBB42: hotend fan PA0, part fan PA1.

## Firmware

Klipper v0.13.0-827 (`29d4ec2d6`) with eddy-ng (`30b7cc7`), Katapult v0.0.1-110 (`b0bf421`).
All three boards run Katapult. The EBB42 and Eddy are flashed over CAN; the Manta is
sent into Katapult over CAN and then flashed over USB.

| Board | MCU | App offset (bootloader) | Clock | Interface | CAN bitrate |
|-------|-----|-------------------------|-------|-----------|-------------|
| Manta E3EZ | STM32G0B1 | 8 KiB (`0x8002000`) | 8 MHz crystal | USB-to-CAN bridge: USB PA11/PA12, CAN PB12/PB13 | 1 Mbit/s |
| EBB42 v1.2 | STM32G0B1 | 8 KiB (`0x8002000`) | 8 MHz crystal | CAN PB0/PB1 | 1 Mbit/s |
| Eddy Duo | RP2040 | 16 KiB (`0x10004000`) | — | CAN RX gpio4 / TX gpio5 (low-level options) | 1 Mbit/s |

Full settings: `firmware/klipper-<board>.config`. Build one board:

```sh
cp firmware/klipper-ebb42.config ~/klipper/.config
cd ~/klipper && make olddefconfig && make clean && make
```

The Eddy build needs eddy-ng installed into the Klipper tree first (it adds
`src/sensor_ldc1612_ng.c` and patches `bed_mesh.py` and `src/Makefile`).

Katapult: `firmware/katapult-ebb42.config` (G0B1, 8 MHz, CAN PB0/PB1, 1 Mbit/s,
8 KiB app start, double-reset entry).
- TODO: Katapult config for the Manta (USB comms, 8 KiB) and for the Eddy (CAN gpio4/5, 16 KiB).
  These weren't saved on the printer.

## CAN bus setup

Host interface (`firmware/can0`, goes in `/etc/network/interfaces.d/can0`):

```
allow-hotplug can0
iface can0 can static
    bitrate 1000000
    up ip link set $IFACE txqueuelen 1024
```

The Manta shows up as a `gs_usb` adapter (1 Mbit/s, sample point 0.750).
Full `ip -details` output is in `firmware/mcu-info.txt`.

- **Termination:** TODO (which 120 Ω jumpers are fitted: Manta, EBB42, Eddy?).
- **UUIDs:** mcu `57456d3aa765`, ebb42 `1d389f1abfc1`, eddy `9f7570401d8b`. To find new
  boards, stop Klipper and run `~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0`.
- **Flashing:** with Klipper stopped, run
  `python3 ~/katapult/scripts/flashtool.py -i can0 -u <uuid> -f ~/klipper/out/klipper.bin`.
  Flash the EBB42 and Eddy first and the Manta last: while the bridge reboots into Katapult
  it leaves CAN and comes back over USB, taking the bus down with it.
  TODO: write down the exact Manta flashing commands.

## Klipper config

Entry point is `config/printer.cfg`. Board files: `bigtreetech-manta-e3ez.cfg`,
`bigtreetech-ebb-canbus-v1.2.cfg`, `eddy_ng.cfg`. `bigtreetech-eddy-duo.cfg` is the stock
BTT probe config, kept for reference but not included. `mainsail.cfg` comes from the
mainsail-config package and isn't in the repo.

- CoreXY, 600 mm/s, 8500 mm/s² accel. Travel X 4–227, Y 4–225, Z max 255.
- Sensorless X/Y homing (TMC2209 virtual endstops). Z homes on the Eddy at X115 Y115.
- Input shaper: MZV, X 64.6 Hz, Y 55.6 Hz, in the `SAVE_CONFIG` block (ADXL345 on the EBB42,
  Shake&Tune installed).
- X/Y motors at 1.3 A run current.
- Phase correction ([klipper-phase-correction](https://github.com/tetsu97/klipper-phase-correction))
  on `stepper_x` and `stepper_y`, with CoolStep off (`semin: 0`) as it requires. The calibrated
  profile is `config/phase_correction/profile.json`; Moonraker updates the plugin.
- TMC tuning: [klipper_tmc_autotune](https://github.com/andrewmcgr/klipper_tmc_autotune) with the motor models above.
- Eddy-NG: Y offset 21.42 mm, tap at a 140 °C nozzle, drive current 16, calibration v7
  (stored in the `SAVE_CONFIG` block of `printer.cfg`).
- Print start: slicer calls `START_PRINT BED_TEMP=.. EXTRUDER_TEMP=..`. That heats, soaks,
  taps, runs an adaptive rapid-scan mesh, loads the `CaliFlower` skew profile and does a
  Squiggly Purge. Options and slicer G-code are in `config/K1_PRINT_START.md`.

## Known issues / gotchas

- Don't put a digit right after the leading letters of a macro name (`_K1_FOO` runs as `_K1`).
- Eddy-NG updates can change the calibration format, so redo `PROBE_EDDY_NG_SETUP` afterwards.
  `PRINT_START` refuses to run on an old calibration.
- Moonraker trusts all private LAN ranges without login.
- TODO: anything else.

## License

TODO
