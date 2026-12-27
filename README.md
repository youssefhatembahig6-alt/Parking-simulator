# Parking Simulator

An interactive 2D **Parking Simulator** built in a single self-contained HTML file (`parking-simulator.html`) with zero external dependencies.

## Features

- **Ackermann Bicycle-Model Steering Physics**: Realistic turning radius, front-wheel visual rotation, smooth throttle/braking, handbrake, and smart auto-reverse shifting.
- **Exact Collision & Ultrasonic Parking Sensors**: Oriented Bounding Box (SAT) and circle collision detection with visual proximity radar arcs, synthesized Web Audio sensor beeps, sparks, and integrity tracking.
- **Dynamic Trajectory Guidelines**: Live curved wheel-path projections (with backup-camera distance bars in Reverse).
- **6 Progressive Parking Challenges**:
  1. **Easy Pull-In** — Open supermarket parking lot warm-up.
  2. **Reverse Bay** — Back into a perpendicular stall with headlights facing out.
  3. **Parallel Street** — Classic curbside parallel parking alongside oncoming street traffic.
  4. **Mall Garage** — Underground concrete garage with pillars and a tight turnaround.
  5. **Diagonal Traffic** — 45° angled bays across two live traffic lanes.
  6. **VIP Valet Gauntlet** — Cone chicane, crossing shuttle, and a reverse-only VIP spot between bollards.
- **3-Star Scoring & Persistence**: Rated on completion time, alignment accuracy, and zero-bump precision (saved in `localStorage`).
- **Keyboard & Touch/Pointer Controls**: Full keyboard support plus toggleable on-screen steering and pedal buttons.

## Quick Start

Open [`parking-simulator.html`](parking-simulator.html) directly in any modern web browser — no build step or server required.

## Controls

| Input | Action |
| --- | --- |
| `W` / `↑` | Gas / Drive forward (brakes when reversing) |
| `S` / `↓` | Brake / Reverse (shifts into Reverse after stopping) |
| `A` / `←` and `D` / `→` | Steer left / right |
| `Space` | Handbrake / Lock park |
| `R` | Restart current level |
| `H` | Toggle trajectory guidelines |
| `M` | Toggle sound & sensor beeps |
| `Enter` | Advance / retry from end-of-level dialog |
