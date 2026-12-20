# Settings Reference

Open settings with **Esc → Director settings**, or from the workspace. Settings are grouped in pages; the search box finds any setting. Hover the **(?)** next to a setting to read what it does.

## Replay page

| Setting | Default | What it does |
| --- | --- | --- |
| Record replay automatically in the background | Off | Keeps a recording running |
| Save a part file every N minutes | 15 | Long recordings are saved in parts (a crash loses at most one part); parts show and play as one recording. 0 = off |
| Terrain capture | View distance | What terrain is recorded: everything loaded, or a radius |
| Snapshot radius | 4 chunks | Radius when Terrain capture is Radius |
| Range below / above | 32 / 64 blocks | Vertical band of terrain recorded around the player. Only affects new recordings |
| Max actors | 512 | Players, creatures and vehicles recorded at once. Can be changed while recording |
| Surface only (strict test) | On | Playback shows only the surface chunk + one above per 32x32 area; nothing underground. Exports ignore it |
| Skip farmland data | On | Farmland block data is not restored in replays (blocks still are) |
| Start camera at the player | On | Replays without a timeline camera start behind the recording player |
| Capture butterflies | Off | Records butterflies |
| Trim hidden terrain when saving | Off | Saves buried blocks as plain rock; smaller files |
| Capture sounds / particles | On | Records sounds and particles |
| Apply world snapshot | On | Shows recorded terrain during playback |
| Hide terrain the replay did not record | On | Hides live land around the recorded area |
| Show recorded terrain far from you | On | Builds recorded terrain on your computer on servers without VS Director |
| Jumping on the timeline | Fast | Fast: redo only changed blocks, nearby first. Near only: far terrain only when the camera comes close. Full: rebuild everything (old, slow on big recordings). Exports always use Full |
| Rebuilt first around the camera and player | 2 chunks | Area restored before playback resumes after a jump |
| Smaller area when the camera is underground | On | Uses the underground radius and only the camera's own height layers |
| Rebuilt first underground | 1 chunk | Area restored first when the camera is underground |
| Spawn ghost actors | On | Shows recorded players and creatures |
| Free-camera speed / mouse sensitivity | | Free camera feel |
| Lock input during replay | On | Your character cannot move while watching |

## Recording page

OBS WebSocket URL and password, recording frame rate, output folder, FFmpeg path, lock input while recording.

## Offscreen page

| Setting | Default | What it does |
| --- | --- | --- |
| Backend | OBS | Where offscreen video goes: OBS source or direct FFmpeg file |
| Capture director audio | On | Game sounds heard by the offscreen camera go to the OBS source |
| Mute other OBS audio | On | Mutes other OBS audio sources while recording |
| Audio at player | Off | Off: the offscreen camera hears from its own position and direction. On: it hears what your player hears |

## Interface page

Hide HUD while viewing through a camera, lock player input while viewing, switch notifications, head tracking settings.

## Accessibility page

Entity outlines (colour, thickness, through walls) and green screen support for compositing.
