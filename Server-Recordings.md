# Server Recordings

With VS Director installed on the server, the server can record **every player at once**, all the time. Staff can later cut out any moment and watch it like a normal replay. Useful for griefing reports, PvP disputes, events and highlight videos.

## Turn it on

1. Install the mod on the server (see [[Installation]]) and restart.
2. As an admin, type `/serverreplay on`.
3. Optional but recommended: `/serverreplay notice` sets a message telling joining players that gameplay is recorded.
4. Set retention so the disk does not fill up:
   - `/serverreplay keep 7` deletes recordings older than 7 days (`forever` keeps everything).
   - `/serverreplay cap 50` keeps the total under 50 GB.
   - `/serverreplay prune` cleans up now.

## Watch a moment

1. In game, type `.director serverreplays`. The server recordings window opens (staff only).
2. Choose who to include:
   - **One player:** follow a single player.
   - **Several players:** tick the players you want; their recordings are merged.
   - **Everyone:** every player, even in different dimensions or far apart.
3. Choose the time range, or press **Last 5 / 15 / 30 min** to cut what just happened. The recording keeps running.
4. Press **Watch** to open the slice right away, or **Save** to keep it.
5. Saved slices appear in your replay list under "Server recordings". Everything from [[Watching a Replay]] and [[Camera Presets]] works on them.

## What the server records

Player positions and head direction, armour and clothes, held items, attack and death animations (including modded weapons), mobs, sounds, particles, footsteps, the red damage tint, block changes, and RP Voice Chat voices.

## Settings window

The server recordings window also has a staff settings panel: recording on/off, keep days, size cap, notice text and a prune button.

## Commands

See the server table in [[Hotkeys and Commands]].
