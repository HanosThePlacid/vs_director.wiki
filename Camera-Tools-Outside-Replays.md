# Camera Tools Outside Replays

You can also use director cameras in the live game, for example to stream or record with OBS while you play.

## Saved cameras

1. Stand or fly where you want the camera (use the free camera: **Esc → Free camera**, or F8 with the workspace open).
2. Type `.director add Tower view`.
3. Later, type `.director view Tower view` to look through it. `F10` leaves it.
4. Put it on a quick key: `.director slot 1 Tower view`, then press **Alt+1**.
5. `.director list` shows your cameras. `.director update <name>` re-captures one at the current view. `.director delete <name>` removes it.

## Camera paths

A path is a camera move through several keyframes.

1. `.director path create Flyover`
2. Move the camera to the first position and type `.director path key Flyover`.
3. Move to the next position and repeat `.director path key Flyover`. Add as many keyframes as you like.
4. `.director path play Flyover` plays it. `.director path reverse Flyover` plays it backwards. `.director path stop` stops.
5. Fine-tune:
   - `.director path interpolation Flyover bezier` (linear, ease, bezier, step)
   - `.director path loop Flyover pingpong` (once, loop, pingpong)
   - `.director path speed Flyover 0.5`
   - `.director path preview Flyover on` shows the path in the world
6. `.director path panel` opens a window with the same options.

## Follow cameras

A follow camera tracks a player or a loaded entity in the live game.

1. `.director follow create Behind Bob Bob` (camera name, then a player name, uid or entity id).
2. `.director follow play Behind Bob`.
3. Adjust while it runs: `.director follow orbit <angle>` and `.director follow distance <blocks>`.
4. `.director follow slot 2 Behind Bob` puts it on **Alt+2**.
5. `.director follow stop` or `F10` ends it.

## HUD and input while viewing

- `.director hud off` keeps the HUD visible; `.director hud on` hides it while you look through a director camera.
- `.director input on` locks your character's movement while viewing, so you do not walk off while the camera is elsewhere.

## On servers

If the server runs VS Director, these tools need permissions (see [[Server Permissions]]). If the server does not run it, they only show what your client already has loaded.
