# Changelog

Full version history is maintained in `TeknoParrot-Manager-CHANGELOG.txt`, included in every release ZIP and in the [repository](https://github.com/Jumpstile/teknoparrot-manager/blob/main/TeknoParrot-Manager-CHANGELOG.txt).

---

## v0.63 BETA (2026-06-14)

**AutoSync ZIP source: subdirectory hint and clearer prompts**

- When the configured ZIP source folder contains no ZIP files at the top level, AutoSync now scans one level of subdirectories and lists any that do contain ZIPs — so you can immediately see the correct path to enter. This covers both interactive and unattended mode, and applies to the main collection source and the supplementary source.
- The ZIP source path prompts now include a note that the path must point *directly* at the folder containing the ZIP files (not a parent folder), plus an example path.

---

## v0.62 BETA (2026-06-14)

**Supplementary game library support in AutoSync**

- AutoSync now supports a second optional ZIP source folder for the TeknoParrot Supplementary collection. When configured, a separate game picker and extraction pass runs after the main collection, both extracting into the same staging folder and sharing the same sync-state file. The supplementary ZIP source is saved to config so subsequent runs use it automatically without re-prompting.

---

## v0.61 BETA (2026-06-14)

**EggmanDat URL validation fix**

- Fixed a regex bug in `Get-EggmanDatRelease` that caused every automatic Eggman dat download attempt to fail with "unexpected download URL format". The pattern required at least one character before `github.com`, so standard GitHub release URLs (`https://github.com/...`) were rejected. Changed quantifier from `+` to `*` so bare `github.com` and subdomain URLs (e.g. `objects.githubusercontent.com`) are both accepted.

---

## v0.60 BETA (2026-06-14)

**Global error handler**

- The main menu loop is now wrapped in a top-level `try/catch`. Any unhandled exception is caught, logged in full to `TeknoParrot-Manager.log`, and shown on screen with a "FATAL ERROR" banner and a prompt before the script exits. Previously such exceptions produced a raw PowerShell red-text dump with no log entry.

---

## v0.59 BETA (2026-06-14)

**GitHub profile set resolution, supplementary dat as priority overrides**

- The script now fetches the full list of GameProfile XML filenames from the teknogods/TeknoParrotUI GitHub repository before every registration run. The fetched set is used to validate and resolve dat profile codes before they are written to UserProfiles.
- Supplementary dat entries can now act as priority overrides: when the main dat has no match but the supplementary dat does, the supplementary profile code is used.

---

*For older versions see the full [CHANGELOG](https://github.com/Jumpstile/teknoparrot-manager/blob/main/TeknoParrot-Manager-CHANGELOG.txt) in the repository.*
