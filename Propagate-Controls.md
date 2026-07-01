# Propagate Controls (Mode 13)

This copies your current TeknoParrot control bindings from configured reference games to other compatible games. No games will be registered or extracted.

## Why it exists

Control propagation normally runs automatically at the end of AutoSync/Register (see [[Register]]). This mode exposes that same step as its own menu option, for when your library is already registered and you've just bound a new or updated reference game in TeknoParrotUI -- re-run propagation immediately instead of going through a full AutoSync/Register pass first.

## Behavior

Identical to the propagation step at the end of AutoSync/Register:

- The same reference-game pool (games with enough bound buttons to act as a source).
- The same per-game confirmation and hardware-mismatch warnings (check "settings that will be copied" against your real hardware before answering Y).
- The same backup-before-write safety net -- your UserProfiles are backed up before anything is changed.
- The same results reporting after propagation runs.

This mode is a thin entry point into the existing propagation pipeline, not a separate implementation of it -- both call sites share the same underlying functions, so they can't drift apart from each other.

## What stays manual

Game-specific controls that don't exist in the reference game, and any control type for which no reference has been bound yet, are reported and left for you to set manually in TeknoParrotUI.

See [[Register]] for the full control propagation explanation, and [[Home]] for the full mode list.
