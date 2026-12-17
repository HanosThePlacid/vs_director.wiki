# Troubleshooting

| Problem | Fix |
| --- | --- |
| F9 does nothing | Check `client-main.log` for `vsdirectorfork` under "Mods, sorted by dependency". Make sure the original VS Director is not also installed. Check the key in Settings → Controls |
| Terrain is invisible far from the recording place | Settings → Replay → "Show recorded terrain far from you" must be on. Only recorded land shows; record with a larger radius or View distance capture |
| Replay stuck on "loading remote terrain" | Wait up to 30 s; it then plays without the missing part. Terrain in another dimension cannot load on a server; use a theater world |
| Black or missing chunks | Seek a little forward and back to rebuild. Send the log if it stays |
| Downed or dead players stand idle | Update to 1.5.5 or newer |
| Blocks look wrong in another world | Run `.director dumpids` once in the recording world, and enable the same content mods |
| My mods changed after watching a replay | `.director restoremods` or the **Restore my mods** button in the pause menu |
| Own voice silent in replays | `.director voice mics`, then `.director voice set device <name>` and `.director voice set ownmic on` |
| Export has no sound | Do not leave the world right after an export; audio is still mixing |
| Export fails to start | Check the FFmpeg path in the export dialog |
| OBS does not start | Enable WebSocket in OBS, check URL and password, run `.director obs status` |
| "You do not have permission" on a server | The server runs VS Director and limits features; ask staff (see [[Server Permissions]]) |
| Jumping on the timeline is slow | Settings → Replay → "Jumping on the timeline" = Fast. `client-debug.log` says why a jump did a full rebuild ("full rebuild instead of incremental seek") |
| Camera inside rock in caves | Use a follow camera with **Trail camera**, or Smart: cave dive |
| Leaves or grass block a preset shot | Re-apply the preset (presets from before 1.5.7 lack the terrain check), or tick "Keep camera out of terrain" on the follow keyframe |
| Held lantern gives no light in a replay | Update to 1.5.7 or newer |
| Caves or underground missing in a replay | Surface only is on (default since 1.5.8). Replay panel → Replay range → untick **Surface only (strict test)** |
| OBS has no "VS Director Offscreen" source | The OBS plugin is not installed. See [[Exporting Video]] |
| Offscreen recording misses sounds | `.director offscreenaudio`; update to 1.5.8 (music, voice direction and Ricochet gunshots fixed) |
| Replay files are huge | Keep butterflies off, lower the range below/above, turn on Trim hidden terrain |

## Reporting a bug

1. Note what you did, step by step.
2. Attach `VintagestoryData/Logs/client-main.log` (and `server-main.log` for server problems).
3. If it is about one replay, say which one, or attach the replay files.
4. Report on the ModDB page's issue tracker or as a GitHub issue on HanosThePlacid/vs_director.
