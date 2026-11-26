# Controls (menu 4)

This page was called "Propagate Controls" before.

Menu 4 sets up your games' controls from your controller layout. TPM no longer copies controls from example games, and "Copy Controls" is gone. This menu item never registers or unpacks a game.

The same layout step also runs at the end of [[AutoSync]] and [[Register]], as **Controller Layout**. Use menu 4 when your games are already registered.

---

## Quick steps

1. Start TeknoParrot Manager and type `4` at the main menu.
2. Choose **2** to pick your controller layout.
3. Choose **1** to set up your games with that layout.
4. Start one game and test it before you trust the rest.

---

## The five choices

The screen asks `Choose 1, 2, 3, 4 or 5`. Press Enter to pick 3, which changes nothing.

| Choice | What it does |
|---|---|
| 1 | Set up games with my controller layout |
| 2 | Choose or change my controller layout |
| 3 | Check which games have all their controls (changes nothing) |
| 4 | My controls: learn my buttons, print a control guide, tell TPM a game worked |
| 5 | Change one control by hand (any game, any button) |

---

## Choose your controller layout (choice 2)

Pick one: Xbox, PlayStation, Nintendo, arcade stick, or **My learned arcade controls**.

- Your choice is saved in TPM's own settings folder.
- If you have not saved a layout and TPM finds one kind of controller (a standard gamepad or an arcade encoder), it picks that layout for you and says so. Press Enter to use it, or pick another number. The answer is always yours.
- **My learned arcade controls** is for an arcade encoder in keyboard mode. It changes nothing in your games and needs no mode switch. It keeps your learned keys and input type. TPM does not check the mode.

---

## Set up your games (choice 1)

The first time, choose a layout once. You can change any single button. Test and Service start empty, so a stick click cannot open a test menu.

Volume Up and Volume Down use the left and right stick clicks (L3 and R3).

Then pick how to go:

- One game.
- All your games at once. You see one preview and press `Y` once. This is the default, so just press Enter.
- Game by game. You press `Y` for each game.

In a Preview run it only shows what would change. If AutoSync runs without questions, it uses your saved layout after it makes a backup, or skips controls if you have not chosen one.

What a layout setup does and does not do:

- It sets only controls that TeknoParrot's own file for the game lists, and only when your saved settings for the game are the same version as that file. Otherwise the game is left alone, and the screen says why (often: open the game once in TeknoParrotUI).
- It never replaces a button that already has a controller setting. It never touches keyboard or arcade-encoder settings.
- **A clash skips only that control.** If a button the layout wants is already used by another control in that game, only that one control is skipped and named under "Still needs you". The rest of the game is still set up. TPM never writes a pad button that another control already uses.
- It does not set triggers or analog sticks (steering, aim, throttle). The preview names them so you can set them in TeknoParrotUI.
- PlayStation and Nintendo controllers work here only when something shows them to Windows as an Xbox (XInput) controller. An arcade stick needs its Xbox mode only for the arcade stick layout. If your arcade encoder is in keyboard or DirectInput mode, choose **My learned arcade controls**.
- Switching a game to XInput may stop that game from using an arcade encoder. Choose game by game if you are not sure.
- A saved copy of your game settings is made and checked first. Each changed game is read back and compared, and put back exactly if the check fails. You can undo the whole run afterward with [[Restore Backup]].

The setup is not a test. For most games the list of controls comes from TeknoParrot's own game file and no person has checked it. TPM has not tested any game with a real controller. Start one game and test it.

---

## Check which games have all their controls (choice 3)

It reads every registered game and sorts it into: every control set up, some set up, none set up, or "TPM cannot tell". It changes nothing. Press `D` to see the games and the controls still missing. The Library health check ([[Health Check]]) shows the same counts on a Controls line. "Every control set up" never means the game works.

---

## My controls (choice 4)

Nothing here changes a TeknoParrot game file.

- **Tell TPM which controls I have.** It asks which controls you own: gamepad, arcade stick, trackball, spinner, wheel, lightgun, keyboard. Your answers are saved in TPM's own settings folder, so you are not asked twice. It also looks for extra devices such as Wii remotes, guitars, drums and dance pads. If TPM does not know what a device is, you can tell it.
- **Learn my arcade buttons.** You say how many players and buttons your cabinet has. TPM first waits 2 seconds with your hands off the cabinet. If a key shows up on its own, a button may be stuck, and it tells you. If you saved keys before, it asks once whether to keep them, and then asks only for the controls that have no saved key. If LEDBlinky is installed, it offers its key list first. It asks if your cabinet has an Exit, Pause or Menu button (Esc counts as a key for these).
- **Show or print the controls of one game.** The page starts with plain lines that compare the game with what you told TPM (enough players and buttons, and any device the game needs that you said you do not have, with what can stand in). It only compares and changes nothing. TPM suggests your key only for coin, start, numbered buttons and plain directions, and says "I'm not sure" for the rest.
- **Tell TPM how a game played.** `W` means you played it and every control you tried reacted correctly. `N` makes TPM forget that a game worked. Starting a game or seeing a controller never marks a game as working.
- **Show or print my cabinet controls.** The same page for the cabinet itself.
- **Undo my last save.** When an older copy of your answers exists, choice 6 shows what comes back and asks once. Your newest answers are kept as a copy.

---

## Change one control by hand (choice 5)

Choose **5** to set one control of one game yourself. It works for any game and any control.

1. Pick the game.
2. Pick the control from the list. Each line shows what it is set to now.
3. Choose what to do:
   - **X** picks a pad button from a list.
   - **C** clears the pad button.
   - **K** lets you press the key your keyboard or arcade encoder sends for a coin, start, direction or numbered button. TPM remembers it for your control guides.
   - **T** puts TPM's choice back for that control.
   - **B** or **Esc** goes back and changes nothing.

Before TPM writes to a game it makes a saved copy of your game settings. Afterwards it reads the file back to check it.

TPM keeps what you set. Setting up games again (choice 1 and AutoSync) and learning your buttons skip those controls and say `Kept your own setting for N controls.`

A control that uses a trigger or a stick is not changed here. Use TeknoParrotUI for those.

---

## If a game has the wrong control type

TPM guesses the control type from the game's buttons. To fix a wrong or missing guess, add the game to `familyOverride` in `TeknoParrot-Manager.overrides.json` (next to the script):

```json
{ "familyOverride": { "ProfileCode": "spinner" } }
```

Valid values are `button`, `driving`, `lightgun`, `trackball`, `analog` and `spinner`.

<details><summary>Details</summary>

After every real run, `TeknoParrot-Manager-controls.txt` in `<your TeknoParrot folder>\TeknoParrotManager\Reports\` lists the games and their controls. It is a record of what was set, not a test of your controls.

**Check an outside controller list (command line).** If you already have a controller list from somewhere else (for example RetroBat's `teknoparrot.yml`), you can compare it with your installed game profiles. Run:

```
.\TeknoParrot-Manager.ps1 -MappingEvidenceFile "<list>" -ValidationRoot "<TeknoParrot folder>" [-ValidationJsonPath "<details file>"]
```

It only reads. Nothing in the list is trusted or applied, and no profile is changed. The only file it writes is the details file you name.

</details>

Back to [[Home]].
