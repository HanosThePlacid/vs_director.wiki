# The Replay Workspace

The workspace opens with **F9**. It has dockable windows around the game view. You can drag windows to move and dock them; the layout is remembered.

## The main areas

| Area | What it is for |
| --- | --- |
| Viewport (centre) | The game view. Shows the shot camera or the free camera |
| Replay list | Your replays, newest first, grouped by world |
| Timeline (bottom) | Time ruler, markers, and one row per track or element |
| Properties / inspector (right) | Settings of the selected element or keyframe |
| Toolbar | Play, speed, export, undo/redo and the add-element button |

## Edit and Navigation mode

- **Edit mode:** the mouse clicks panels and the timeline.
- **Navigation mode:** the mouse and movement keys fly the free camera.
- **F8** switches between them.

## Tracks, elements and keyframes

Everything you add to a replay is an **element** on the timeline:

- **Camera** elements decide what the shot sees: a fixed view, a path between keyframes, a follow rig, an orbit.
- **Effect** elements change the picture or time: FOV, shake, slow motion, colour grade, fade, title cards, weather and sky.
- **Keyframes** are points in time with a value. The camera or effect moves smoothly between keyframes.

Each preset you add creates one **group** that you can collapse. Expand it to edit the parts, or disable or delete the whole group.

## Make a camera move by hand

1. Seek to where the shot should start.
2. Press **F8**, fly the free camera to the start position, press **F8** again.
3. Use **Create path from free camera** (or add a camera element) to write the first keyframe.
4. Seek later on the timeline.
5. Press **F8**, fly to the end position, press **F8**, add a keyframe.
6. Play: the camera flies between the two keyframes. Add more keyframes for curves.
7. Select a keyframe to change its easing, speed or interpolation in the properties panel.

## Useful keyframe options

- **Ends shot:** the camera row stops at this keyframe and the next active camera row takes over.
- **Ends element:** the element stops at this keyframe.
- **Interpolation:** linear, ease, bezier or step.

## Undo

**Ctrl+Z** undoes and **Ctrl+Shift+Z** redoes replay edits. Text fields keep their own undo.

## Saving

Edits save automatically into the replay's `.timeline.json`. The replay itself is never changed by edits.
