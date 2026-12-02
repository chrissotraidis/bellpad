# BellPad

<p align="center">
  <img src="apple/ios/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="BellPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 17+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-17%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS" src="https://img.shields.io/badge/macOS-Apple%20Silicon-0A84FF?logo=apple">
  <img alt="Metal through Aurora" src="https://img.shields.io/badge/renderer-Metal%20via%20Aurora-5E5CE6">
  <img alt="Native source port" src="https://img.shields.io/badge/game%20code-native%20source%20port-FF9F0A">
  <img alt="Experimental" src="https://img.shields.io/badge/status-experimental-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build BellPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://github.com/chrissotraidis/bellpad/actions/workflows/source-release.yml"><img alt="BellPad source release checks" src="https://github.com/chrissotraidis/bellpad/actions/workflows/source-release.yml/badge.svg"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the BellPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Animal Crossing on iPhone, iPad and Apple Silicon Mac, as a native source port.**
BellPad brings Metal rendering, touch controls, Files-based game-data import
and Dolphin-compatible saves to the original US release of Animal Crossing for
Nintendo GameCube. It runs a 64-bit, reverse-engineered game core, so it needs
no emulator. Supply your own game data.

BellPad's game foundation is [birabittoh/ACGC-PC-Port](https://github.com/birabittoh/ACGC-PC-Port),
based on [FlyingMeta’s PC port](https://github.com/flyngmt/ACGC-PC-Port) and
[ACreTeam/ac-decomp](https://github.com/ACreTeam/ac-decomp). It renders through
[Aurora](https://github.com/encounter/aurora), SDL3 and Dawn. BellPad contributes
the Apple integration, native import, input and save handling, and
compatibility fixes. Read the scoped [legal and clean-room boundary](docs/LEGAL.md)
before using or contributing to the project.

> [!NOTE]
> **AI disclosure:** BellPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns BellPad's workflow, not the authorship of its upstream projects.

## Get BellPad

Releases publish no app. BellPad is compiled from the Animal Crossing
decompilation, so [PadMint](https://github.com/chrissotraidis/padmint) makes your
own copy from this repository's latest release.

You need an Apple Silicon Mac with Xcode, and once, in Terminal:

```sh
brew install cmake ninja ripgrep sdl2
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose BellPad. For **iPhone or iPad**, PadMint saves an unsigned IPA for iOS
   or iPadOS 17.0 or later. Install it with AltStore Classic, SideStore or
   Sideloadly. For **This Mac** (PadMint 0.5.5 or newer), it saves `Bellpad.app`.
3. Open BellPad and provide your own copy of the game: the original US release
   (`GAFE01`, revision 0) as an uncompressed ISO or GCM. On iPhone and iPad,
   select it in Files. On the Mac, choose it once in the file chooser.

**If Files will not select your image:** open BellPad once, copy the `.iso` or
`.gcm` into **On My iPhone / On My iPad → BellPad → Import** in the Files app,
then tap **Import from BellPad folder** in BellPad.

**Updating:** install the new copy over the old one with the same tool and Apple
ID, and your saves stay.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's steps](https://github.com/chrissotraidis/padmint#no-mac-build-on-githubs-mac).

The supported dump, checksums, import details and controls are in the
[player guide](docs/PLAYER_GUIDE.md).

## Current status

**BellPad 0.2.5 is the current release.** It fixes playing on a TV or monitor
connected to an iPad, where the game now comes up the right way up and fills the
screen. In November 2026 it was installed over the previous build with saves
kept, opened from PadMint and played on an iPad Pro connected to a 1280×720 TV
with a controller.

| Option | Status |
|---|---|
| Apple Silicon macOS | **Playable baseline.** `Bellpad.app` reaches a generated town and creates and reloads a Dolphin-compatible save |
| iPhone and iPad | **Physical iPad validated.** Builds with PadMint for iOS and iPadOS 17 or later |
| No Mac | iPhone and iPad builds on GitHub's free Mac through PadMint |
| App Store / TestFlight | **Not available.** BellPad is not store-distributed |

This is an experimental source port. Still open:

- Broader physical-device lifecycle, long-session stability, audio-route
  behavior, keyboard transitions and physical controller sleep, reconnect and
  mapping.
- Interiors, broader outdoor comparison, complete editor coverage, compressed
  game-data formats, NES-furniture runtime output and full sanitizer gameplay
  coverage.

See the [status and evidence](docs/STATUS.md), the player-visible defect
register in [TECH_DEBT.md](docs/TECH_DEBT.md), [TESTING.md](docs/TESTING.md) and
the remaining [plan](docs/PLAN.md).

## Frequently asked questions

<details>
<summary><strong>Is BellPad an emulator?</strong></summary>

No. BellPad is a native source port built from a reverse-engineered game core.
It is not a GameCube emulator or a browser port.

</details>

<details>
<summary><strong>Which game data do I need?</strong></summary>

The original US revision, `GAFE01` revision 0, as an uncompressed 1:1 ISO or
GCM, or BellPad's verified trimmed form. RVZ, CISO and NKit files must first be
converted back to a plain ISO, for example with Dolphin's Convert File. The
SHA-1 to check against is in the [player guide](docs/PLAYER_GUIDE.md#first-launch-and-game-data).

</details>

<details>
<summary><strong>Can I download a ready-made app?</strong></summary>

No. Releases hold the build recipe only, because the app contains code compiled
from the decompilation. PadMint makes your own. See [Get BellPad](#get-bellpad).

</details>

<details>
<summary><strong>Do controllers work?</strong></summary>

Aurora's SDL3 manager owns physical controllers and stable player slots, and
touch remains a separate virtual input for player 1. Deterministic sleep and
reconnect coverage passes. Bluetooth, wired, natural-sleep, mapping and
two-controller hardware tests remain open. See
[touch controls and input](docs/PLAYER_GUIDE.md#touch-controls-and-input).

</details>

<details>
<summary><strong>Are my saves compatible with Dolphin?</strong></summary>

BellPad creates and reloads canonical GCI saves and supports isolated Dolphin
GCI-folder interchange, with save import and export in the app.

</details>

## Report a problem

Use **Report a Problem → Share Report** in the app. It is also available before
import. The report includes the app and source build, bounded session logs,
import, save, audio and lifecycle breadcrumbs, frame-loop health and current
technical settings. Nothing uploads automatically. See
[diagnostics and controls](docs/DIAGNOSTICS_AND_CONTROLS.md).

Then [open an issue](https://github.com/chrissotraidis/bellpad/issues) with your
device, its OS version and the steps that led to the problem. For import
problems, say whether Files opened, whether the file was greyed out, where it
was stored, and which installer or container you used.

Never attach game files, extracted assets, saves, certificates, provisioning
profiles or private keys.

## Build and contribute

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/bellpad.git
cd bellpad
brew install cmake ninja ripgrep sdl2
./scripts/verify-release-candidate.sh
./scripts/build-aurora-game-ios-simulator.sh
```

The source-release check needs no game data. Contributions must have clear
authorship, compatible licensing, reproducible test evidence, and preserve the
clean-room boundary.

[Build instructions](docs/BUILDING.md) · [Source maintenance](docs/SOURCE_MAINTENANCE.md) ·
[Architecture](docs/ARCHITECTURE.md) · [Research and pins](docs/RESEARCH.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for BellPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/bellpad/issues)
with your device, its OS version and the steps that led to it.

## License

Bellpad's own code is released under the MIT License, and the repository stays
mixed-license overall. It does not grant a license to retail game data, extracted assets, trademarks, or material whose
rightsholders have not granted one. See [LICENSE](LICENSE) and
[LEGAL.md](docs/LEGAL.md). This documentation is project policy, not legal
advice.

The project builds on the work of
[ACreTeam/ac-decomp](https://github.com/ACreTeam/ac-decomp),
[flyngmt/ACGC-PC-Port](https://github.com/flyngmt/ACGC-PC-Port),
[birabittoh/ACGC-PC-Port](https://github.com/birabittoh/ACGC-PC-Port),
[encounter/aurora](https://github.com/encounter/aurora),
[ACreTeam/forest](https://github.com/ACreTeam/forest), and their contributors.
Exact pins, licenses, purposes, and modifications are recorded in
[RESEARCH.md](docs/RESEARCH.md), [upstreams.lock.json](upstreams.lock.json),
[product-dependencies.lock.json](product-dependencies.lock.json), and
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Legal

BellPad is an unofficial, fan-made project. It is not affiliated with, endorsed
by, or sponsored by Nintendo. Animal Crossing and related names and marks are
trademarks of Nintendo (and their respective owners). Animal Crossing,
Nintendo, and GameCube names are used only to describe compatibility. This
repository contains no game data, disc images, or extracted assets. To use it,
you need your own legally obtained copy of the game, and you build it yourself
on your own machine. Please don't share game files or builds made from them.
