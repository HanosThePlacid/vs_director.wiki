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

## Offscreen camera with OBS (record a second camera while you play)

The offscreen camera renders a saved camera in the background and sends video and audio to OBS, while you keep playing normally.

1. Download the OBS plugin: https://mods.vintagestory.at/vsdirectorobsplugins
2. Close OBS. Extract the zip into the OBS install folder (for example `C:\Program Files\obs-studio`). Check that `obs-plugins\64bit\vsdirector-obs.dll` and `data\obs-plugins\vsdirector-obs\locale` now exist.
3. Start OBS. Help → Log Files → View Current Log must contain `[VS Director] Offscreen video/audio source loaded`.
4. In OBS: Tools → WebSocket Server Settings → enable the server (port 4455). Show Connect Info → copy the password.
5. In the game: F9 → Settings → Offscreen: paste the password; URL `ws://127.0.0.1:4455`.
6. Make a camera: Esc menu → type a camera name → **Create camera**.
7. Esc menu → pick the camera as source → **Offscreen render**. The "VS Director Offscreen" source appears in OBS and OBS records.
8. Stop with Esc → **Stop recording**.

**Audio:** by default the camera hears from its own position and direction (sounds to its left come from the left). Turn on Settings → Offscreen → **Audio at player** to hear what your player hears instead. Without VS Director on the server the camera only hears sounds near your player. With it on the server (and the `vsdirector.remote-chunks` privilege) sounds near the camera are forwarded too. `.director offscreenaudio` shows what the camera hears and why.
