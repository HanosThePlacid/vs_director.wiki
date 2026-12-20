# Recording a Replay

A replay is not a video. It stores what happened: positions, animations, held items, blocks, sounds, particles and voices. Because of that you can watch it later from any camera angle.

## Record your first replay

1. Join a world (singleplayer or a server).
2. Press **Ctrl+R**, or type `.director replay record My first replay`.
3. A recording notice appears. Play normally: walk, fight, build, talk.
4. Press **Alt+S** (or `F10`, or `.director replay stop`) to stop and save.
5. Press **F9** to open the workspace. The replay is at the top of the replay list.

If you do not give a name, the replay is named `Replay yyyy-MM-dd-HH:mm:ss`.

Long recordings are saved in parts every 15 minutes (Settings > Replay). The parts appear and play as one recording. If a save fails (disk full, folder blocked), a **Replay NOT saved** window appears: fix the problem and click **Retry save**; the recording stays in memory until then.

## What gets recorded

- You, other players, animals and monsters near you, dropped items.
- Animations, including modded weapons and the death animation.
- Held items, armour and clothes.
- The terrain around you when recording starts, plus terrain you or the camera reach later.
- Every block change (mining, building, doors, chests).
- Sounds, particles, footsteps and the red damage tint.
- Voice chat, if a supported voice mod is installed (see [[Voice Capture]]).

Only what your client receives from the server can be recorded. A player 500 blocks away that your game never loaded is not in your replay. For a recording of everyone, use [[Server Recordings]].

## Terrain capture settings

Open the settings with **Esc → Director settings** and go to the **Replay** page.

| Setting | What it does |
| --- | --- |
| Terrain capture | **View distance** (default) records everything your game has loaded. **Radius** records a square of chunks around you |
| Snapshot radius | Size of that square when Terrain capture is Radius |
| Range below / above | How many blocks below and above you are kept. Default 100. Lower values give smaller files |
| Capture butterflies | Off by default. Butterflies are decoration but took a big share of file size |
| Trim hidden terrain when saving | Off by default. Buried blocks nobody can see are saved as plain rock, making files smaller. A free camera inside the ground will see plain rock |

## Auto recording

Settings → Replay → **Record replay automatically in the background** keeps a recording running, so you never miss a moment. Keep an eye on disk space.

## Where replays are stored

`VintagestoryData/ModData/VSDirector/Replays/<server name>_<date>_<id>/` (one folder per world). Each replay is a `.vsdreplay` file plus small `.meta.json` and `.timeline.json` files that hold your edits. Copy all files with the same name to move a replay to another computer.

## Auto highlights

While you record, the replay gets markers for each player's first copper, first tin, first clay, first loose chest and first trader. They show on the timeline so you can jump straight to them.
