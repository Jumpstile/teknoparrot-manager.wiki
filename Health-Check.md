# Library Health Check (Mode 10)

Mode 10 is a read-only status check across your whole registered library. It does not extract, register, repair, propagate controls, or touch the network -- safe to run any time, as often as you like.

---

## What it reports

**Registration status.** How many registered profiles have a valid, broken, or empty `GamePath`, the affected profile codes, and the summary line from your last full AutoSync/Register run.

**Optional-feature coverage.** How many registered games are eligible for each optional feature but don't have it applied yet, checked entirely locally with no network access:

| Feature | What is checked |
|---|---|
| [[GPU Fix]] | Registered games with a GPU fix field in their profile that isn't set to your detected vendor |
| FFB Blaster | Registered games with a native FFB Blaster field that isn't enabled yet |
| [[dgVoodoo2]] | Registered games that import a legacy DX8/DirectDraw/Glide API but don't have the matching DLL deployed |
| [[Postgres Setup]] | Whether the PostgreSQL service is installed/running, and how many registered games still need a database password configured |

Third-party FFB plugin coverage is not included here, since checking it requires a live lookup against the plugin's GitHub repository -- use [[FFB Setup]] (mode 8) for that instead.

**Informational install counts.** How many registered games have [[ReShade]] or [[BepInEx]] installed. These are reported purely as counts, not flagged as something to fix -- both are per-game choices rather than a clear right-or-wrong answer, unlike the coverage checks above.

---

## What it does not do

- Does not extract, register, or repair anything.
- Does not propagate controls.
- Does not access the network -- every check reads local files and your local TeknoParrot installation only.
- Does not write, back up, or change any file. There is nothing to undo after running it.

---

## Running it

Choose **mode 10** from the main menu. It runs immediately and returns to the menu when done -- no prompts, no confirmations needed.

---

## When to use it

- Quick sanity check after a big AutoSync/Register run, without re-running the whole thing.
- Before deciding whether to run [[GPU Fix]], [[dgVoodoo2]], [[Postgres Setup]], or FFB Blaster setup -- see exactly how many games are still missing each one first.
- Any time you just want a snapshot of library status without changing anything.
