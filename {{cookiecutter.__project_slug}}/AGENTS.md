# Mod Template — Agent Guidelines

> **Before writing code**, fetch and follow the canonical guides for both frameworks:
> - Trainworks-Reloaded: https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/main/AGENTS.md
> - Conductor: https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/Conductor/main/AGENTS.md

## Hard Rules (Always Apply)
- Do **not** remove `Trainworks-Reloaded` or `Conductor` dependencies or `[BepInDependency]` attributes.
- Define `GameData` in JSON—do **not** instantiate `GameData` objects in C# at runtime.
- Always build exact IDs with `StringExtensions.GetId`—do **not** match names/IDs with `EndsWith` or `Contains`.
- Treat Harmony patches as a last resort; check existing `CardTraitState`, `IRelicEffect`, `IRoomStateModifier`, and `StatusEffectState` hooks first.
- After running the game, ask the user for `BepInEx/LogOutput.log` and `logfile.log` to verify there are no errors or repeating assertions.