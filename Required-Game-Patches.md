# Required Game Patches (menu 13)

Some game versions need a small fix before they run right. It can be one changed file or a plugin. Menu 13 finds the fixes for the exact versions you have and installs them.

TeknoParrot Manager never downloads these fixes. They come from your own game ZIPs: the Main or Supplementary folder you set up for AutoSync.

---

## Use it

1. Close the game first. TeknoParrot Manager stops if it is running.
2. Choose **13** in the main menu.
3. Pick one:

| Key | What it does |
|---|---|
| A | Install patches for my registered games |
| M | Install patches for one game I pick (you choose the game, then its folder) |
| U | Undo patches that TeknoParrot Manager installed |
| Q | Go back |

4. TeknoParrot Manager shows what it will install and asks you to press **Y**. Press **D** for details. Press Enter to cancel.
5. Start the game in TeknoParrotUI and test it. A checked patch is not proof that the game plays well.

---

## What to expect

- It only patches a game when the version matches exactly. A game that has no patch in the list is left alone.
- If asked for a patch ZIP folder, press Enter to skip that patch. TPM asks again next time. If a patch ZIP is old or damaged, TPM tries the game ZIP next and says which ZIP it used.
- TeknoParrot Manager never downloads a patch file. A few patches also accept the game's own ZIP (for example the APM3 `apm.dll` for Dead or Alive 6, Otoshu DX and Rolling Gunner). The screen names every file that would work. Other separate patch ZIPs, such as the Guilty Gear APM3 files, are a separate download that TeknoParrot Manager does not provide.
- A copy of the original files is saved first, so Undo can put them back. Undo only works for patches TeknoParrot Manager installed.
- If a patch only renames files, the screen names them. When the patch files are already in the game folder, TPM can rename the other DLLs without replacing the patch files. Undo puts the names back. If a file has changed since patching, removal may keep it and list it in the result. If a game drive is not connected, connect it or repair the path in [[Health Check]] (menu 14).
- Dragon Dance is fixed only when `Game_liong.exe` is the exact original. If `ddraw.dll` is present, TPM renames it instead of deleting it. Undo puts both files back. The NVIDIA 640x480 setting is still a step you do yourself; see Game Notes.
- Block King uses the replacement `game.exe` from the JConfig ZIP. Ghost Squad Evolution offers a shader fix for AMD or NVIDIA.
- If TPM cannot tell which patch fits, you choose one or go back. This applies to the screen-size patch for The Fast and the Furious: Drift and the region patch for Chase H.Q. 2.
- The House of the Dead EX and Tatsunoko vs. Capcom need a group of patch files. TPM copies them together or not at all. It backs up replaced files first. For Tatsunoko vs. Capcom it creates missing folders under `Wii` as needed; Undo removes only empty folders TPM created.
- If your PC has two real graphics cards, you are asked once which one the game uses. Press Enter if you are not sure. Fixes made for one make of card are then skipped.

<details>
<summary>Details</summary>

- Patch files can be up to 512 MB. They can come from a ZIP, or from a 7z or RAR file when 7-Zip is installed. Long folder paths work. Free space is checked first.
- AMD and NVIDIA fixes work even when Windows shows an extra display adapter.
- Some patches need BepInEx installed first. If so, the result tells you. See [[BepInEx]].
- A game that is installed but not registered is not found by **A**. Use **M**, or register it first with [[Register]].
- Results list each game and say why a game was skipped. The log has the full details.

</details>

Back to [[Home]].
