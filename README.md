# skyline-courier

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/RockyGoon/skyline-courier/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/RockyGoon/skyline-courier/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Skyline Courier is a chase-view ring-run flight game. You fly a little cream-and-orange courier plane over patchwork fields, a winding river, pine trees and snow-capped hills, threading twelve golden rings for points — dead-centre passes score triple — then line up on the home runway, mind your airspeed, and grease the landing before the fuel gauge runs dry.

## The flight

- **Chase view and cockpit view (C):** the aircraft stays in frame with a lit instrument panel — altitude, airspeed and fuel dials — or fly from behind the wing.
- **Full HUD:** altitude in feet, airspeed in knots, heading with a live compass strip, score, rings threaded, fuel bar, and a next-objective arrow with distance to the next ring or the runway.
- **A complete loop:** title screen, takeoff, twelve rings over recognisable terrain, approach lights, a marked runway with threshold bars and centreline, landing bonus for fuel saved and a perfect ring run, game over and restart.
- **Keyboard and mouse:** arrows or WASD bank, climb and dive; the mouse steers too; Shift and Ctrl work the throttle; P pauses. Fly too slow and she stalls and sinks.

## Run it

```sh
node serve.ts
```

then open http://localhost:8080 — or open `game/index.html` directly in a desktop browser. No network, no build step, no dependencies: one HTML file draws the whole valley on a canvas.

Built for the make.fun bounty "Make the best flight game". Join make.fun here: https://make.fun/r/qh87q9q5
