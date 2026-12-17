# Watching a Replay

## Open a replay

1. Press **F9** to open the workspace.
2. Find the replay in the replay list. Replays from other worlds show their world name in brackets.
3. Click the replay to open it.
4. A loading bar shows while terrain and actors are prepared. Large replays can take a few seconds.
5. Playback starts. Your own character is hidden and the replay world replaces what you see. Your real character does not move.

## Control time

| Action | How |
| --- | --- |
| Play / pause | The play button under the viewport, or `.director replay pause` |
| Jump to a time | Click on the timeline ruler, or `.director replay seek <seconds>` |
| Speed | Speed buttons, or `.director replay speed 0.5` |
| Jump to a marker | Click the marker on the timeline, or `.director replay marker goto <name>` |
| Add a marker | `.director replay marker add <label>` at the playhead |

## Look around: the free camera

1. Press **F8** to switch to **Navigation** mode.
2. Move with your normal movement keys and look with the mouse. Jump and sneak move up and down.
3. Press **F8** again to go back to **Edit** mode, where the mouse works on the panels.
4. Change the free camera speed in Settings → Replay → **Free-camera speed**.

## Follow a player

1. Open the preset browser (see [[Camera Presets]]).
2. Pick **Follow: chase cam** or **Follow: first-person POV**.
3. Choose which actor to follow in the element's properties.

## Surface only (on by default)

Since 1.5.8 a replay loads only the **ground surface**: for every 32x32 area, the chunk that holds the surface plus the chunk above it, so tree tops are not cut off. Caves, mines and rock under the ground are **not loaded and not shown**.

- **Why:** a long replay of a big base holds thousands of chunks, most of them rock nobody sees. Skipping them means your game does not receive, unpack and build meshes for that rock (a server running VS Director does not even send it). With the other 1.5.8 changes, jumping back and forth in a 45 minute replay went from about half a minute to a few seconds.
- **Turn it off** when the replay happens underground or you want to fly through caves: replay panel → **Replay range** → untick **Surface only (strict test)**, or Settings → Replay.
- New versions switch it back on once. Turn it off again after updating if you need it off.

## Jumping around faster

Jumps only redo the blocks that changed between the two times, nearby terrain first, the rest while it plays. If a jump still takes long, check Settings → Replay → **Jumping on the timeline** (Fast is the default). See [[Settings Reference]].

## Stop watching

Press **F10**, or close the replay in the workspace. Everything the replay changed in your view is put back: blocks, entities, terrain.

## Replays on servers

On a multiplayer server your client only has the land near your real character. VS Director handles this in two ways:

- **Server runs VS Director:** the server loads the terrain around the replay camera for you (needs the Remote chunks permission).
- **Server does not run VS Director:** the recorded terrain is built on your own computer, so you can watch a replay even thousands of blocks away. Only the area the replay recorded shows. This is the setting **Show recorded terrain far from you** (on by default). Nothing is sent to the server.

While a replay plays, actions that would change the real world (placing blocks, attacking, using items) are blocked so you cannot cause anything by accident.
