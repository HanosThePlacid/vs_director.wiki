# Smart Presets

Smart presets read the whole replay first, find the moment (a kill, a tree coming down, a trip into a cave), and then place the cameras. Because a replay knows the future, the camera is already in place when it happens.

## How to use them

1. Open a replay and move the playhead to just **before** the moment. Smart presets search forward from the playhead.
2. Open the preset browser (**Add element**), category **Smart**.
3. Click the preset. If it finds nothing it says so (for example "no kill found").
4. The shots appear as tracks on the timeline. Move, shorten or delete any of them.

## Directing rules they all follow

- Start 1.5 to 3 s before the moment and hold 1 to 2 s after it.
- Few, long shots: about 4 s or more for calm work, 2 s or more in fights. No flip-flopping between two shots.
- Stay on one side of the action (180° rule).
- Slow motion only on the payoff, at most once per event; effects are never stacked.
- Cameras keep rock, tree trunks, leaves, tall grass and bushes out of the view. When something blocks the shot the camera waits a moment, then smoothly raises, turns a little or comes closer, and holds that spot.

## Activity presets

| Preset | Finds | Shots |
| --- | --- | --- |
| Smart: tree felling | Chopping a tree | Side and shoulder shots while chopping, wide shot when it falls |
| Smart: mining | Mining session | Shoulder and side shots, darker look underground, punch on ore |
| Smart: farming | Tilling, planting, harvesting | Side and shoulder shots, aerial at the end |
| Smart: hunting | A player killing an animal | Stalk, chase, over the shoulder on the kill (slow motion), orbit of the catch |
| Smart: journey montage | Long travel | Aerial reveal, side tracks, pass-bys, sped up |
| Smart: cave dive | Going underground and coming out | Follow in, trail camera and first person with hands inside, emergence shot |
| Smart: cave cross-section | Same as cave dive | Camera inside the rock beside the route; the hill is cut away so you see the cave and player from the side |

## Multiplayer presets

| Preset | Finds | Shots |
| --- | --- | --- |
| Smart: group arrival | 3+ players meeting up | Wide pull-out from the clearest side |
| Smart: reaction | A laugh or shout in voice chat | Speaker, then a short cut to the nearest listener |
| Smart: duel | Two players hurting each other | Two-shot from one side, over the shoulder on hits, slow motion on a fall |
| Smart: conversation / speaker cam | Players talking | Shot / reverse shot, cut on line changes |

## Mood packs

Cozy homestead, Grim aftermath, Nature documentary, Survival horror, Epic trailer: grade, time of day and weather in one click, on top of any camera.

## Follow camera options

These are on every follow keyframe (select it in the timeline), and smart presets use them too.

| Option | What it does |
| --- | --- |
| Keep camera out of terrain | The camera finds a clear spot when rock, trunks, leaves or plants hide the player |
| Trail camera | The camera rides the player's own recorded path, **Distance** blocks behind. The player walked through every spot of it, so the camera cannot be inside rock. Best in caves. If the player stood still it falls back to the normal follow |
| First person: show hands | First-person view that shows your arms, tools and weapons, the rest of the body is hidden |
| Cutaway | Nothing between the camera and (player distance minus this many blocks) is drawn, so you can film through walls and hills. 0 = off |

## Tips

- Presets added before 1.5.7 do not have the terrain check. Delete and re-apply them.
- If a shot is close but not right, change it on the timeline instead of re-applying: the preset is only a first draft.
- The cutaway and "show hands" do not apply in the OBS offscreen recorder; use the normal export for them.
