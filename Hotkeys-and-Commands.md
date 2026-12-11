# Hotkeys and Commands

All keys can be changed in the game's **Settings → Controls**. Search for "VS Director".

## Default hotkeys

| Key | What it does |
| --- | --- |
| `F9` | Open or close the director workspace |
| `F8` | Switch the workspace between **Edit** mode (mouse works on the panels) and **Navigation** mode (mouse and keys move the camera). Opens the workspace if it is closed |
| `F10` | Stop replay recording, stop the replay that is playing, or leave the current director camera |
| `Ctrl+R` | Start recording a replay |
| `Alt+S` | Stop and save the replay recording |
| `Ctrl+F9` | Start or stop OBS recording of the current view |
| `Ctrl+F10` | Stop a running replay video export |
| `Alt+1` ... `Alt+0` | Jump to quick slot 1 to 10 (saved cameras or follow cameras) |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo replay edits in the workspace |
| Keypad `*`, `5`, `0` | Head tracking: settings, recenter, enable or pause |

## Client chat commands

Type these in chat. They all start with `.director`.

| Command | What it does |
| --- | --- |
| `.director panel` | Open the director panel |
| `.director status` | Show what VS Director is doing right now |
| `.director exit` | Leave the active camera |
| `.director hud on` / `off` | Hide the HUD while viewing through a director camera |
| `.director input on` / `off` | Lock player input while viewing through a director camera |
| `.director replay record <name>` | Start a replay recording with a name |
| `.director replay stop` | Stop and save the recording |
| `.director replay list` | List your replays |
| `.director replay play <replay>` | Play a replay by name |
| `.director replay pause` | Pause or resume playback |
| `.director replay seek <seconds>` | Jump to a time in the replay |
| `.director replay speed <multiplier>` | Playback speed, for example `0.5` or `2` |
| `.director replay marker add <label>` | Add a timeline marker at the playhead |
| `.director replay marker goto <marker>` | Jump to a marker |
| `.director replay delete <replay>` | Delete a replay |
| `.director add <name>` | Save the current view as a named camera |
| `.director list` | List saved cameras |
| `.director view <name>` | Look through a saved camera |
| `.director slot <n> <camera>` | Put a camera in an Alt+number quick slot |
| `.director path ...` | Create and play camera paths (see [[Camera Tools Outside Replays]]) |
| `.director follow ...` | Create and play follow cameras (see [[Camera Tools Outside Replays]]) |
| `.director obs start` / `stop` / `status` | Control OBS recording |
| `.director voice status` | Show which voice chat mods are being captured |
| `.director voice mics` | List microphones |
| `.director voice set device <name>` | Choose the microphone used for your own voice |
| `.director voice set ownmic <on/off>` | Record your own microphone into replays |
| `.director dumpids` | Save this world's block and item names, so its replays can be watched in other worlds |
| `.director worlds` | List the worlds you have replays from |
| `.director restoremods` | Put your own mod set back after a replay switched mods |
| `.director serverreplays` | Staff: open the server recordings window |
| `.director config reload` / `save` / `status` | Reload, save or show the client config |

## Server commands (staff)

| Command | What it does |
| --- | --- |
| `/serverreplay on` / `off` | Start or stop recording every player |
| `/serverreplay status` | Recording state, voice hook, number of recordings, disk use, retention |
| `/serverreplay list` | List recordings |
| `/serverreplay keep <days>` / `forever` | Delete recordings older than this |
| `/serverreplay cap <GB>` | Total size limit (0 = no limit) |
| `/serverreplay prune` | Delete old recordings now |
| `/serverreplay notice` | Notice shown to joining players |
| `/serverreplay butterflies on` / `off` | Record butterflies (off by default) |
