# Building HarkinianPad for iOS and iPadOS

These instructions build only `chrissotraidis/harkinianpad`. Shipwright,
libultraship, ZAPDTR, and OTRExporter are immutable submodule inputs. Modified
components retain upstream ancestry in dedicated maintained branches. The
[modernization record](MODERNIZATION.md) records pins, parity and remaining release qualification.

## Requirements

- macOS with Xcode and its command-line tools. Current source defaults to
  `DEPLOYMENT_TARGET=15.0` for Xcode 27. Preserved earlier builds used an iOS 14
  floor with Xcode 26.6, and CI explicitly selects 14.0 with its compatible
  toolchain. That historical qualification does not establish iOS 14 support
  for a new default build or new physical-device acceptance.
- CMake 3.26 or newer and Python 3.9 or newer; [Homebrew](https://brew.sh) can install CMake
- a legally acquired supported Ocarina of Time ROM for first-run extraction
- for physical-device installation: an Apple ID configured in Xcode, a unique
  bundle identifier, and a registered device

ROMs and ROM-derived archives belong only in ignored local storage such as
`ref/` or the app's Files-visible Documents folder. Never add them to Git or
an app/IPA bundle.

Install the current build prerequisites below. Port-resource generation now uses
only Python; the iOS app still requires Xcode. See
[portable resource generation](PORTABLE-RESOURCES.md) for that step and its limits.

```sh
brew install cmake
```

Current source generates port resources with Python and fetches the iOS
libraries through CMake. Desktop SDL2, GLEW, Ninja and pkg-config are no longer
player-build prerequisites. The current public release still uses its older
recipe, so PadMint players install the libraries listed in the
[README](../README.md#get-started).

## Clean-machine build

On another Mac, clone only HarkinianPad and optionally place one legally
acquired supported ROM under ignored `ref/`:

```sh
git clone https://github.com/chrissotraidis/harkinianpad.git
cd harkinianpad
cp "/path/to/your-supported-oot-rom.v64" ref/

scripts/build-ios.sh --simulator
```

The ROM is deliberately not a compile input. The wrapper fetches and verifies
every maintained submodule revision without replaying patches, generates the ROM-free port archive, and builds the complete app.
Keeping the ROM in `ref/` makes it available for later local import while
proving that it cannot leak into source control or the built product.

Use `scripts/build-ios.sh --device` for the unsigned device compile proof.
The individual commands below remain available for diagnosis and CI parity.
Builds emit stage timings and source identities. `sources.lock.json` is the pin
inventory; `scripts/verify-sources.py` checks the complete prepared trees before
configuration. Unknown local edits stop the build without resetting sources.
Preserve and inspect those edits; do not delete a checkout as a repair shortcut.

## Signed device build in one step

```sh
git clone https://github.com/chrissotraidis/harkinianpad.git
cd harkinianpad

# Simulator
scripts/build-ios.sh --simulator

# Physical iPhone or iPad
DEVELOPMENT_TEAM=ABCDE12345 \
BUNDLE_ID=com.yourname.harkinianpad \
scripts/build-ios.sh --device
```

Replace `ABCDE12345` with the 10-character team identifier shown in Xcode and
use a bundle identifier that belongs to you. The device app is written to:

```text
build-ios-soh/soh/Release-iphoneos/HarkinianPad.app
```

If Xcode needs to register the device or create a provisioning profile, open
`build-ios-soh/Ship.xcodeproj`, select the `soh` target and your device, then
choose your team under **Signing & Capabilities**.

Before publishing or sharing a build, follow the
[release checklist](RELEASE_CHECKLIST.md).

## Reproduce the source and app build

From the HarkinianPad repository root:

```sh
scripts/clone-sources.sh
scripts/generate-port-archive.sh
scripts/configure-ios.sh --soh
cmake --build build-ios-soh --target soh --config Release -- \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO \
  -destination generic/platform=iOS
scripts/write-build-provenance.py build-ios-soh/soh/Release-iphoneos/HarkinianPad.app
```

The unsigned device product is
`build-ios-soh/soh/Release-iphoneos/HarkinianPad.app`. It is a compile and
package-safety proof. It can be wrapped as a developer-preview IPA and
re-signed by the installer, but it is not directly installable on a standard
device.

## Controller regression and practical test suite

Native mod-import tests additionally require `brew install pkgconf libzip`.
These test dependencies are separate from the player app build. After an iOS
build, `scripts/test-mod-packs.sh` builds its small native StormLib dependency
and runs both ZIP and OTR fixtures; a missing fixture dependency is an error.

The controller owner is libultraship's SDL2 physical-device manager. Run the
focused slot/lifecycle regression after reproducing the pinned sources:

```sh
scripts/test-controller-reconnect.sh
```

It deterministically covers missed removal with held input, neutral input after
stale ownership is released, a sole return to player 1, an additional player 2,
two-controller preservation, foreground reconciliation, and deliberate device
disable/restore. The same script runs the touch-visibility regression: a
complete controller assigned to player 1 hides touch, while a player 2 or
menu-only controller does not, and Show Touch Controls restores touch with the
controller connected. The practical libultraship suite must use Debug because two
event-metadata tests intentionally depend on `_DEBUG`. This optional desktop
suite needs the desktop libraries that the player iOS build no longer uses:

```sh
brew install pkgconf sdl2 glew nlohmann-json libpng libzip \
  tinyxml2 libogg libvorbis opus opusfile sdl2_net
cmake -S sources/Shipwright -B build-host-tests \
  -DLUS_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build-host-tests --target lus_tests --parallel
build-host-tests/libultraship/tests/lus_tests
```

## Preview identity and version

HarkinianPad's app version is intentionally independent of the pinned
Shipwright source version. The defaults are:

| Field | Value |
|---|---|
| App version | `0.2.4` |
| Build number | `11` |
| Bundle identifier | `com.chrissotraidis.harkinianpad` |

For a later preview, increment the build number without changing the app
version:

```sh
HARKINIANPAD_BUILD_NUMBER=8 scripts/build-ios.sh --device
```

Use `HARKINIANPAD_VERSION` only for a deliberate app-version change. It must
have numeric `major.minor.patch` form, and the build number must be a positive
integer. Keep the bundle identifier stable so a re-signed update can preserve
the existing app container.

To build the arm64 Simulator product:

```sh
IOS_PLATFORM=SIMULATORARM64 scripts/configure-ios.sh --soh
cmake --build build-ios-soh-sim --target soh --config Release
```

Install that `.app` through Xcode or `simctl`. On first launch, use the
in-app instructions to place your ROM in
`On My iPhone > HarkinianPad` or `On My iPad > HarkinianPad`, then choose
**Rescan**. Leave HarkinianPad open while using Files. The generated
`oot.o2r` stays in the app container and is not part of the build.

## Sign for a physical device

First find the 10-character development-team identifier shown for your Apple
ID in Xcode. Choose a bundle identifier you control, then regenerate and build:

```sh
DEVELOPMENT_TEAM=ABCDE12345 \
BUNDLE_ID=com.yourname.harkinianpad \
scripts/configure-ios.sh --soh

cmake --build build-ios-soh --target soh --config Release -- \
  -destination generic/platform=iOS
scripts/write-build-provenance.py build-ios-soh/soh/Release-iphoneos/HarkinianPad.app
```

If automatic signing needs to register the device or create a profile, open
`build-ios-soh/Ship.xcodeproj` in Xcode, select the `soh` scheme and your
device, confirm the team under Signing & Capabilities, and build once. A free
personal team is suitable for local testing but has shorter provisioning
validity; paid-team distribution and TestFlight have separate Apple
requirements.

To create the unsigned developer-preview IPA:

```sh
scripts/package-ios.sh
```

The default output is
`artifacts/HarkinianPad-0.2.4-preview.11-unsigned.ipa`. It is deliberately
unsigned so AltStore Classic or another compatible personal-signing tool can
re-sign it for the installer's device.

This is a personal build, not a public download. CI still compiles and audits
the package, but does not upload the full app as a workflow artifact. Passing
the structure or signing checks is not publication clearance.

For a local app that was already signed by Xcode, require valid signing and an
embedded provisioning profile:

```sh
REQUIRE_SIGNED=1 scripts/package-ios.sh
```

`build-ios.sh` writes the provenance sidecar automatically. When building
manually in Xcode, run `scripts/write-build-provenance.py` against the exact
just-built app before packaging; never use it to relabel an old binary. The
sidecar stays outside the signed app and is included at the IPA root as
`BUILD_PROVENANCE.json`. Packaging checks source and executable identity.

Both modes refuse stale/missing provenance, Simulator products, stale signing material, ROMs,
ROM-derived `oot*.o2r`/`.otr` data, or a `soh.o2r` containing prohibited
inputs. The script writes an ignored IPA under `artifacts/` and prints its
bundle identifier, version, build number, and SHA-256.

Install the signed `.app` from Xcode's Devices and Simulators window, or the
signed IPA with a compatible personal-signing/sideload tool. TestFlight,
AltStore PAL, and SideStore are distinct distribution paths with their own
account, region, review, and provisioning constraints; a successful local
build does not prove any of them.

For your locally generated IPA, follow [`INSTALL_IPA.md`](INSTALL_IPA.md).
Current releases provide a PadMint recipe, not a public IPA. Keep the completed
personal build private; a locally signed IPA also contains provisioning material.

## Touch and controller playtest

HarkinianPad starts with a lower-half, low-grip touch layout. The left rail has
a separate four-button D-pad and a low control stick. The right rail has
Start/R, L directly below R, an A/B/Z cluster, a menu button, and a separate
four-button C diamond. Z remains beside A/B for right-thumb use while moving.
Empty overlay space passes through to the game and menus. Open the menu
with **•••**; the gameplay overlay disappears while the menu is visible and
returns when the menu closes. Turn it off or back on entirely under
**Settings > Controls > Touch Controls**.

**Auto-hide Touch Controls with Controller** (on unless you saved a different
choice) hides the gameplay overlay while a controller with a stick, A/B/X/Y and
Start is assigned to player 1, and restores it when that controller leaves.
`•••` stays available. While the controls are hidden, **Settings > Controls >
Show Touch Controls** brings them back at once. It also clears a manual hide
and turns auto-hide off until you turn it on again.
Simulator builds do not auto-hide: the Simulator always presents its own
wireless MFi controller named "Gamepad", even with nothing attached to the Mac,
so auto-hide can only be checked on a physical iPhone or iPad. The app logs
`[HarkinianPad] player 1 gameplay controller connected` (or `not connected`)
whenever that state changes.

The default controller keeps the proven SDL input path and uses native A, B,
and C HUD artwork over transparent UIKit touch targets. Choose **Customize
Touch Layout** to move, resize, or hide individual controls; phone and tablet
overrides are stored separately. Holding Z for 0.5 seconds latches it with a
haptic confirmation so the left thumb can return to the stick. Tap Z again to
release it.

The accepted physical iPhone and iPad layouts are the built-in defaults.
Enable **Legacy Fixed Touch Controls** to restore the previous
non-customizable UIKit controller and disable native HUD artwork and the Z
latch. See
[`customizable-touch-controls.md`](customizable-touch-controls.md) for the
layout and persistence contract.

The basic touch bridge reuses the existing bindings:

| Touch control | Binding |
|---|---|
| Stick | W/A/S/D, including diagonals |
| D-pad | T/G/F/H |
| A / B | X / C |
| L / Z / R | E / Z / R |
| Start | Space or Return |
| C buttons | Arrow keys |
| Menu | Escape |

The touch stick is an eight-way testing control, not a replacement for the
analog precision of a physical controller. On a physical iPhone or iPad, pair
an MFi, Xbox, PlayStation, or other iOS-supported extended-gamepad controller
in Settings before launching the app. For a Simulator-only check, connect the
controller to the Mac and choose **I/O > Input > Send Game Controller to
Device** in Simulator.

For keyboard and pointing-device testing, the default mappings are:

| Device input | N64 action |
|---|---|
| W/A/S/D | Control stick |
| X / C / Z | A / B / Z |
| Space or Return | Start |
| Arrow keys | C buttons |
| Primary / secondary / middle click | A / B / Z |

On an installation that already wrote an older controller configuration,
expand Keyboard or Mouse under **Settings > Controls** and choose
**Set Defaults** once. Trackpad/mouse input complements the keyboard; it does
not replace movement input.

At the title screen, test the touch layout and then the controller separately.
Confirm that:

1. Start opens file select, A accepts, B cancels, and the stick navigates.
   Confirm the D-pad and C buttons emit their mapped inputs in gameplay or the
   input viewer.
2. Disabling **Touch Controls** removes the overlay immediately; enabling it
   restores the overlay without restarting. With it disabled, **Show Touch
   Controls** appears and restores working controls in one step.
3. Enable **Touch Control Transparency**, confirm the opacity slider appears,
   and test 25%, 50%, and 100%. The UIKit controls and gameplay-native A/B/C
   artwork should change together while their touch targets remain unchanged.
   Confirm the value persists after relaunch and the layout editor remains
   fully opaque.
4. Confirm the native A/B/C graphics move with their touch targets during
   gameplay—including the compact iPhone arrangement—and the visible UIKit
   buttons return on title, file-select, and pause screens.
5. Opening the menu hides every gameplay control, and closing it restores the
   overlay only when **Touch Controls** is enabled.
6. Open **Customize Touch Layout** and confirm the editor can select, move,
   resize, hide/show, reset, and save controls without
   changing the other device class's profile. Confirm the stick cannot be
   hidden and `•••` returns after Done. In gameplay, hold Z for 0.5 seconds:
   confirm one haptic pulse, a persistent blue Z fill, simultaneous stick
   movement while Z remains held, and release on the next Z tap. Also confirm
   opening the menu or backgrounding the app clears the latch. Enable
   **Legacy Fixed Touch Controls** and confirm the previous fixed UIKit layout
   returns and the editor is unavailable.
7. A save can be created or selected and Link can be controlled in active
   gameplay for at least ten minutes.
8. Test Bluetooth disconnect/reconnect and natural sleep/wake both while the
   game remains active and after a background/foreground cycle. Held buttons,
   triggers, and sticks must become neutral while disconnected, and the touch
   overlay should return or hide according to the connected-controller state.
   With the controller connected, **Show Touch Controls** must restore working
   touch input without changing the controller's player slot, and turning
   auto-hide back on must hide touch again at once.
9. Test wired disconnect/reconnect separately when the controller supports it.
10. Exercise the full mapping and confirm a sole return keeps player 1. With
   two controllers, disconnect or sleep either one and confirm the other keeps
   its player slot and the return uses the original/free slot.
11. Rumble and motion input are recorded as supported, unsupported, or not
   exposed for the exact controller model; do not infer either capability
   from the extended-gamepad declaration.

Record the controller model, connection type, device model, OS version, and
each observed result in [`remaining-work.md`](remaining-work.md). A controller
forwarded through Simulator is useful diagnostic evidence, but only the
physical-device replay closes the M4 acceptance gate.

Keyboard and pointing-device input remain diagnostic conveniences rather than
substitutes for the physical-controller acceptance test.

## Required device acceptance checks

Do not call the port complete until the physical-device gates in
[`remaining-work.md`](remaining-work.md) pass:

1. Import and extract the ROM entirely through Files on the device.
2. Play with an MFi/Bluetooth controller and check navigation, gameplay,
   reconnect, rumble, and gyro where supported.
3. Repeatedly background/foreground active gameplay, then verify settings and
   an immediate pre-background save after termination and cold relaunch.
4. Exercise speaker, headphones/Bluetooth, and a real audio interruption.
5. Re-run `REQUIRE_SIGNED=1 scripts/package-ios.sh`, install the result, and
   record the bundle ID, version, device/OS, archive hash, and observed result.

## Reproducible and ROM-free

```mermaid
flowchart LR
    A["HarkinianPad scripts"] --> B["Pinned maintained source"]
    B --> C["Committed iOS integration"]
    C --> D["iOS app or unsigned preview IPA"]
    E["Your supported ROM"] --> F["Files-visible app folder"]
    D --> G["Local extraction"]
    F --> G
    G --> H["Local oot.o2r and gameplay"]
```

The compile never reads your ROM. `scripts/build-ios.sh` fetches exact maintained
submodule commits, verifies their contents and modes, generates
Shipwright's ROM-free `soh.o2r`, and builds the app. Your ROM is introduced
only after installation.

Releases publish no IPA. The packaging step is for your own local builds.
CI compiles and checks the package without uploading a downloadable full app.
An unsigned or ROM-free package is not automatically cleared for publication.
The audit rejects Simulator products, stale signing material, original ROMs,
ROM-derived `oot*.o2r`/`.otr` files, and prohibited game data. Your local IPA
is an unsigned, self-signable package, not a public download, App Store or
TestFlight artifact. It does not currently carry a standalone Apple privacy
manifest, which remains an official-store distribution gate.

## Project map

| Path | Purpose |
|---|---|
| [`scripts/build-ios.sh`](../scripts/build-ios.sh) | Complete Simulator or device build |
| [`scripts/package-ios.sh`](../scripts/package-ios.sh) | Unsigned/signed IPA and game-data audit |
| [`scripts/check-repo-safety.sh`](../scripts/check-repo-safety.sh) | Fast tracked-asset, history, patch, script, and documentation gate |
| [`patches/`](../patches/) | Historical Preview 5 patch mapping; not used by normal builds |
| [`docs/BUILDING.md`](BUILDING.md) | Full build, signing, installation, and testing guide |
| [`docs/INSTALL_IPA.md`](INSTALL_IPA.md) | Developer-preview IPA installation with AltStore Classic |
| [`docs/RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md) | Source and IPA publication gates |
| [`docs/CONTROLS.md`](CONTROLS.md) | Player-facing touch and controller behavior |
| [`docs/touch-controls-design.md`](touch-controls-design.md) | Touch layout and input contract |
| [`docs/native-hud-touch-experiment.md`](native-hud-touch-experiment.md) | Native HUD touch implementation history and physical test log |
| [`docs/customizable-touch-controls.md`](customizable-touch-controls.md) | Default movable/resizable touch controls and legacy fallback |
| [`docs/remaining-work.md`](remaining-work.md) | Evidence ledger and remaining gates |
| [`ref/`](../ref/) | Ignored local reference area; only its safety README is tracked |

Build directories, artifacts, ROMs, and ROM-derived
archives are ignored and must never be committed.
