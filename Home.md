# VS Director Fork wiki

**VS Director Fork** is a community fork of [VS Director](https://github.com/vscn-studio/vs_director) by HansJack (VSCN-Studio). It lets you record your Vintage Story gameplay as a replay, fly a camera through that replay, build shots on a timeline, and export the result as a video.

All core features (replay recording, camera paths, timeline, follow cameras, video export) are the original author's work. The fork adds server-wide recording, voice capture, 140+ camera presets, weapon camera shots, smaller replay files, terrain for replays watched far away, and many fixes.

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
7. [[Weapon Shots]]: cinematic shots built around a player's weapon or gun.
8. [[Camera Tools Outside Replays]]: saved cameras, camera paths and follow cameras in the live game.
9. [[Exporting Video]]: MP4 export with FFmpeg, and recording with OBS.
10. [[Voice Capture]]: getting voice chat into replays and exports.
11. [[Server Recordings]]: staff tool that records every player on a server.
12. [[Replays From Other Worlds and Servers]]: watching a replay somewhere other than where it was recorded.
13. [[Server Permissions]]: who may use which camera features on a server.
14. [[Settings Reference]]: what the important settings do.
15. [[Troubleshooting]]: common problems and how to fix them.

## Requirements at a glance

| What | Needed for |
| --- | --- |
| Vintage Story 1.22.x (a separate 1.21.6 build is also published) | Everything |
| VSImGui | Nothing: it is built into the fork, do not install it separately for the fork |
| FFmpeg | MP4 export |
| OBS Studio with WebSocket enabled | OBS recording |
| The mod on the server | Only for server-wide recording, remote terrain loading and server permissions |
