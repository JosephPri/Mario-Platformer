# Mario Platformer

A platformer programmed in Processing, loosely based on Nintendo's Super Mario Bros.

Click **[here](https://josephpri.github.io/Mario-Platformer/)** to play it in the browser (via GitHub Pages).

<p align="center">
  <img src="docs/screenshots/gameplay.gif" alt="Gameplay" width="400">
</p>

<p align="center">
  <img src="docs/screenshots/start.png" alt="Starting area" width="32%">
  <img src="docs/screenshots/thwomps.png" alt="Underground with thwomps" width="32%">
  <img src="docs/screenshots/water.png" alt="Water and ice" width="32%">
</p>

## Features

- **Three enemy types:** goombas you can stomp, hammer bros that throw hammers, and thwomps that slam down when you walk under them.
- **Varied terrain:** lava, spikes, slippery ice, trampolines and bridges that collapse when you step on them.
- **Swimming:** water lowers gravity and slows you down.
- **Checkpoints and coins:** flags save your respawn point, and collecting all 5 coins wins the game.

## Technical details

- **Physics engine:** built on Fisica (Box2D), using friction for ice, bounce for trampolines, and sensors for water, lava and coins.
- **Class inheritance:** every enemy and animated tile extends one base class with shared collision checks, and overrides its own behaviour.
- **Sprite animation:** characters cycle through frame arrays and are flipped pixel by pixel to face the direction they're moving.
- **Camera:** follows the player with zoom and stops at the edges of the level.
- **Image-based level loading:** the level is drawn as a small pixel image, and each pixel's colour becomes a tile or enemy. Neighbouring pixels decide which edge texture to use, so a new level is just a new image.

<p align="center">
  <img src="docs/screenshots/level-map.png" alt="The level's map image (left) and the level it builds (right)" width="100%">
</p>

> ## Web version
> Processing runs on Java, so it can't run in a browser. I used Claude to port it to [p5.js](https://p5js.org/), which is the JavaScript version of Processing, allowing it to be playable in a browser. Fisica doesn't work in the browser, so the web version uses a simple custom physics engine instead. The `.pde` files are the original source.
