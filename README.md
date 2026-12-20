# Side-Scrolling Platform Game

A 2D side-scroller built in p5.js. Run through a hand-drawn landscape, jump over canyons, dodge enemies and collect coins on the way to the flagpole.

![Gameplay](docs/gameplay.png)

## Features

- Side-scrolling camera that follows the character through a level wider than the screen
- Scenery drawn with p5.js shapes: mountains, trees, clouds and the sun
- Character animations for standing, walking, jumping and falling
- Collectable coins that add to the score
- Canyons you can fall into, which cost a life
- Patrolling enemies, and touching one also costs a life
- Three lives, shown as tokens in the top-right corner
- A flagpole at the end of the level, with a win or lose screen

## Controls

| Key | Action |
|-----|--------|
| ← / → | Move left / right |
| ↑ | Jump |

## Run it

Open `index.html` in a browser. p5.js is included in `libraries/`, so it works offline. You can also serve the folder:

```bash
python3 -m http.server 8000
```

## Tech stack

- JavaScript
- [p5.js](https://p5js.org/) 1.4

## What I learned

- Structuring a game loop around `draw()`: update the state, check collisions, then render
- Moving the camera with `translate()` so the world scrolls while the HUD stays fixed
- Using constructor functions (the enemies) and arrays of objects for level data

## Background

This was my first game. I built it for the Introduction to Programming I module of my BSc Computer Science (University of London).
