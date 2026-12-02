# BellPad player guide

[Back to the README](../README.md) · [Diagnostics and controls](DIAGNOSTICS_AND_CONTROLS.md)

## First launch and game data

BellPad never downloads, bundles, or distributes game data. The currently
supported compatibility target is the original US revision:

| Game ID | Region | Revision | Accepted application input |
|---|---|---|---|
| `GAFE01` | USA | 0 | Uncompressed 1:1 ISO/GCM (Redump SHA-1 `2d2b1fa3883f49af779ce9ca133db3be17be8f32`, 1,459,978,240 bytes) or BellPad's verified trimmed form |

To check a dump before copying it to your phone, run `shasum -a 1` on it (or
`Get-FileHash -Algorithm SHA1` in PowerShell) and compare with the SHA-1 above.
RVZ, CISO and NKit files must first be converted back to a plain ISO, for
example with Dolphin's Convert File.

On macOS, the app asks for the image once with a native file chooser and
remembers it, so later launches start straight into the game. Run it with
`--choose-disc` to pick a different image, or `--disc PATH` to use one for a
single run. BellPad stores only a local reference to the file you picked; it
never copies the image into the app or the data directory.

On iPhone and iPad, select the file in Files. BellPad validates the header,
revision, size, and streamed fingerprint; stages a private Application Support
copy; validates it again; then installs it atomically for subsequent launches.
An invalid selection does not replace a retained valid image. Compressed
formats, including CISO/RVZ, remain unsupported in the application flow.

**If Files will not select your image (0.2.3 or newer):**

1. Open BellPad once so it creates its import folder.
2. In the Files app, copy one supported `.iso` or `.gcm` into
   **On My iPhone / On My iPad → BellPad → Import**. Wait for the copy or cloud
   download to finish.
3. Return to BellPad and tap **Import from BellPad folder**. This reads that
   folder directly, without opening the system picker.

The picker accepts broadly labelled files and imports a temporary copy, then
BellPad checks the actual file. A full ISO needs room for the source and private
retained copy; after a successful folder import, you can remove your extra copy
from `Import`. Saves and the retained image stay in private Application Support.
If BellPad runs inside a container app, its Documents folder belongs to that
container and may not appear as a separate BellPad folder in Files. Use the
container's document-management tools or install BellPad directly with your
sideloading tool.

If selection still fails, use **Report a Problem → Share Report** and include
whether Files opened, whether the file was greyed out, where it was stored,
and which installer or container you used. Do not attach game files or saves.
The [file-import audit](FILE_IMPORT_AUDIT.md) distinguishes related reports
in other ports from unverified code risks.

```mermaid
flowchart LR
    A["BellPad source and pinned dependencies"] --> B["Build macOS app or iOS/iPadOS app"]
    C["Your supported game data"] --> D["Files picker or native file chooser"]
    B --> E["Private app container"]
    D --> E
    E --> F["Validated local gameplay"]
```

The game data and generated save files stay local. Do not add them to Git,
issues, pull requests, documentation, CI artifacts, app bundles, or packages.

## Touch controls and input

BellPad's native mobile layout includes the left and C sticks, D-pad,
A/B/X/Y, Z/L/R, and Start. It adapts between compact iPhone and larger iPad
layouts and respects safe areas. Preview 3 (build 6) uses a native
three-dot menu with Display, Controls, Game Data & Saves and diagnostics. These
changes are included in Preview 3.

- **Movement:** place your thumb in empty space in the lower-left area to reveal
  the left stick at that spot. Drag to move; lift to hide it. Buttons take
  priority, and the camera stick stays fixed. Stick size and dead zone still apply.
- **Controls:** hide/show gameplay controls, adjust opacity and global size,
  move controls, resize an individual selected control, and reset the active
  device-class layout. Preview 3 adds a touch-stick dead zone, optional
  button haptics and a choice to retain touch controls with a controller attached.
  Existing positions/preferences and default stick response are preserved.
- **Render scale:** choose Native, 1×, 2×, 3×, or 4× internal rendering.
  This changes sharpness, not the fixed 60 Hz game simulation.
- **Controllers:** Aurora's SDL3 manager owns physical controllers and stable
  player slots; touch remains a separate virtual input for player 1. Stored
  handles are reconciled against current devices on events, foreground resume,
  and a bounded active check. Deterministic sleep/reconnect coverage passes;
  Bluetooth, wired, natural-sleep, mapping, and two-controller hardware tests
  remain open.
- **Text entry:** the native UIKit editor bridges typed text, Backspace, paste,
  and Done to the game thread. Simulator coverage exists; physical keyboard
  transitions still need acceptance testing.

The candidate's **Report a Problem** flow includes the app/source build, bounded
current/previous session logs, repeated runtime warning counts, import/save/audio
and lifecycle breadcrumbs, frame-loop health and current technical settings. It
is also available before import. No automatic upload occurs; game images, save
contents, typed game text and signing material are excluded. See
[diagnostics and controls](DIAGNOSTICS_AND_CONTROLS.md) for limits and tests.

The desktop baseline also supports keyboard mappings; see
[BUILDING.md](BUILDING.md) for the complete control, signing, product-path,
and package-audit workflow.
