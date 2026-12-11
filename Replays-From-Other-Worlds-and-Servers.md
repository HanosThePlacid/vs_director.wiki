# Replays From Other Worlds and Servers

You can watch a replay recorded on a server while sitting in your own singleplayer world, or a replay from one world in another. This is the best way to edit long server replays without lag or other players around.

## Step by step

1. **In the world that recorded the replay**, run `.director dumpids` once. It saves that world's block and item names. New recordings do this automatically, so you only need it for old replays.
2. Create a singleplayer **theater world**:
   - Creative mode, superflat or any terrain.
   - World height at least as tall as the recording server's world (for example 2048 if the server uses that).
   - Enable the same content mods the server had, so their blocks and creatures exist.
3. Open the workspace with **F9**. Replays from other worlds show with their world name in brackets.
4. Click the replay. Blocks and items are translated to this world automatically.
5. `.director worlds` lists all worlds you have replays from and what a theater world needs.

## Missing mods

Replays remember which mods were loaded when they were recorded. If you open one without those mods:

1. The panel lists the missing mods and can offer the ModDB downloads.
2. In singleplayer it can enable the replay's mod set and reload the world in one click.
3. Afterwards, `.director restoremods` (or the **Restore my mods** button in the pause menu) puts your own mod set back.

## Watching far away on a server

On a server without VS Director, the recorded terrain is built on your computer, so the replay shows even if you stand thousands of blocks away. Only the area the replay recorded shows. Terrain in other dimensions (for example arenas) cannot be shown on a server; watch those in a theater world.
