# Praline packing cell

[![CI](https://github.com/sergiudanstan/praline-cell/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiudanstan/praline-cell/actions/workflows/ci.yml)
[![CodeQL](https://github.com/sergiudanstan/praline-cell/actions/workflows/codeql.yml/badge.svg)](https://github.com/sergiudanstan/praline-cell/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sergiudanstan/praline-cell/badge)](https://scorecard.dev/viewer/?uri=github.com/sergiudanstan/praline-cell)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Browser digital twin of a packing cell for an artisan chocolatier. A delta robot picks pralines from the belt leaving the cooling tunnel and drops each one into one of two nests. Two Epson T3-401S SCARA robots, one on each side of the belt, take a praline from their nest, check it over a camera, and place it in their gift box following the box recipe. Pralines that fail inspection go to the reject bin. A full box leaves on its exit belt.

**[Launch the simulation](https://sergiudanstan.github.io/praline-cell/)** · [Releases](https://github.com/sergiudanstan/praline-cell/releases) · [Praline Cell Pro](https://github.com/sergiudanstan/praline-cell-pro) (related high-fidelity variant)

> Educational browser model. The schedule, interlocks and clearance tests describe the simulated cell, not a physical safety or food-production certification.

## Process overview

```mermaid
flowchart LR
  A[Pralines on belt] --> B[Delta robot]
  B --> C[Left nest]
  B --> D[Right nest]
  C --> E[SCARA A]
  D --> F[SCARA B]
  E --> G[Vision inspection]
  F --> G
  G -->|Pass| H[Gift boxes]
  G -->|Reject| I[Reject bin]
  H --> J[Exit belts]
```

## Learning features

- Three praline types (dark dome, milk praliné square, ruby heart) and a 2 × 4 box recipe: 3 dark, 3 milk, 2 ruby
- Delta inverse kinematics (3 arms, parallelogram lower links) and T3 SCARA kinematics with joint limits, for two mirrored T3s
- Scheduled program: the delta serves whichever nest frees first, with one mutex per nest
- Clearance checked over the whole cycle for delta ↔ T3-A, delta ↔ T3-B and T3-A ↔ T3-B
- Program mode (4-lane timeline, step list with SPEL+ style commands, timing, joints, report, CSV) and manual jog mode

## Quick start

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/` in a WebGL-capable browser. The simulation is a standalone `index.html` with Three.js modules loaded from a CDN. The project requires network access to the CDN; it does not connect to real robot controllers.

## Checks

```
node tests/run.mjs             # schedule, recipe, mutexes, IK, joint limits, clearance
node tests/run.mjs --perturb   # removes the nest interlock: the mutex and clearance checks must fail
```

## Development

```sh
npm ci --ignore-scripts      # test tooling only (playwright-core); the page has no npm dependencies
npm test                     # cell logic checks (node tests/run.mjs)
npm run test:perturb         # must FAIL: proves the checks can fail
npm run test:smoke           # headless Chrome: scene, playback, views, timing panel
python3 -m http.server       # then open http://localhost:8000/
```

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).

The perturbation probe must exit 1, indicating the test detects a deliberate model violation; exit 0 or 2 is not a successful negative probe. Actual hardware, regulatory and manufacturing qualification are outside the automated test scope.
