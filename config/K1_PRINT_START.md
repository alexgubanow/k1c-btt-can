# K1Super print workflow

Installed on k1super.local on 2026-11-14. This adapts the staged workflow from
[A Better Print Start Macro](https://abetterprintstartmacro.com/) to this K1's
single Z motor, Eddy-NG and existing custom functions.

Default sequence: clear previous compensation, heat bed and preheat nozzle,
home, Smart Park, wait for bed temperature, soak for one minute, wait for
140 C nozzle temperature, Eddy tap at X115 Y115, fresh adaptive rapid-scan
mesh, Smart Park, final nozzle temperature, load CaliFlower skew correction,
40 mm relative filament refill, Squiggly Purge, print.

The fresh mesh covers the objects plus a 10 mm margin, within the configured
probe area. Enable **Label objects** in the slicer and re-slice. Moonraker's
object processing is already enabled. Without object definitions the scan
uses the configured full mesh area.

Existing slicer calls still work:

```gcode
START_PRINT BED_TEMP=60 EXTRUDER_TEMP=220
```

The equivalent new spelling is `PRINT_START BED=60 EXTRUDER=220`.
Use `END_PRINT` or its new alias `PRINT_END` at the end.

For OrcaSlicer, machine start G-code:

```gcode
M104 S0
M140 S0
START_PRINT BED_TEMP={bed_temperature_initial_layer_single} EXTRUDER_TEMP={first_layer_temperature[initial_extruder]}
```

These zero-temperature commands tell the slicer that the macro handles the
temperature waits. End G-code: `END_PRINT`.

Options can be appended to either start command:

| Parameter | Default | Behavior |
|---|---|---|
| `SOAK` | `60` | Seconds after the bed reaches temperature; `SOAK=0` skips it |
| `CHAMBER` | `0` | Optional chamber sensor temperature wait; zero skips it |
| `MESH` | `adaptive` | `adaptive`, `full`, `saved`, or `none` |
| `MARGIN` | `10` | Adaptive mesh margin in mm |
| `PRIME` | `1` | Refill and Squiggly Purge; zero requires separate priming |

`_KSUPER_PURGE_PLAN` places the purge line against each object's real outline
(its `EXCLUDE_OBJECT` polygon), not its bounding box, so the free corners
beside a non-rectangular part can take it. It tries the front, back, left and
right edges with the full `purge_length` (100 mm), then shorter lines in 10 mm
steps down to `purge_min_length` (50 mm), and reports when it shortens the line.
Each candidate strip covers the squiggle, the 5 mm exit move and `purge_margin`.
If nothing fits at `purge_margin` (10 mm), the whole search repeats at
`purge_min_margin` (4 mm) and the console says so. Outlines exclude skirt and brim.
A 60 mm line still holds the full 15 mm Squiggly purge. Only when no strip of at
least `purge_min_length` is clear does it stop and ask for `PRIME=0`.

`MESH=saved` preserves the old temperature selection: 85 C and above uses
`mesh_at_85c`; 50 through 84 C uses `mesh_at_<integer temperature>c`; below
50 C leaves the mesh cleared. Missing requested profiles stop before heating.
All saved profiles remain available. Recheck their suitability after the new
Eddy calibration; fresh adaptive meshing is the default.

Defaults are in `_KSUPER_START_SETTINGS` in `print-start.cfg`. The old 140 C tap,
`TARGET_Z=-0.500`, 40 mm pre-purge feed and CaliFlower profile are retained.
The feed explicitly uses relative extrusion and restores extrusion mode.
Side/part cooling during nozzle cooldown now uses Klipper's valid `SPEED=1`.
Existing fan routing, pause/resume, filament change/load/unload, end and cancel
parking and retraction are retained. End and cancel additionally clear the mesh.
All hardware settings and the entire SAVE_CONFIG block were preserved.

KAMP has been removed, including its updater, repository and configuration
symlink. `smart-park.cfg` supplies standalone parking; native Klipper adaptive
meshing and `squiggly-purge.cfg` supply the remaining functions.

**Before printing:** Eddy still has the previous version-5 calibration. The
updated plugin requires fresh setup and saved calibration. PRINT_START blocks
before heating or motion until that is complete. Follow the supervised
[Eddy-NG calibration procedure](https://github.com/vvuk/eddy-ng/blob/main/docs/calibration.md)
and the local `K1_UPDATE.md` notes. No setup or motion was run remotely.

Validation: 21 macro templates compiled under the printer's own Python/Jinja
environment; 57 offline workflow checks passed, including extrusion modes,
hot/cold starts, mesh modes, parameter errors, calibration guards, bounds and
purge clearance. Klipper reloaded ready with no configuration warnings.
These checks do not replace a supervised first print.

Full pre-change backup on the printer:
`/home/biqu/printer_data/config_backups/k1-print-start-20261114T103254Z/`.
Verified local recovery: `audit/k1-print-start-20261114T103254Z.tar.gz`.
The independent KAMP removal backup is
`/home/biqu/printer_data/config_backups/kamp-removal-20261114T101849Z/`.

References: [Eddy printing](https://github.com/vvuk/eddy-ng/blob/main/docs/printing.md),
[adaptive meshing](https://www.klipper3d.org/Bed_Mesh.html#adaptive-meshes),
[skew ordering](https://www.klipper3d.org/Skew_Correction.html).

## 2026-11-18 fixes

- Helper macros renamed `_K1_*` -> `_KSUPER_*`. Klipper splits a command name at
  letters-then-digits, so `_K1_PURGE_PLAN` ran as the unknown command `_K1`:
  purge plan, refill and Squiggly Purge had never executed. **Never put a digit
  after the leading letters of a macro name.**
- After homing the head always waits over the tap point (bed centre, Z10, side
  fans airflow) for bed heat, soak and nozzle cool/heat to touch_temp
  (`_KSUPER_PRE_TAP_PARK`, `pre_tap_park_z`). SMART_PARK runs only after tap and mesh.
- `T0`..`T3` record the slicer filament (`_TOOL_STATE`); PRINT_START resets it.
  `M600` skips only the slicer initial-load call (printing, no T yet, no layer yet).
- Backup: `config_backups/fix-k1-names-20261118T121716Z/`.
