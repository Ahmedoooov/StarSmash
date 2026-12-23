# Star smash

A small arcade game for the browser. Fly through space, dodge the red stars, catch power-ups and smash everything while your shield is on.

Works on phones (drag) and computers (mouse). No install, no account, no tracking. Your best score stays on your own device.

## Power-ups

| Star | What it does |
|---|---|
| S | Shield: smash stars instead of dodging them |
| M | Shrinks the stars |
| G | Gravity: pushes stars away |
| 1 | Extra life, shown as a dot on your tail |
| T | Slows time |

## How it is built

- One file, `index.html`: plain JavaScript and a canvas. No build step, no dependencies.
- The music is original and is generated live by the browser. It has three instrument sets that take turns each round.
- To run it, open `index.html` in a browser.
- To host it, serve this folder as a static site (no build command, output folder `/`).

## Credits

- Breaking glass is layered from [Kenney's Impact Sounds](https://kenney.nl/assets/impact-sounds) and Wyzowl's SFX Kit (both public domain, CC0), mixed with generated sound.
- Inspired by [Sinuous](https://hakim.se/sinuous/) by Hakim El Hattab. This is a separate game with its own code, music and sounds.
