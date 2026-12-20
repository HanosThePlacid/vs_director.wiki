# VS Director Fork wiki

**VS Director Fork** is a community fork of [VS Director](https://github.com/vscn-studio/vs_director) by HansJack (VSCN-Studio). It lets you record your Vintage Story gameplay as a replay, fly a camera through that replay, build shots on a timeline, and export the result as a video.

All core features (replay recording, camera paths, timeline, follow cameras, video export) are the original author's work. The fork adds server-wide recording, voice capture, 150+ camera presets (30+ smart presets that plan the shots for you), weapon camera shots, cameras that keep terrain out of the view, fast timeline seeking, smaller replay files, terrain for replays watched far away, and many fixes.

- ModDB page: https://mods.vintagestory.at/vsdirectorfork
- Source: https://github.com/HanosThePlacid/vs_director
- Report fork bugs on the ModDB issue tracker or as a GitHub issue on this repository, not to the original author.

## Guide

Read the pages in this order the first time. Each page is a step-by-step walkthrough.

1. [[Installation]]: what to download, where to put it, and how to check it loaded.
2. [[Hotkeys and Commands]]: every default key and chat command in one place.
3. [[Recording a Replay]]: record your first replay and find it again.
4. [[Watching a Replay]]: open a replay, move around in it, and control time.
5. [[The Replay Workspace]]: the panels, the timeline, tracks and keyframes.
6. [[Camera Presets]]: the preset browser and the most useful presets.
7. [[Smart Presets]]: presets that read the replay and direct the shots (tree felling, hunting, cave dive, duel...), plus trail camera, first person with hands and cutaway.
8. [[Weapon Shots]]: cinematic shots built around a player's weapon or gun.
9. [[Camera Tools Outside Replays]]: saved cameras, camera paths and follow cameras in the live game.
10. [[Exporting Video]]: MP4 export with FFmpeg, and recording with OBS.
11. [[Voice Capture]]: getting voice chat into replays and exports.
12. [[Server Recordings]]: staff tool that records every player on a server.
13. [[Replays From Other Worlds and Servers]]: watching a replay somewhere other than where it was recorded.
14. [[Server Permissions]]: who may use which camera features on a server.
15. [[Settings Reference]]: what the important settings do.
16. [[Troubleshooting]]: common problems and how to fix them.

## What's new in 1.5.9

- **(?) next to every option**: hover it to read what the option does (Settings, replay panel, View tab, export, Creation editor).
- Long recordings are saved in **15-minute parts** but show and play as one recording. If saving fails, a "Replay NOT saved" window offers **Retry save**. See [[Recording a Replay]].
- Players in replays fixed: no more leaning/lying, invisible (spectator or Dead mod), stuck prone (Downed mod) or flashing far players.
- View > World: show or hide Survival, Creative and Spectator players.
- Smart presets ask for a length (30 s to whole recording). See [[Smart Presets]].
- First-person follow "show hands": hands and item turn with the head.
- Surface only no longer cuts towers or leaves holes in canyon walls. Editing overlays are hidden in exports.

## What's new in 1.5.8

- **Surface only is on by default.** Replays load only the ground surface (plus one chunk above it for tree tops). Caves and rock underground are not shown. Turn it off for underground footage. See [[Watching a Replay]].
- Much faster loading and seeking: terrain loads ring by ring from the recording player, chunks restore in parallel, farmland data is skipped. Jumping across a 45 minute replay takes seconds.
- Up to 512 recorded actors at once (was 256); vehicles kept before creatures.
- Offscreen camera (OBS) hears from its own position or the player's; music, voice direction and Ricochet gunshots fixed. See [[Exporting Video]].
- Pausing freezes foliage, water, fog and particles. Timeline drag fixes.

## What's new in 1.5.7

- 10+ new smart presets: tree felling, mining, hunting, cave dive, cave cross-section, journey, farming, group arrival, reaction, duel, and 3 mood packs. See [[Smart Presets]].
- Every preset camera keeps rock, trunks, leaves and grass out of the view, without jitter.
- New follow options: **Trail camera**, **First person: show hands**, **Cutaway**.
- Much faster timeline seeking (Settings → Replay → "Jumping on the timeline", Fast by default).
- Held lanterns and torches light up in replays; weather is recorded.
- Server tools: player access (`/directoraccess`), anti-peeking, live spectate.

## Requirements at a glance

| What | Needed for |
| --- | --- |
| Vintage Story 1.22.x (a separate 1.21.6 / 1.21.7 build is also published) | Everything |
| VSImGui | Nothing: it is built into the fork, do not install it separately for the fork |
| FFmpeg | MP4 export |
| OBS Studio with WebSocket enabled | OBS recording |
| The mod on the server | Only for server-wide recording, remote terrain loading and server permissions |
