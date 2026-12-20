# Crimson Coast Ring Run

![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/shincanx/crimson-coast-ring-run-e3b/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/shincanx/crimson-coast-ring-run-e3b/reward.svg)

A golden-hour coastal chase flight game built for the make.fun bounty
[Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).

Pilot a big crimson biplane over a turquoise sea, a harbour town with lit
windows, a striped lighthouse island and a sandy beach. Thread eight glowing
target rings as they fall toward the lit runway, then touch down on runway 27
heading 274° before dusk closes in.

## How to play

- **← → / A D** — bank and turn
- **↑ ↓** — climb and descend (the mouse steers too)
- **Shift / Ctrl or mouse wheel** — throttle; **Space** — full throttle
- **P** — pause · **H** — help · **R** — restart · **Enter** — take off

The HUD shows altitude, speed and heading in large type, with a lit artificial
horizon, compass, throttle gauge and vertical-speed readout. Threading a ring
scores points; landing slow and aligned on runway 27 wins, the sea does not.

## Run it

Static files, no build step, no network: open `game/index.html` in a desktop
browser, or serve it with `node serve.ts` and visit http://localhost:8080.

`main.ts` (Node 22, standard library only) hands the entry in: it copies
`game/` and `screenshots/` to `$MAKEFUN_OUTPUT_DIR` (default `/output`) and
writes `dossier.json` with the vendored make.fun library.

Original code and art, drawn entirely with canvas vector shapes. MIT licensed.
