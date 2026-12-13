Archiving the repo. More complete fix can be found there: https://github.com/lazytracker/crimson-collection-207-fix

# Crimson Collection 1.3.10 patch for Crimson Desert 2.07.x

Crimson Desert 2.07 removed the class names that Crimson Collection v1.3.10 used to find
the pin marker handlers and the player's misc-actor component. This script patches your
local `CrimsonCollection.asi` to find them directly instead.

**Solution found by Echiryuutei.** This script just applies it safely.

## Requirements

- Crimson Collection **v1.3.10** exactly (the script refuses any other version)
- Crimson Desert **2.07.x**
- Python 3.8 or newer
  - Windows: install from [python.org](https://www.python.org/downloads/) and tick *"Add python.exe to PATH"*
  - Linux: already installed

## Use

1. Close the game.
2. Open a terminal in this folder and run:
   ```
   python patch_crimson_collection.py
   ```
   (`python3` on Linux.)
3. On the first run it asks for the path to `CrimsonDesert.exe` and `CrimsonCollection.asi`.
   Pasting the `bin64` folder works for both, and pressing Enter accepts the suggested path.
   Your answers are saved in `patch_config.json` and reused next time.
4. Wait for `Patched ...`, then start the game.

| Command | What it does |
|---|---|
| `python patch_crimson_collection.py --dry-run` | Run all checks, write nothing |
| `python patch_crimson_collection.py --restore` | Put the original mod back from the `.bak` |
| `python patch_crimson_collection.py --reconfigure` | Ask for the paths again |

## Safety

- Writes nothing unless every check passes: mod version, the expected original bytes,
  and the game code it looks for.
- Saves the original as `CrimsonCollection.asi.bak` before patching (an existing backup is never overwritten).
- Safe to run more than once. After a game update, run it again: it re-patches from the backup.
- When an official Crimson Collection update comes out, install it instead. The script won't touch other versions.

## Troubleshooting

- **`Fatal Python error: Failed to import encodings module`** (Linux): your terminal was opened
  from an AppImage. Use a fresh terminal, or run
  `env -u PYTHONHOME -u PYTHONPATH python3 patch_crimson_collection.py`.
- **`ABORTED: ...`**: nothing was changed. The message says which check failed
  (usually a different mod version or game build).
