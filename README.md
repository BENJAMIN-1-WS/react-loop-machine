<div align="center">

# Loop Machine

![React](https://img.shields.io/badge/React-086989?style=flat-square) ![Audio](https://img.shields.io/badge/Audio-343F50?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-485767?style=flat-square)

**An eight-track React mixer with a shared transport, individual mute controls and looping playback.**

[Mixer](src/components/loopMachin.jsx) · [Transport](src/components/controller.jsx) · [Tracks](src/components/playlist.jsx) · [Audio data](src/data.js)

</div>

<div align="center">

<img src="src/Screenshot%202022-01-03%20115756.png" width="780" alt="Loop Machine mixer with track rows and playback controls">

</div>

## Playing a mix

| Control | Effect |
| --- | --- |
| Play and pause | Start all tracks together or pause at the current position |
| Mute | Silence one track while the remaining tracks continue |
| Loop | Toggle repeated playback on the audio elements |
| Stop | Reload the tracks so the next take starts at the beginning |

## How the components fit together

[LoopMachin](src/components/loopMachin.jsx) places the playlist above the controller. The playlist creates the audio elements. The controller looks up those elements by the names in [data.js](src/data.js) and applies each transport action across the set.

## Restoring the demo

The repository preserves the mixer source and screenshot. Three parts of the original development setup are missing from this snapshot.

- The **package manifest** with React, React Router, React Bootstrap and Font Awesome dependencies.
- The **entry point** that mounts [App](src/App.js) inside a router.
- The **eight audio files** imported as `src/music/m1.mp3` through `m8.mp3`. Use tracks you have permission to play, preferably of equal length for looping.

The original environment used Node.js 16.13.1. The historical `npm install` and `npm start` commands depend on restoring the missing project files first.
