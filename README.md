# k1c-btt-can

Converting a Creality K1C to BTT electronics over CAN bus: linear rails, BTT mainboard
and EBB42 toolhead board, BTT Eddy probe, BTT HDMI5 screen. Stock Creality firmware
and boards are gone; everything runs mainline Klipper.

> **Status:** work in progress. Sections marked TODO are being filled in.

## Repository layout

| Path | Contents |
|------|----------|
| `config/` | Klipper / Moonraker config for the converted printer *(TODO: dump from printer)* |
| `firmware/` | Klipper + Katapult build settings (`.config`) for each board *(TODO)* |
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

TODO: mainboard, EBB42, Eddy, HDMI5, host SBC, rails, CAN cable, fasteners.

## Wiring

TODO: mainboard ↔ EBB42 CAN/power harness, Eddy, screen, CAN termination (120 Ω jumpers).

## Firmware

TODO: per board — MCU, bootloader offset, clock, communication interface (USB-to-CAN bridge
on the mainboard / CAN on the EBB42), CAN bitrate. Exact `menuconfig` settings in `firmware/`.

## CAN bus setup

TODO: host `can0` interface (bitrate, txqueuelen), flashing via Katapult, querying UUIDs.

## Klipper config

TODO: see `config/`. Notes on Eddy calibration, input shaper and belt tuning.

## Known issues / gotchas

TODO

## License

TODO
