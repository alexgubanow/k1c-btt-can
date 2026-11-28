# K1Super updated - 2026-11-14

Completed after explicit user approval to flash and activate all three boards.
Trident was untouched by this task.

- Klipper host and Manta E3EZ, EBB42 and Eddy firmware: v0.13.0-827,
  source 29d4ec2d6d840ee839333306003a400da186d41d.
- Eddy-NG: 30b7cc7ad8355c4d265d3b618a3a70957a1da34c.
- Squiggly Purge installed and called by START_PRINT. LINE_PURGE remains an
  alias for compatibility. KAMP has subsequently been removed completely;
  standalone Smart Park and native adaptive meshing are active.
- Python core requirements unchanged. Plotly is now 5.24.1 per Eddy guidance;
  SciPy 1.15.3 supports the retained NumPy 2.2.2. Dependency checks pass.

Each old application region was read back before flashing. All new firmware
versions were verified directly by UUID, then again through the running host.
The Manta bridge used CAN-triggered internal USB Katapult; EBB42 and Eddy used
CAN Katapult. All bootloaders were preserved. CAN queue length remains 1024.

The complete staged configuration initialized successfully offline, and 26
purge/state/geometry checks passed. The file-output simulator's unsupported CAN
telemetry timer was skipped only in that isolated harness. Production code did
not receive that bypass. After activation, native CAN telemetry and all three
MCU connections were live. Klipper is ready with no configuration warnings.

The first preservation-check script compared macro names with the wrong case
and stopped after successful activation. The corrected check passed; no
firmware or configuration rollback was needed.

All existing motor/heater settings, probe geometry, global motion limits,
input shapers and saved meshes were preserved. Active Eddy tap current 16 is
now in the root saved block, preventing the previous include conflict. Old
descent-based tapping is explicitly retained. Skew, Smart Park, the 40 mm
pre-purge filament feed and optional temperature-specific mesh selection are
retained. Fresh adaptive meshing is now the default.

Stationary probe streaming produced **300 samples with 0 errors** and a
plausible coil frequency around **3.171 MHz**. Initial STATUS returned zero
because sampling had not started; the stream and subsequent status confirmed
actual sensor communication. No calibration, homing, tap, extrusion, heating
or other physical motion was run.

## Required before printing

Eddy-NG changed its calibration format from version 5 to version 7. The new
software intentionally rejects the old calibration. PRINT_START/START_PRINT
blocks printing until fresh calibration is saved. Existing calibration data
and meshes are retained in the backup; they were not relabeled or fabricated.

Follow the vendor's supervised setup. Run commands individually:

```gcode
G28 X Y
M190 S60
G90
G1 X115 Y115 F6000
PROBE_EDDY_NG_SETUP
```

Complete the paper test using TESTZ, then ACCEPT. After setup, follow the vendor
checks: a plausible PROBE_EDDY_NG_PROBE_STATIC result, supervised G28 Z, readings
close to the commanded height around Z=2, then SAVE_CONFIG. Recheck tap/first
layer Z before printing. Setup requires a clean nozzle and suitable build plate.
The script did not run these commands remotely.

Vendor instructions:
https://github.com/vvuk/eddy-ng/blob/main/docs/calibration.md

## Files and recovery

Current configuration additions: print-start.cfg, squiggly-purge.cfg and
smart-park.cfg. printer.cfg, eddy_ng.cfg and gcode_macro.cfg were updated.
KAMP_Settings.cfg, the KAMP symlink/repository and updater were removed after
the initial firmware deployment.

The staged print-start migration passed 57 offline workflow checks and 21
template compilations. START_PRINT retains its existing slicer parameters;
PRINT_START accepts BED/EXTRUDER too. A one-minute soak precedes the 140 C
Eddy tap and fresh adaptive rapid scan; final heating, CaliFlower skew,
40 mm refill and Squiggly Purge follow. SOAK=0 skips the wait; MESH=saved uses
the retained temperature profiles. Details: print-workflow/README.md.

Subsequent backups:
`/home/biqu/printer_data/config_backups/kamp-removal-20261114T101849Z/`
and `/home/biqu/printer_data/config_backups/k1-print-start-20261114T103254Z/`.

Backup on K1:
`/home/biqu/printer_data/config_backups/k1-klipper-eddy-squiggly-20261114T092357Z/`.

The backup includes original configs/KAMP files, source Git bundles and working
trees including local edits, original Python environment, firmware readbacks,
new firmware images/profiles, before/after state and verification records.
The firmware application readbacks are in firmware/readback/<board>/rollback.

Reusable build profiles and address-checked flashing helpers are installed at:
`/home/biqu/printer_data/firmware/k1/`.

Local verified review/recovery archives and final configuration mirror are in
the k1-update folder and audit. REVIEW.md describes the prepared change;
this file records the completed deployment and remaining physical calibration.

Sources:
- https://github.com/vvuk/eddy-ng/blob/main/docs/changes.md
- https://github.com/vvuk/eddy-ng/blob/main/docs/installation.md
- https://github.com/mjonuschat/voron-mods/tree/main/Squiggly%20Purge
