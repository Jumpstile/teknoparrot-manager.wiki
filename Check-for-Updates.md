# Check for Updates (menu 16)

Check for Updates looks for a newer TeknoParrot Manager on GitHub. If a newer version exists, it installs it by itself and restarts. You are not asked anything.

---

## How to run it

1. Start TeknoParrot Manager and type `16` at the main menu.
2. If you already have the newest version, you see `You have the newest version (<version>).` That is the end.
3. If a newer version exists, you see `Updating TeknoParrot Manager to <new version>...` and a progress bar. You are not asked anything. Then you see `TeknoParrot Manager updated to <new version>. Restarting.` and the new version starts in the same window.

If GitHub cannot be reached, you see `TeknoParrot Manager could not check for updates right now. Your current version is unchanged.` Try again later.

If the folder is read-only, move TeknoParrot Manager to a folder you can write to. If another TeknoParrot Manager window is updating, let it finish before trying again.

If you are updating from an older copy, it may still ask before installing. The steps on this page describe v1.0 RC9.6.

---

## What happens during an update

1. It downloads the update and checks that it is the real file. GitHub's own SHA-256 checksum for that file is required. If it is missing or does not match, nothing is installed and the download is removed.
2. It looks inside the ZIP before it changes anything.
3. It backs up every file it replaces.
4. It installs the files and checks them.
5. You see `TeknoParrot Manager updated to <new version>. Restarting.` The new version starts in the same window. You do not start it again yourself.

What it touches:

- It replaces the program files that are different in the new release. Files that are the same are left alone. New files are added.
- It never deletes your own files, `UserProfiles` or your backups. Older program files that the new release no longer has stay where they are. It does remove two things of its own when it finishes, whether the update worked or not: its temporary update folder and the downloaded ZIP. If an update fails, it also removes any new file it just added, to put things back as they were.

The backup goes to `UpdateBackups\TeknoParrotManager_<date and time>\` next to the script. A backup is never reused or overwritten.

If an update fails, TeknoParrot Manager tries to put the old files back. It says they are back only after checking them. If it cannot tell which files are active, it stops, shows that update's own folder under `UpdateBackups`, and explains how to copy the old files back. Keep the backup. After a later update installs and checks all its files, the earlier warning stops showing.

## Game rules updates (no new release needed)

TPM can learn new game notes and new graphics-card warnings without a new TPM release. The update is a small signed data file. It never changes your game or TeknoParrot files. TPM tells you once the first time it checks.

To turn it off, open `TeknoParrot-Manager.config.json` and set `GameRulesUpdate` to `false`. TPM then asks for no game rules. The default is `true`.

TPM also checks for new game types and the TeknoParrot folders they use. That check is quiet and keeps the old information if the new file cannot be checked. `GameRulesUpdate` turns off both checks.

## When TeknoParrot has been updated

At start, TPM tells you how many games are new or changed since your last run, and says if a profile cannot be read. Games that TeknoParrot adds later register and show up in your Game Notes file without a new TPM version.

If the drive is too full, the update stops before installing anything and says `Free up some space and try again.`

---

## Check at start

TeknoParrot Manager also checks once when it starts, before it asks about your saved settings. If you are current, or GitHub cannot be reached, you see nothing. If a newer version exists, it installs it by itself the same way as menu 16 and starts the new version in the same window. Nothing is asked. It is skipped on the run right after an update and when TeknoParrot Manager was opened from inside a ZIP.

To turn the start check off, set `CheckForUpdatesOnStartup` to `false` in `TeknoParrot-Manager.config.json`. The file is in `<your TeknoParrot folder>\TeknoParrotManager\State\`. The start check never runs in an unattended run.

<details><summary>Details</summary>

- Only the latest GitHub release of the TeknoParrot Manager project is used.
- The script inside the ZIP is checked before it is installed, and its version must match the release. Anything else is refused.
- The download goes to a temporary folder first and is checked before the ZIP is opened.
- Before it installs, the free space on the drive must be at least twice the unpacked size. Files are unpacked into a temporary `tpm-update-staging-...` folder first, and that folder is removed at the end. If an update is cut off, that folder stays; the next start tells you, and your old files are in `UpdateBackups`. Nothing is deleted for you.

</details>

If an update keeps failing, download the complete ZIP yourself from [GitHub Releases](https://github.com/Jumpstile/teknoparrot-manager/releases). See also [[Troubleshooting]].
