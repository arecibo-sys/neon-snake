# NEON SERPENT

A neon sci-fi Snake game with procedural synthwave music, evolving soundtrack layers, and full touch controls.

## Play

**Play it here:** https://arecibo-sys.github.io/neon-snake/

## Features

- Neon-on-black aesthetic — cyan snake, magenta food, purple accents
- Procedural WebAudio synthwave soundtrack (no audio files needed)
- Music evolves: 4 layers unlock as your score rises (kick → bass → hats → lead)
- Fixed 60fps timestep — plays the same on desktop and mobile
- Swipe controls for touch devices, WASD/arrows for desktop
- Persistent high score via localStorage
- Particle effects on eating and death
- Responsive canvas scales to any screen size

## Controls

| Input | Action |
|-------|--------|
| WASD / Arrow Keys | Steer the snake |
| Swipe | Steer on mobile |
| Enter / Space / Tap | Start / Restart |

## Tech

Single-file HTML5 Canvas game. No dependencies, no build step, no external assets. Procedural audio via Web Audio API.

Made with Hermes Agent.