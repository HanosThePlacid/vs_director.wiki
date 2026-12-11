# Exporting Video

There are two ways to get a video: the built-in **MP4 export** (needs FFmpeg) and **OBS recording**.

## MP4 export (recommended for replays)

The export renders the replay frame by frame, so the video is smooth even if your game runs slowly.

1. Install FFmpeg (see [[Installation]]).
2. Open the replay and set up your shots on the timeline.
3. Click the **Export** button in the workspace toolbar. The export dialog opens.
4. Fill in:
   - **File name** (optional): the video and its folder use this name. Existing exports are never overwritten; a new one is called `name (2)`. Several shots become `name_01`, `name_02`.
   - **Export range:** start and end in seconds. Leave the whole replay or cut a part.
   - **Resolution:** width and height, for example 1920 x 1080.
   - **Format** and frame rate.
   - **Replay audio** and **AAC kbps:** game sounds and voices in the video.
   - **Voice WAV:** additionally writes one WAV file per speaker, for editing in a video editor.
   - **Uncap FPS while exporting:** ignores the game's FPS limit so export runs as fast as your PC can.
   - **FFmpeg path:** only if FFmpeg is not on your PATH.
   - **Output directory:** automatic by default.
5. Choose **Export video tracks** (only the selected camera tracks) or **Export all**.
6. Wait. A progress bar shows. **Ctrl+F10** cancels.
7. When it finishes, a chat message tells you where the file is.

Tip: do not leave the world right after the export finishes; the audio is still being mixed for a few seconds. VS Director keeps the game open until it is done.

## OBS recording

Use OBS when you want to record live play, or your own screen layout.

1. In OBS: **Tools → WebSocket Server Settings**, tick **Enable WebSocket server**, note the port and password.
2. In the game: Esc → **Director settings → Recording**, set **OBS WebSocket URL** (for example `ws://127.0.0.1:4455`) and the password.
3. Press **Ctrl+F9** or type `.director obs start`. OBS starts recording.
4. Press **Ctrl+F9** again or type `.director obs stop`.
5. `.director obs status` checks the connection.

The companion OBS plugin (https://mods.vintagestory.at/vsdirectorobsplugins) can receive offscreen video and spatial camera audio directly from the game.
