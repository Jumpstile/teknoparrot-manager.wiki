# Setup

Current published release: v1.0 RC7. RC8 is the candidate under review and is
not published. Final v1.0 is unpublished. RC4 is historical and superseded.
The first-time flow below applies to the published RC7 release; the recovery
notes also describe the RC8 candidate behavior under review.

## Ownership boundaries

TPM is an automation layer around TeknoParrot. TeknoParrot/TeknoParrotUI owns
the emulator UI, GameProfiles, launch configuration, and launch behavior.
LaunchBox and HyperSpin 2 own their frontend libraries. Windows owns drivers,
permissions, services, display behavior, and devices. PostgreSQL owns its
service and databases. Dolphin/Triforce and pcsx2x6 own their runtimes,
firmware, and BIOS. BepInEx owns its plugin runtime. Eggman/RomVault owns its
community DAT content. TPM does not provide game files, firmware, BIOS, or
emulator runtimes.

The setup model is backup first, preview/dry-run where offered, explicit
approval, fail-closed validation, and restore/rollback when recovery is needed.
Registration, launch observation, controls readiness, and verification remain
separate.

If something goes wrong on a first run, stop and keep the backup. Open
[[Troubleshooting]] before retrying or changing files.

---
## Requirements

- Windows 10 or 11
- PowerShell 5.1 or later (built in to Windows -- no install needed)
- TeknoParrot installed, with `TeknoParrotUi.exe` run at least once so it downloads its `GameProfiles` folder
- Your games extracted into per-game subfolders, or as ZIP files for AutoSync to extract

---

## Running the script

**Step 1.** Open PowerShell and navigate to the folder containing `TeknoParrot-Manager.ps1`:

```
cd "C:\path\to\TeknoParrot\Scripts"
```

**Step 2.** Run the script:

```
.\TeknoParrot-Manager.ps1
```

If blocked by execution policy, allow it for this session only:

```
powershell -ExecutionPolicy Bypass -File .\TeknoParrot-Manager.ps1
```

**Step 3.** The script auto-detects your TeknoParrot path (see below), then walks you through initial setup. On later runs, press Y to reuse saved settings.

---

## Auto-detect TeknoParrot path

On first run the script scans common install locations for `TeknoParrotUi.exe` before asking you to type a path:

- Your LaunchBox Emulators folder under `%USERPROFILE%`
- Drive roots: `C:\TeknoParrot`, `D:\TeknoParrot`, etc.
- Drive roots with sub-paths: `\Games\TeknoParrot`, `\Emulators\TeknoParrot`
- Program Files and Program Files (x86) on every mounted drive

If exactly one install is found it is offered for confirmation. If multiple installs are found they are listed numbered so you can pick without typing. If nothing is found the manual prompt appears.

---

## Initial configuration

On first run you are prompted for:

