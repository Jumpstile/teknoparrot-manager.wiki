# BepInEx Setup and Update (Mode 9)

[BepInEx](https://docs.bepinex.dev) is a third-party Unity plugin/modding framework -- not part of TeknoParrot itself. A handful of TeknoParrot games need a community plugin running on top of BepInEx to get controls or fixes working.

Mode 9 shows a **live-fetched** example list each time you open it (checked against the eggmansworld.github.io compatibility data), so it keeps tracking new games as they're added upstream instead of going stale. As of this writing the list includes Family Guy Bowling, Mars Sortie, NERF Arcade, Rainbow BomberGirl, Super Bikes 3, and TMNT, but check the menu itself for the current list.

---

## What mode 9 does (and does not do)

Mode 9 offers a **user-approved install, update, or repair-reset** for selected games. It does not silently install BepInEx into every game.

For each selected game, TPM validates the game executable and chooses the matching stable package:

- **x64** package for a validated 64-bit executable
- **x86** package for a validated 32-bit executable
- stable releases only -- never a pre-release or beta build

If BepInEx is not installed, you can approve a fresh install. If an existing tree is incomplete, broken, or the wrong architecture, TPM can offer a repair/reset. A healthy existing install can be updated when a newer stable release is available.

Every approved change validates the download, backs up the fixed BepInEx tree, and rolls back a failed promotion. If validation, backup, extraction, promotion, or rollback cannot be completed, TPM reports the failure truthfully and does not claim that the game was repaired.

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
