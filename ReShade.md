# ReShade (Mode 5)

ReShade is a free post-processing tool that adds visual effects to games -- sharpening, CRT scanlines, colour boost, borders -- without modifying any game files. Mode 5 installs it into your game folders automatically.

Your games work perfectly **without** ReShade. It is entirely optional and can be removed at any time.

---

## What ReShade can do for arcade games

| Effect | What it fixes |
|---|---|
| Sharpening | Many TeknoParrot games run at a fixed resolution and look blurry when stretched to a modern HD screen |
| CRT scanlines | Reproduces the horizontal scanline look of real arcade CRT monitors |
| Colour boost | Restores vivid colours on older engines that look flat on modern monitors |
| Borders / bezels | Fills black bars on widescreen with decorative arcade cabinet artwork |

---

## How it is installed

ReShade works by placing one DLL in the same folder as a game's executable. The script auto-detects the correct DLL name from each game's executable:

| DLL name | Used for |
|---|---|
| `d3d9.dll` | DirectX 9 games |
| `dxgi.dll` | DirectX 10 / 11 games |
| `d3d12.dll` | DirectX 12 games |
| `opengl32.dll` | OpenGL games and BudgieLoader games |

For OpenParrot games, the DLL is placed in an `openparrot\` subfolder rather than the game root.

---

## Setup

The script looks for ReShade DLLs in the `ReShade\` folder next to the script:

| File | Used for |
|---|---|
| `ReShade64.dll` | 64-bit games (required for 64-bit deployment) |
| `ReShade32.dll` | 32-bit games (optional; 32-bit games are skipped if absent) |

**ReShade DLLs are not bundled in the ZIP release or source repository.** TPM
can fetch the official installer from [reshade.me](https://reshade.me), or an
advanced user can provide validated DLLs from that official installer.

**Automatic (recommended):** run ReShade setup from the main menu and choose D.
TPM downloads the official installer, verifies its Authenticode status and
pinned signer thumbprint, extracts `ReShade32.dll`/`ReShade64.dll`, and deploys
only after validation. The log records the source, filename/version,
SHA-256, transfer metrics, signer, status, thumbprint, and trust result. The
SHA-256 is an audit hash; the trust gate is the pinned signer and accepted
status, not a published ReShade digest.

**Advanced fallback:** if the automatic source is unavailable, obtain the
official installer separately, extract the required DLL, and place it in
`ReShade\` next to the script as `ReShade64.dll` or `ReShade32.dll`. TPM still
checks the supplied DLL's signature before deployment.

The wizard will:
- Ask whether to use a preset file (ready-made effects) or install bare and configure in-game
- Let you pick which games to install on (all, or a selection from a list)
- Copy the correct DLL into each selected game folder

The installer signature is checked before deployment. A missing or invalid
signature on a manually supplied DLL is shown as a warning with a
plain-English reason, but TPM does not substitute an unverified download.

**In-game:** press **Home** to open the ReShade overlay. Toggle effects with a
tickbox and adjust settings with sliders. Settings are saved to `ReShade.ini`
in the game folder automatically.

## Per-game presets

The preset chosen above applies to every selected game. To give one specific game a different preset (or a preset while every other game stays on "no preset"), create a `ReShadePresets\` folder next to the script and drop a file named `ProfileCode.ini` in it -- for example `ReShadePresets\Daytona3.ini`.

A per-game file always overrides the global choice for that one game only; every other selected game still gets whatever was chosen in the wizard. Find a game's profile code in `TeknoParrot-Manager-controls.txt`.

Same convention as [[Register]]'s CustomThumbnails -- a filename that doesn't match any registered profile code is reported as `WRONG NAME` and ignored, not silently skipped.

## Profile catalog and evidence status (RC9)

Mode 5 provides five bounded profile choices: Original, Clean & Sharp,
Vivid Arcade, Classic Arcade CRT, and Enhanced Arcade. The generated preset
uses only approved catalog effects with pinned revisions, required files, and
SHA-256 values. Profile and effect metadata is advisory and unmeasured:
`ADVISORY_UNMEASURED` is not a recommendation or a `VALIDATED_SINGLE`
compatibility claim. Hashes prove catalog integrity only; they do not prove
visual compatibility on a particular game or display.

ReShade suitability can use read-only, caller-supplied display and resolution
evidence. TPM does not query or change Windows display settings. There is no
separate `EXTENDED` classification and no live Windows display-topology
acquisition in this eligibility path. Duplicate display IDs are ambiguous, so
TPM does not select one monitor.


---

## Using ReShade in-game

Once installed, launch any game and press the **Home** key. The ReShade overlay appears with a list of effects. Toggle effects with a tickbox and adjust settings with sliders. Settings are saved to `ReShade.ini` in the game folder automatically.

Common effects for arcade games:

| Effect | Purpose |
|---|---|
| LumaSharpen or CAS | Sharpening |
| CRT_Royale or CRT_Lottes | CRT scanlines and curvature |
| Levels or Vibrance | Colour and contrast |
| Border | Bezel artwork (requires a border image file) |

**Key conflict:** if a game uses the Home key for another function, change ReShade's key by editing `KeyOverlay=` in the game's `ReShade.ini`.

---

## Updating ReShade

The script checks reshade.me for a newer version each time mode 5 runs. To update:

1. Download the new installer from reshade.me.
2. Run it on any game exe (or extract the DLL manually with 7-Zip).
3. Copy the new DLL to `ReShade\ReShade64.dll`, replacing the old one. Update `ReShade32.dll` too if you use it.
4. Re-run mode 5 to redeploy the updated DLLs.

---

## Removing ReShade

**From one game:** delete the DLL (`d3d9.dll`, `dxgi.dll`, `d3d12.dll`, or `opengl32.dll`) from that game's folder. Delete `ReShade.ini` too if you copied a preset.

**From all games:** delete the named DLL from every game folder where it was installed. The `ReShade\` folder next to the script can also be deleted -- it does not affect game operation.

---

## Attribution

ReShade is developed by crosire, distributed under the BSD 3-Clause licence. TPM does not redistribute ReShade DLLs; users provide them from the official release. Source code and latest version: [reshade.me](https://reshade.me) / [github.com/crosire/reshade](https://github.com/crosire/reshade).

---

(v0.95+) Mode 10 (Library health check) reports, purely informationally, how many registered games have ReShade installed -- not flagged as something to fix, since it's a per-game cosmetic choice rather than a clear right answer.

(v0.97+) Authenticode signature check before deployment, described above.
