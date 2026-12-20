# Installation

## Step 1: Pick the right file

1. Open the ModDB page: https://mods.vintagestory.at/vsdirectorfork
2. Go to the **Files** tab.
3. Download the newest file whose game version matches yours:
   - Vintage Story **1.22.x**: the normal release (for example `vsdirectorfork_1.5.9.zip`).
   - Vintage Story **1.21.6 / 1.21.7**: the release tagged 1.21.x (for example `1.5.9-rc.1`).

## Step 2: Install on your computer (client)

1. Close Vintage Story.
2. Open your Mods folder. On Windows it is `%appdata%\VintagestoryData\Mods`.
3. Copy the zip into that folder. Do **not** unzip it.
4. If you have the original **VS Director** (`vsdirector_*.zip`) in the folder, remove it. The fork switches itself off when both are loaded. Both use the same `ModData/VSDirector` folder, so your replays and projects stay.
5. You do **not** need to install VSImGui for the fork. It is built into the fork's DLL.

## Step 3: Check that it loaded

1. Start the game and join a world.
2. Press **F9**. The director workspace should open.
3. If nothing happens, open `VintagestoryData/Logs/client-main.log`, search for `Mods, sorted by dependency` and check that `vsdirectorfork` is in the list.
4. If it is missing, open the in-game mod manager and make sure VS Director Fork is enabled.

## Step 4 (optional): Install on a server

You only need the server install for:

- server-wide recording of every player ([[Server Recordings]]),
- loading terrain around the replay camera on that server,
- server-managed permissions.

Steps:

1. Stop the server.
2. Copy the same zip into the server's `Mods` folder.
3. Start the server.
4. Players without the mod can still join. Players with the mod get the extra server features.

## Step 5 (optional): Tools for video export

- **MP4 export:** install FFmpeg (https://ffmpeg.org/download.html). Either put `ffmpeg.exe` on your PATH or set the FFmpeg path in the export dialog.
- **OBS recording:** install OBS Studio, open **Tools → WebSocket Server Settings**, tick **Enable WebSocket server**, and note the port and password. See [[Exporting Video]].

## Updating

1. Close the game.
2. Delete or move the old `vsdirectorfork_*.zip` out of Mods.
3. Put the new zip in.
4. Older replays keep working: new versions read old replay files.
