# Settings Reference

Open settings with **Esc → Director settings**, or from the workspace. Settings are grouped in pages; the search box finds any setting.

## Replay page

| Setting | Default | What it does |
| --- | --- | --- |
| Record replay automatically in the background | Off | Keeps a recording running |
| Terrain capture | View distance | What terrain is recorded: everything loaded, or a radius |
| Snapshot radius | 4 chunks | Radius when Terrain capture is Radius |
| Range below / above | 100 blocks | Vertical band of terrain kept |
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
| Gun camera sliders | Tuned | See [[Weapon Shots]] |

## Recording page

OBS WebSocket URL and password, recording frame rate, output folder, FFmpeg path, lock input while recording.

## Interface page

Hide HUD while viewing through a camera, lock player input while viewing, switch notifications, head tracking settings.

## Accessibility page

Entity outlines (colour, thickness, through walls) and green screen support for compositing.
