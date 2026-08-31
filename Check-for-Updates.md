# Check for Updates (Mode 13)

Current published release: v1.0 RC7. The updater checks the latest published
GitHub release. RC9 is the candidate under review and is not published; final
v1.0 is unpublished. RC4 is historical and superseded.

Manual, backup-first check against the latest GitHub release. Nothing is downloaded or changed without your explicit confirmation.

## What it does

1. Shows your current version.
2. Queries the latest TeknoParrot Manager GitHub release.
3. If you're already current, reports that and returns to the menu.
4. If a newer version exists, shows the release tag and a brief summary, then asks for explicit Y/N confirmation before doing anything.
5. If you answer Y: backs up the current script to `UpdateBackups\<timestamp>\`, downloads the release ZIP, validates the extracted script's content before installing it, then replaces the script.
6. After a successful update, the script exits so you can restart cleanly -- it never keeps running the old code in the same session.

If the target script is marked read-only, the update is refused with a clear error rather than silently clearing that attribute. If anything fails partway through, the exact error is shown, you're told whether a backup was created, and the script returns safely to the menu without exiting.

## Automatic check at startup

The script also quietly checks for updates once, right when it launches (`CheckForUpdatesOnStartup` in `TeknoParrot-Manager.config.json`, default `true`). If you're current, nothing is shown. If a newer version exists, you'll see the version and a brief release summary, then the same Y (update now) / N (remind me later) / V (view full release notes) choice. Set `CheckForUpdatesOnStartup` to `false` to disable this and only check manually via mode 13. Never runs in `-Unattended` mode.

## Standalone helper

`tools\Invoke-TpmAutoUpdate.ps1` offers the same backup-first update model as a scriptable command-line helper outside the interactive menu (`-CheckOnly` / `-Apply`). See the repository's `docs/AUTO_UPDATE.md` for its full design.

See [[Home]] for the full mode list.
