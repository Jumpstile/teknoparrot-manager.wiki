# Restore Backup (Mode 9)

TeknoParrot Manager backs up your entire `UserProfiles` folder automatically at the start of every run, and (since v0.98) backs up LaunchBox's own library files before every direct write. Mode 9 lets you restore either kind of backup from inside the script -- no File Explorer needed.

When you choose mode 9, you're first asked which backup to restore:

1. **TeknoParrot UserProfiles backup**
2. **LaunchBox library backup** -- only relevant if you've used the [direct LaunchBox integration](Register#launchbox)

---

## TeknoParrot UserProfiles backup

### Backup location

```
<TeknoParrotRoot>\UserProfiles\FullBackup\<date_time>\
```

If backup folder creation fails (disk full, permissions), the script exits rather than proceeding without a restore point.

### How to restore

1. Close TeknoParrot completely (the script checks and will stop if it detects TeknoParrot is still running).
2. Run the script, choose **mode 9 -- Restore backup**, then **1) TeknoParrot UserProfiles backup**.
3. The script lists all available backups, most recent first, with file counts.
4. Pick one by number.
5. Type `YES` to confirm.
6. The restore runs. Re-open TeknoParrot to use the restored profiles.

### Manual restore

If you need to restore outside the script:

1. Close TeknoParrot completely.
2. Copy the `.xml` files from any backup subfolder back into `<TeknoParrotRoot>\UserProfiles\`, overwriting the current files.
3. Reopen TeknoParrot.

---

## LaunchBox library backup

### Backup location

```
Scripts\LaunchBoxBackups\<date_time>\
```

Only the specific files the direct LaunchBox integration was about to change are backed up (`Emulators.xml`, `Platforms.xml`, and the target platform file(s)) -- never LaunchBox's entire `Data\` folder, since some platform files run 20+ MB. If the backup fails, nothing is written to LaunchBox in the first place.

### How to restore

1. Close LaunchBox and BigBox completely (the script checks and will stop if either is still running).
2. Run the script, choose **mode 9 -- Restore backup**, then **2) LaunchBox library backup**.
3. The script lists all available backups, most recent first, with file counts.
4. Pick one by number.
5. Type `YES` to confirm.
6. The restore runs, copying each backed-up file back to its original relative location under your LaunchBox root.

### Manual restore

If you need to restore outside the script:

1. Close LaunchBox completely.
2. Copy the files from `Scripts\LaunchBoxBackups\<date_time>\` back into LaunchBox's `Data\` folder at the matching relative path, overwriting the current files.
3. Reopen LaunchBox.

---

## Notes

- Restore mode cannot run with `-Unattended` -- it requires you to pick a backup interactively.
- Only UserProfile XMLs (and, for the LaunchBox backup, LaunchBox's own library files) are backed up and restored; game files on your staging drive are never touched.
