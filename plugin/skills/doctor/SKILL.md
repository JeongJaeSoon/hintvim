---
name: doctor
description: Find out why Ctrl+; or /hintvim does nothing and fix it — "hintvim not working", "Ctrl+; does nothing", "check hintvim". Runs hintvim doctor, fixes what it can, and lists the steps it cannot take.
---

# Diagnose hintvim

Run `hintvim doctor`. If the command is missing, use the `setup` skill instead.

For each `FAIL` line:

| Line | Fix |
|---|---|
| `app: not running` | `hintvim start` |
| `login item: not loaded`, `plugin: … not installed`, `mods switch: needed` | `hintvim setup` (idempotent); add `--app-only` if doctor says `plugin: skipped by setup --app-only` |
| `accessibility: not allowed` | The user turns it on in System Settings > Privacy & Security > Accessibility. If hintvim is listed and already on, the entry is for a build with a different signature (every source build gets a new one, and so does the first upgrade from one to a signed release): remove it with `-`, then `hintvim stop && hintvim start` to be asked again. |
| `claude CLI: not found` | Claude Desktop installs its own copy the first time its Code tab opens. |

Then run `hintvim doctor` again and report the result.

If every line is `ok` and hints still do not appear:

- The mod reaches the app only in a **new** Code session after setup. Ask the user to open one.
- `Ctrl+;` works only while Claude Desktop is the frontmost app.
- `~/Library/Logs/hintvim/app.log` records each start and the Accessibility state.
