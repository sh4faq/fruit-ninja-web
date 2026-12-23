# Fruit Ninja, by hand

A Fruit Ninja clone you play with your own fingers. The webcam tracks your hand and you slice fruit by swiping in the air. A second tracker follows your face and shifts the 3D box behind the fruit as you move your head, so the screen looks deep.

![A round in progress: sliced fruit, a three times combo and the webcam picture at the bottom](docs/game.jpg)

Plain JavaScript, HTML and CSS, about 5,000 lines, with no framework and no build step.

## Play it

1. Clone the repo and start any static server in the folder, for example `python -m http.server 8000`
2. Open `http://localhost:8000` in Chrome and allow the camera
3. Show your hand and swipe to slice

The tracking runs in your browser. It loads the MediaPipe models from a CDN, so it needs internet.

## Modes

| Mode | Rules |
|---|---|
| Classic | Three lives. Miss a fruit and you lose one. A bomb ends the game. |
| Arcade | 60 seconds, with special fruit for freeze, frenzy and double points. A bomb costs 10 points. |
| Zen | 90 seconds, no bombs. |

## How it works

- `js/handTracking.js` uses MediaPipe Hands for the fingertips and MediaPipe Face Detection for the head position
- `js/game.js` runs the game loop, the modes, the scoring and the 3D box
- `js/fruit.js`, `js/effects.js` and `js/utils.js` hold the fruit, the effects and the settings
- The fruit, the effects and the 3D box are drawn on a 2D canvas, and the menus and the score are HTML and CSS

There is also a [Java version](https://github.com/sh4faq/fruit-ninja-hand-tracking), made for my Video Game Programming class.
