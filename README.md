# HarkinianPad

<p align="center">
  <img src="assets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="HarkinianPad app icon: a blue ocarina">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="Ship of Harkinian source port" src="https://img.shields.io/badge/game%20code-Ship%20of%20Harkinian%20source%20port-FF9F0A">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build HarkinianPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord community" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**The Legend of Zelda: Ocarina of Time on iPhone and iPad, through the Ship of Harkinian source port with native Metal rendering.**
HarkinianPad brings touch controls, Files-based setup and support for
keyboards, pointing devices and iOS game controllers to Ocarina of Time. Supply
your own supported copy of the game.

HarkinianPad packages the full [Ship of Harkinian](https://github.com/HarbourMasters/Shipwright)
source port by Harbour Masters as a native iOS and iPadOS app. Version 0.2.5
integrates Ship of Harkinian 9.3.1. It renders through Metal, imports your ROM
through Files, and has a landscape touch controller that can hide whenever a
physical controller is connected. This repository holds the mobile integration
and pinned build scripts. The maintained forks and pins are in
[sources.lock.json](sources.lock.json), and the
[source-maintenance qualification](docs/MODERNIZATION.md) records what remains
to qualify. It contains no Ocarina of Time, ROM or playable ROM-derived archive.

> [!NOTE]
> **AI disclosure:** HarkinianPad uses substantial AI assistance for code,
> tests, documentation, debugging and maintenance. Some support replies and
> maintenance tasks are automated. There is no audited percentage of
> AI-generated code. Build, test and device records describe what was checked.
> This disclosure concerns HarkinianPad's workflow, not the authorship of its
> upstream projects.

<a id="get-started"></a>
## Get HarkinianPad

Releases publish no app. HarkinianPad is compiled from the Ship of Harkinian
decompilation, so each release holds only a PadMint recipe and checksums, and
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
supported Ocarina of Time ROM, and AltStore Classic, SideStore or Sideloadly.
The current public release needs these build libraries. Its recipe checks the
build tools but doesn't check these libraries before compiling, so install them
first. Once, in Terminal:

```sh
brew install cmake ninja pkgconf sdl2 glew nlohmann-json libpng libzip \
  tinyxml2 libogg libvorbis opus opusfile sdl2_net
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose HarkinianPad. PadMint builds the app from this repository's
   [latest release](https://github.com/chrissotraidis/harkinianpad/releases/latest)
   (about 15 minutes) and saves `HarkinianPad-0.2.5-preview.12-unsigned.ipa` in
   your Downloads folder.
3. Install the IPA with your sideloading tool. The
   [AltStore Classic guide](docs/INSTALL_IPA.md) walks through it. Then add your
   ROM as described under [First launch](#first-launch).

Releases publish no IPA, so keep the IPA you made for yourself.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's GitHub Cloud Build steps](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed).

**Updating:** run PadMint again for the newer release and install the new copy
over the old one with the same tool and Apple ID, and your saves stay. Don't
delete HarkinianPad first. Back up the HarkinianPad folder in Files before an
update.

### First launch

HarkinianPad never downloads or bundles game data.

1. Launch HarkinianPad once so iOS creates its Files-visible folder.
2. Open **Files → On My iPad → HarkinianPad**. This is the app's
   `Documents` folder. In LiveContainer, open HarkinianPad's container and use
   its `Documents` folder, not `SystemData`.
3. Move your supported Ocarina of Time ROM into that folder.
4. Return to HarkinianPad and select **Rescan**.
5. Leave the app open while it creates the local `oot.o2r` archive.
6. Press the on-screen Start button or Start on a connected controller.

The original ROM and generated archive stay inside the app container. They
are ignored by Git and rejected by the repository's package audit.

## Current status

HarkinianPad 0.2.5 (build 12) is the current release, on Ship of Harkinian
9.3.1. It adds the verified patch queue against upstream Shipwright,
libultraship and ZAPDTR ([#28](https://github.com/chrissotraidis/harkinianpad/pull/28))
and documents where to find the app's log and crash reports ([#46](https://github.com/chrissotraidis/harkinianpad/pull/46)).
In November 2026, 0.2.4 was installed over the previous build on an iPad Pro,
with saves kept, and played on a 1280×720 TV with a controller.

Earlier development builds were signed, installed and played on a 12.9-inch
iPad Pro (6th generation) running iPadOS 26.5.2. Files import, on-device archive
loading, touch gameplay, save loading, the settings menu and in-place app
updates all passed on that hardware. The 9.3.1 update was also played on the
maintainer's iPhone 14 through graveyard and tomb transitions and the Sun's
Song sequence ([qualification](docs/SHIPWRIGHT_9_3_1.md)).

| Area | Current result |
|---|---|
| Native app | Current source defaults to arm64 iOS/iPadOS 15+. Preserved earlier builds used 14+ |
| Rendering | Metal rendering works in Simulator and on physical iPad |
| Game setup | Files-visible ROM import and local `oot.o2r` loading work |
| Touch | Stick, D-pad, A/B/Z, C buttons, shoulders, Start, and persistent menu access |
| Saves | File creation and loading, and in-place app updates preserving Documents data |
| Input options | Touch, keyboard, mouse/trackpad, and reconciled SDL2 controller slots |
| Packaging | ROM and game-data exclusions and signed-package checks are built into the scripts |

Still open:

- Headphone, Bluetooth and audio-interruption recovery need a complete device
  matrix. Speaker audio has been heard during repeated iPad playtests.
- Controller sleep and reconnect have deterministic regression coverage and
  physical-iPad foreground proof. Hands-on Bluetooth, wired, natural-sleep,
  mapping, rumble, motion and two-controller acceptance remain open.
- Mod packs have Simulator startup validation, and physical-device gameplay
  with them hasn't been verified.
- [Issue #22](https://github.com/chrissotraidis/harkinianpad/issues/22) on the
  affected iPhone isn't confirmed resolved.

There is no App Store or TestFlight build. See the
[evidence ledger and remaining work](docs/remaining-work.md).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public IPA. HarkinianPad is compiled from the Ship of Harkinian
decompilation, so PadMint builds your own on an Apple Silicon Mac or on GitHub's
free Mac. See [Get HarkinianPad](#get-started).

</details>

<details>
<summary><strong>Does this repository include Ocarina of Time?</strong></summary>

No. You must provide your own legally acquired supported ROM. Do not open
issues requesting game data or download links.

</details>

<details>
<summary><strong>Can it play Majora's Mask or other N64 games?</strong></summary>

No. HarkinianPad is a native source-port integration of Ocarina of Time and
can't run other Nintendo 64 games. Majora's Mask runs on a separate port,
[2 Ship 2 Harkinian](https://github.com/HarbourMasters/2ship2harkinian), which
this app doesn't include, so a Majora's Mask ROM can't be substituted for
Ocarina of Time data.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

The left side has the control stick, a separate D-pad and Z. The right side has
Start, R, L, A, B and the C buttons. The small `•••` menu button stays
available even when gameplay touch controls are off. **Settings → Controls**
lets you turn **Touch Controls** off and on, set **Touch Control Transparency**,
and choose **Customize Touch Layout** to move, resize or hide controls in
separate phone and tablet layouts. The touch stick is an eight-way control, so a
physical controller gives full analog precision. See the
[controls guide](docs/CONTROLS.md).

</details>

<details>
<summary><strong>Does it support controllers?</strong></summary>

Yes. Ship of Harkinian's SDL controller mappings are built in for
iOS-compatible controllers, and a connected controller can hide the touch
overlay. **Settings → Controls → Show Touch Controls** brings it back.
Reconnect, rumble and motion support still need model-specific verification.

</details>

<details>
<summary><strong>Does audio work?</strong></summary>

Yes. Audio has been heard during repeated physical-iPad gameplay sessions.
Headphone, Bluetooth and interruption recovery remain additional hardware
checks.

</details>

<details>
<summary><strong>Can I use mod packs and randomizers?</strong></summary>

**Settings → Mod Menu → Import Packs from Files** imports Ship of Harkinian
`.o2r` and `.otr` packs, or ZIP bundles of them, and lets you enable and order
each pack. See [pack formats, creator links and tested limits](docs/MOD_SUPPORT.md).

</details>

<details>
<summary><strong>Is this an App Store, TestFlight or AltStore PAL release?</strong></summary>

No. PadMint makes an unsigned IPA for personal re-signing. It isn't an AltStore
PAL release, and installing AltStore Classic through PAL doesn't remove
Classic's need for AltServer on a Mac or Windows PC. App Store, TestFlight,
AltStore PAL and SideStore distribution have different signing, review,
account and regional requirements. See [install options](docs/INSTALL_IPA.md#install-options).

</details>

## Report a problem

Use the [bug report form](https://github.com/chrissotraidis/harkinianpad/issues/new/choose)
for reproducible gameplay or platform defects. Include your device and OS
version, the HarkinianPad version and build, your sideloading tool, and the
steps that led to the problem. Report credential, archive-handling or
code-execution risks privately, as described in [Security](SECURITY.md).

Two files show what happened:

- **The game's log:** in the Files app, open **On My iPhone** (or **On My
  iPad**) **→ HarkinianPad → logs** and attach **Ship of Harkinian.log**.
  It keeps earlier sessions too, so the crashed one is still there after you
  reopen the game.
- **After a crash:** iOS keeps a crash report in **Settings → Privacy &
  Security → Analytics & Improvements → Analytics Data**. Attach the newest
  entry with HarkinianPad's name.

Never attach or request game data. That includes ROMs, `oot.o2r` archives,
saves, certificates and provisioning profiles.

## Build and contribute

Development uses a Mac with Xcode, CMake 3.26 or newer and Python 3.9 or newer.
The compile never reads your ROM. In a clean checkout:

```sh
scripts/check-repo-safety.sh
scripts/build-ios.sh --simulator
```

Signed device builds, packaging, the controller test suite and the project map
are in the build instructions.

[Build instructions](docs/BUILDING.md) · [Contribution guide](CONTRIBUTING.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) ·
[Source maintenance](docs/MODERNIZATION.md) · [Remaining work](docs/remaining-work.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for HarkinianPad and its sibling projects, such as KartPad, BlueWake
and MeleePad. Ask about setup, building with PadMint and installing, share how
it runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/harkinianpad/issues)
with your device, its OS version and the steps that led to it.

## License

Each upstream component retains its own license and copyright. Libultraship,
Torch, SDL and their dependencies carry their respective licenses.
HarkinianPad's own integration code, scripts, documentation, artwork and
original patch content are released under the [MIT License](LICENSE).

The pinned Shipwright tree also has no top-level license. Shipwright's official
[modding guide](https://github.com/HarbourMasters/Shipwright/blob/da4e6dc3321bda48a313b162261156580bc376f4/docs/MODDING.md)
documents public forks, modifications and distributable builds, and the free,
ROM-free HarkinianPad recipe follows that community modding model. See the
[rights and licensing boundary](RIGHTS_AND_LICENSES.md) and the
[modernization record](docs/MODERNIZATION.md).

HarkinianPad builds on Ship of Harkinian, libultraship, Torch (previously
ZAPDTR/OTRExporter), the Ocarina of Time decompilation project, SDL and their
contributors. All projects, copyrights and trademarks belong to their
respective owners.

## Legal

HarkinianPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo or Harbour Masters. The Legend of Zelda:
Ocarina of Time and related names and marks are trademarks of Nintendo (and
their respective owners). This repository contains no game data, ROMs, or
extracted assets. To use it, you need your own legally obtained copy of the
game, and you build it yourself on your own machine. Please don't share game
files or builds made from them.
