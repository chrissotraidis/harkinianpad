# HarkinianPad controls

The player overview is in the [README](../README.md). The touch layout contract
is in [touch-controls-design.md](touch-controls-design.md), and the full
playtest steps are in [BUILDING.md](BUILDING.md#touch-and-controller-playtest).

## Touch controls

HarkinianPad selects a landscape layout for the current device class:

- **Left:** a separate D-pad, the control stick, and Z within left-thumb reach.
- **Right:** Start/R/L, the native A/B/C HUD controls, and their transparent
  UIKit touch targets.
- **Menu:** the small `•••` button remains available even when gameplay touch
  controls are disabled.
- **Toggle:** use **Settings → Controls → Touch Controls** to hide or restore
  the gameplay overlay.
- **Transparency:** enable **Touch Control Transparency** to reveal a 25%–100%
  opacity slider. This is off by default and does not change touch targets.
- **Customize:** choose **Customize Touch Layout** to move, resize, or hide
  controls in separate phone and tablet layouts.
- **Fallback:** enable **Legacy Fixed Touch Controls** to use the previous
  non-customizable UIKit controller.

Opening the menu hides the gameplay controls so the settings interface remains
usable. Closing it restores the controls only when Touch Controls is enabled.

| Touch control | Shipwright binding |
|---|---|
| Control stick | W/A/S/D, including diagonals |
| D-pad | T/G/F/H |
| A / B | X / C |
| L / Z / R | E / Z / R |
| Start | Space or Return |
| C buttons | Arrow keys |
| Menu | Escape |

The touch stick is currently an eight-way control. A physical controller
remains the preferred option for full analog precision.

## Physical controllers

HarkinianPad uses libultraship's SDL2 controller manager. It reconciles the
currently attached controllers at startup, controller add/remove/remap events,
foreground resume, and a bounded active check. A valid controller keeps its
player slot. A stale controller is closed and releases its slot and held input.
A sole returning controller reclaims player 1, and an additional controller
uses the next free slot without displacing player 1. Existing mappings remain
in Shipwright's controller configuration.

These guarantees are covered by deterministic fake-controller tests and the
startup/foreground path has executed on the physical iPad. That evidence is
separate from hands-on controller acceptance: no Bluetooth, wired,
natural-sleep, full-mapping, or two-controller scenario is claimed as passed
until it is exercised with that hardware.
