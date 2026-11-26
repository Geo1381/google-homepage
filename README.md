# Voxel Valley GP

A 3D racing game in a blocky, pixel-art style. It is one file, `index.html`, and runs in any modern browser on a computer or a phone. You don't need to install or build anything.

## Play it

- **On your computer:** download or clone this repo and double-click `index.html`.
- **As a website:** in this repo on GitHub, go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then pick the branch and the `/ (root)` folder. GitHub will give you a link you can open on your phone and share with friends.

## How to play

| Action | Keyboard | Phone |
| --- | --- | --- |
| Accelerate | `W` or `↑` | ▲ |
| Brake / reverse | `S` or `↓` | ▼ |
| Steer | `A` `D` or `←` `→` | ◀ ▶ |
| Handbrake drift | `Space` | DRIFT |
| Put car back on track | `R` | ↺ |
| Pause / sound | `P` / `M` | II / ♪ |

You start last of 5 cars. Finish 3 laps ahead of the four rivals. The yellow arrow pads give you a short speed boost. Driving on grass slows you down, and trees and rocks will stop you. **New track** generates a different circuit. Your best lap on each track is saved in your browser.

## What's inside `index.html`

The game uses [Three.js](https://threejs.org/) r128 for 3D, loaded from a CDN. Everything else is plain HTML, CSS and JavaScript. Look for these parts of the script:

- **Track:** `computeTrack()` builds a random closed loop from a seed. It rejects loops whose corners are too tight or whose sections overlap.
- **World:** `buildGround()`, `buildScenery()`, `buildMountains()` and the other `build*` functions place the voxel tiles, trees, rocks, crystals, grandstand and start gantry.
- **Driving:** `stepCar()` is the arcade physics. It handles acceleration, braking, grip and drifting.
- **Rivals:** `aiInput()` steers the computer cars toward a point ahead on the track. Before each corner, it brakes to a speed calculated for that corner.
- **Race rules:** `trackCar()` and `checkLaps()` track position and laps. Cutting across the grass doesn't count as progress.
- **Tuning:** the constants near the top of the script (`MAX_SPEED`, `ACCEL`, `STEER_RATE`, `LAPS`, `DIFFS`) change how the game feels.

## Ideas for what to build next

Ask Claude for one change at a time, then play-test it. For example:

- "Add a ghost car that replays my best lap."
- "Add a nitro meter that fills while I drift and empties when I press Shift."
- "Add a night mode with headlights and a starry sky."
- "Let me pick my car's color on the menu."
- "Add a time-trial mode with no rivals."
- "Make some tracks hilly instead of flat."
