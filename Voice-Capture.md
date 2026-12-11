# Voice Capture

VS Director records voice chat into replays and puts each voice on the speaking player, so it sounds right from any camera.

## Supported voice mods

- Aegis Voice
- RP Voice Chat
- YHPVC

## Step by step

1. Install one of the voice mods as usual and join a server where voice works.
2. Type `.director voice status`. It shows which voice mod is hooked and whether your own microphone is captured.
3. Other players' voices are captured automatically while you record a replay.
4. To also record your own voice:
   - `.director voice mics` lists your microphones.
   - `.director voice set device <microphone name>` picks the one you talk into.
   - `.director voice set ownmic on` turns your own voice capture on.
5. Record a replay and talk. Play it back: voices come from the speakers' positions.

With Aegis Voice, if no device is set, VS Director uses the microphone chosen in Aegis Voice's own settings.

## Voice in exports

- **Replay audio** in the export dialog mixes voices into the video.
- **Voice WAV** writes one clean WAV per speaker for editing.

## Server recordings

RP Voice Chat is also recorded on the server side, so voices play in server slices. `/serverreplay status` shows whether the voice hook is active.

## Troubleshooting

- Own voice is silent: your system default microphone is probably not the one you talk into. Set the device as in step 4.
- No voices at all: run `.director voice status` and check that the voice mod loaded.
