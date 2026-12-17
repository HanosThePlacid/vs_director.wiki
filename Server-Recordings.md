# Server Recordings

With VS Director installed on the server, the server can record **every player at once**, all the time. Staff can later cut out any moment and watch it like a normal replay, with every camera tool. Useful for griefing reports, PvP disputes, events and highlight videos.

This page is a full walkthrough: install, permissions, turning it on, watching, and a test plan for server owners who want to try it and report back.

## 1. Install on the server and on staff clients

1. Download from https://mods.vintagestory.at/vsdirectorfork → **Files**, the file matching the **server's** game version:
   - Vintage Story **1.22.x**: `vsdirectorfork_1.5.8.zip` (or newer)
   - Vintage Story **1.21.6 / 1.21.7**: `vsdirectorfork_1.5.8-rc.1.zip` (or newer rc)
2. Put the zip in the server's `Mods` folder. Do not unzip it. Remove older `vsdirectorfork_*.zip` files. Restart the server.
3. Check `server-main.log`: `vsdirectorfork` must be listed under "Mods, sorted by dependency".
4. Staff who will watch recordings put the **same zip** in their own `Mods` folder. Client and server must run the same version.
5. Players without the mod can still join. Players who have it must use the same version as the server.

## 2. Permissions

| What | Who / privilege |
| --- | --- |
| `/serverreplay` commands (turn on/off, retention) | Admins (`controlserver` privilege) |
| Open the server recordings window, watch and save slices | `vsdirector.server-replays` |
| Load terrain far from your own character while watching | `vsdirector.remote-chunks` |

Grant them to your staff role, for example:

```
/role <staffrole> privilege grant vsdirector.server-replays
/role <staffrole> privilege grant vsdirector.remote-chunks
```

Players get the change right away; they do not need to rejoin. See [[Server Permissions]] for every privilege.

## 3. Turn recording on

1. `/serverreplay on`
2. Optional but recommended: tell players they are recorded.
   `/serverreplay notice Gameplay on this server is recorded for moderation.`
   Joining players see this message.
3. Set retention so the disk does not fill up:
   - `/serverreplay keep 7`: delete recordings older than 7 days (`keep forever` keeps everything).
   - `/serverreplay cap 20`: keep the total under 20 GB (`cap none` removes the cap).
   - `/serverreplay prune`: clean up now.
4. `/serverreplay status` shows whether recording is on, how much is stored, and the limits.
5. `/serverreplay list` lists the stored recordings. `/serverreplay off` stops recording.

The same settings are in the staff settings panel of the server recordings window (on/off, keep days, size cap, notice text, prune).

## 4. What the server records

Player positions and head direction, armour and clothes, held items, attack and death animations (including modded weapons), mobs, sounds, particles, footsteps, the red damage tint, block changes, and RP Voice Chat voices.

## 5. Watch a moment

1. In game, type `.director serverreplays`. The server recordings window opens (staff only).
2. Choose who to include:
   - **One player:** follow a single player.
   - **Several players:** tick the players you want; their recordings are merged.
   - **Everyone:** every player, even in different dimensions or far apart.
3. Choose the time range, or press **Last 5 / 15 / 30 min** to cut what just happened. The recording keeps running.
4. Press **Watch** to open the slice right away, or **Save** to keep it.
5. Saved slices appear in your replay list (**F9**) under "Server recordings".

While watching, everything from [[Watching a Replay]], [[Camera Presets]], [[Smart Presets]] and [[Exporting Video]] works.

**Surface only (default since 1.5.8):** replays show only the ground surface; caves and anything underground are hidden. If the moment happened underground, untick **Surface only (strict test)** in the replay panel under **Replay range** first.

## 6. Test plan (for server owners trying it out)

### Make a test session (10 to 15 minutes)

Best with 2 or 3 players online. Note roughly the time of each step.

1. Walk and run around; ride a boat or cart if you have one.
2. Break and place blocks; build something small.
3. Fight mobs, fight each other, die once (and get downed, if your server uses a downed mod).
4. Shoot guns if the server has a weapons mod (for example Ricochet).
5. Talk in voice chat (RP Voice Chat).
6. Split up so players are far apart; if possible one player goes into another dimension.

### Watch it back

1. `.director serverreplays` → **Everyone** → **Last 15 min** → **Watch**.
2. Repeat with **One player** and with **Several players**.
3. Try play, pause and jumping back and forth on the timeline.
4. Press **F8** for the free camera and fly to each player.
5. Add a follow camera on another player (preset browser → **Follow: chase cam**).
6. Try one smart preset (for example duel or hunting).
7. Optional: export a short MP4 (needs FFmpeg, see [[Exporting Video]]).
8. **Save** one slice and open it again from the replay list.

### Checklist

| # | Check | Pass / fail |
| --- | --- | --- |
| 1 | Players move correctly, look the right way, wear the right armour, hold the right items | |
| 2 | Attacks, deaths and downed players animate | |
| 3 | Mobs are there and move | |
| 4 | Block breaking and placing happens at the right time | |
| 5 | Sounds: footsteps, hits, gunshots, mobs | |
| 6 | Voice chat is heard and comes from the right player | |
| 7 | Terrain loads around each player, no big holes | |
| 8 | Jumping on the timeline takes seconds, not minutes | |
| 9 | Players far apart or in another dimension show up with **Everyone** | |
| 10 | Server stays smooth while recording (TPS, lag); note the player count | |
| 11 | Size of the recordings folder after the session (`/serverreplay status`) | |

### Send feedback

Post on the ModDB issue tracker or as a GitHub issue:

- The checklist, and for every fail: what went wrong and the time in the replay.
- Screenshots or a short clip of problems.
- Logs: `client-main.log` (your `VintagestoryData/Logs`) and the server's `server-main.log`.
- Player count and how long recording ran.
- Output of `/serverreplay status` and `/serverreplay list`.
- Game version, mod version, and other mods on the server.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `.director serverreplays` says no permission | Grant `vsdirector.server-replays` to your role |
| Window opens but the list is empty | `/serverreplay status`: recording must be on, and something must have happened since |
| Mod version mismatch when joining | Client and server must use the same vsdirectorfork zip |
| Terrain missing far from you | Grant `vsdirector.remote-chunks`; wait a few seconds for it to load |
| Caves or underground missing | Untick **Surface only (strict test)** (replay panel → Replay range) |
| Disk filling up | `/serverreplay keep <days>`, `/serverreplay cap <GB>`, `/serverreplay prune` |

## Commands

See the server table in [[Hotkeys and Commands]].
