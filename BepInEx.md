# BepInEx Update Check (Mode 9)

[BepInEx](https://docs.bepinex.dev) is a third-party Unity plugin/modding framework — not part of TeknoParrot itself. A handful of TeknoParrot games need a community plugin running on top of BepInEx to get controls or fixes working.

Mode 9 shows a **live-fetched** example list each time you open it (checked against the eggmansworld.github.io compatibility data), so it keeps tracking new games as they're added upstream instead of going stale. As of this writing the list includes Family Guy Bowling, Mars Sortie, NERF Arcade, Rainbow BomberGirl, Super Bikes 3, and TMNT, but check the menu itself for the current list.

---

## What mode 9 does (and does not do)

**This mode ONLY checks and updates games that already have BepInEx installed.** It never installs BepInEx into a game that doesn't have it — that initial install is still a manual step (see the [official BepInEx docs](https://docs.bepinex.dev)).

For every game with an existing install, the script compares it against the latest **stable** release on GitHub:

- Only the **64-bit ("x64")** build is ever used — never 32-bit.
- Only **stable** releases are ever used — never a pre-release/beta build.
- If a game's existing install is 32-bit, it's left alone and reported separately. Update those manually.

If anything is outdated, the script lists every affected game once and asks a single question: update all of them? Answering Y backs up the existing `BepInEx` folder and related files (to `BepInEx_Backup_<timestamp>` inside that game's own folder) before overwriting anything.

## Unsafe game-root refusal

Mode 9 fails closed before release discovery, download, backup, or writes when
a game's configured root is outside the approved games root, contains a
junction or symlink, or cannot be verified safely. TPM explains the reason and
the corrective action: review the game profile path, move the game under the
configured games root, or remove the reparse point. No BepInEx download or
write is attempted for that game. Run mode 9 again after correcting the root.

---

## Troubleshooting and manual reset

Official troubleshooting guide: https://docs.bepinex.dev/articles/user_guide/troubleshooting.html

To cleanly uninstall BepInEx from a game folder by hand (for example, to start fresh after a problem), delete these from the game's folder:

- `doorstop_config.ini`
- `winhttp.dll`
- `.doorstop_version`
- `changelog.txt`
- the `BepInEx` folder

This fully reverts the game to vanilla — nothing else is touched.
