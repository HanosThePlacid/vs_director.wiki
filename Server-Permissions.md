# Server Permissions

When the server runs VS Director, it decides which director features each player may use. When the server does **not** run it, the client allows everything locally (but only on data the client already received).

## Defaults

- **Admins** (role `admin` or the `controlserver` privilege) can use everything.
- **Ordinary players** only get current-view offscreen rendering. Free camera, follow cameras, replays and the rest need a privilege.

## The privileges

| Privilege | Allows |
| --- | --- |
| `vsdirector.free-camera` | Free camera |
| `vsdirector.cameras` | Saved camera library |
| `vsdirector.paths` | Camera paths |
| `vsdirector.follows` | Follow cameras (third-person and first-person cameras on other players) |
| `vsdirector.replay-capture` | Recording replays |
| `vsdirector.replay-playback` | Watching replays |
| `vsdirector.remote-chunks` | Server loads terrain around the director camera |
| `vsdirector.actor-recording` | Performance recording that moves the player |
| `vsdirector.model-outlines` | Entity outlines |
| `vsdirector.through-wall-outlines` | Outlines through walls |
| `vsdirector.offscreen-current` / `vsdirector.offscreen-sources` | Offscreen rendering |
| `vsdirector.server-replays` | Server recordings window |

## Example: cameras only for spectators

Goal: content creators in a spectator role may use free and follow cameras, normal players may not (so nobody can peek into caves).

1. Make sure VS Director is installed on the server.
2. Create or pick a role for spectators in `serverconfig.json` (or use an existing one).
3. Grant the privileges to that role, for example with the game's role commands:
   - `/role <spectatorrole> privilege grant vsdirector.free-camera`
   - `/role <spectatorrole> privilege grant vsdirector.follows`
   - add `vsdirector.replay-playback`, `vsdirector.remote-chunks` and others as needed.
4. Or grant to one player: `/player <name> privilege grant vsdirector.free-camera`.
5. Normal players keep only the defaults and get "you do not have permission" when they try.

`/help role` and `/help player` list the options. `/player <name> privilege revoke <privilege>` takes one away again.

## Notes

- Permissions only apply on servers that run VS Director. On a server without it, nothing stops a client from using its own camera tools.
- Admins can also set permissions per player from the director's permission panel in game.