| Setting | Description |
|---|---|
| TeknoParrot root | Folder containing `TeknoParrotUi.exe` |
| Mode | AutoSync (has ZIP source) or Register only (already extracted) |
| ZIP source | (AutoSync only) Folder containing your game ZIPs (can be a NAS path) |
| Staging folder | Local folder where games are extracted or already live |
| RetroBat mode | Whether to use `.teknoparrot` folder naming for RetroBat/Batocera |
| Dat file | Optional -- Eggman/RomVault dat for improved registration (see [[Register]]) |
| ReShade DLL | Auto-detected from `ReShade\` subfolder next to the script |
| dgVoodoo2 folder | Optional -- folder containing dgVoodoo2 DLLs (see [[dgVoodoo2]]) |

Settings are saved to `TeknoParrot-Manager.config.json` next to the script. On later runs press Y to reuse them.

## Recovery and safe-destination guidance

### Eggman DAT updates

The current Eggman DAT remains readable when it is stored under the TeknoParrot
root, but TPM will not overwrite that protected location. During an explicit
update, TPM can offer the configured primary ZIP/source folder as a destination
when it is reachable, canonical, non-reparse, and outside protected roots.
The supplementary source is not selected automatically. If no safe destination
exists, TPM tells you to configure a safe external folder and retry; it does
not silently download or write.

### PostgreSQL elevation

If the saved PostgreSQL password is unusable and automatic recovery needs
Administrator privileges, close TPM, right-click `TeknoParrot-Manager.bat` (or
the PowerShell script), choose **Run as administrator**, and select mode 12
again. The blocked step does not change PostgreSQL data or profiles.

### BepInEx unsafe roots

Mode 9 refuses a game whose configured root is outside the approved games root,
contains a junction or symlink, or cannot be verified safely. Review the game
profile path, move the game under the configured games root, or remove the
reparse point, then run mode 9 again. No BepInEx download or write is attempted
for the refused game.

---

## Configuration file

`TeknoParrot-Manager.config.json` stores your saved settings. You can edit it directly with any text editor. Delete it to be prompted for all settings again on the next run.

---

## Overrides file

`TeknoParrot-Manager.overrides.json` is created empty on first run. It lets you fine-tune individual games:

```json
{
  "noSync":             ["ZipBaseName1", "ZipBaseName2"],
  "onlySync":           ["ZipBaseName1", "ZipBaseName2"],
  "noPropagate":        ["ProfileCode1", "ProfileCode2"],
  "forceArchetype":     { "ProfileCode": "ReferenceProfileCode" },
  "familyOverride":     { "ProfileCode": "trackball" },
  "canonicalArchetype": { "button": "ReferenceProfileCode" },
  "datFile":            "C:\\full\\path\\to\\collection.dat"
}
```

| Key | Description |
|---|---|
| `noSync` | ZIP base names to always skip during extraction |
| `onlySync` | Whitelist -- only extract these ZIPs (bypasses interactive picker) |
| `noPropagate` | Profile codes to leave untouched during control propagation |
| `forceArchetype` | Pin a game to copy controls from a specific reference game |
| `familyOverride` | Override the auto-detected control family for a game |
| `canonicalArchetype` | The one reference game per control family whose Input API is treated as correct -- every other reference game in that family gets its Input API corrected to match it |
| `datFile` | Full path to a dat file -- overrides the setup-configured path |

All keys are optional. Bad or missing entries are ignored safely.

---

## Resetting

| What to reset | How |
|---|---|
| All saved settings | Delete `TeknoParrot-Manager.config.json` |
| Re-extract all ZIPs | Delete `TeknoParrot-Manager.syncstate.json` from your staging folder |
| Re-register one game | Delete that game's `.xml` from `UserProfiles\`, then re-run |

---

## Unattended / scheduled mode

Run with `-Unattended` to skip all prompts:

```
.\TeknoParrot-Manager.ps1 -Unattended
```

Requires saved settings (run once interactively first). Designed for Windows Task Scheduler. See [[Register]] for scheduling instructions.

---

## Files created by the script

| File | Description |
|---|---|
| `TeknoParrot-Manager.config.json` | Saved settings |
| `TeknoParrot-Manager.overrides.json` | Per-game overrides |
| `TeknoParrot-Manager.log` | Log of every run; includes a download audit trail (source/filename/version/SHA256) for fetched binaries |
| `TeknoParrot-Manager.syncstate.json` | Tracks extracted ZIPs (in staging folder) |
| `TeknoParrot-Manager-controls.txt` | Controls state snapshot after every run |
| `TeknoParrot-Manager-ActionItems.txt` | Outstanding action items from last registration run |
| `TeknoParrot-LaunchBox-Import.xml` | LaunchBox manual-import reference XML (only if you skip direct integration) |
| `LaunchBoxBackups\` | Timestamped backups of LaunchBox's own files, made before each direct write |
| `PostgresBackups\` | Timestamped `pg_dump` backups of Postgres databases, made before each Postgres setup run |
