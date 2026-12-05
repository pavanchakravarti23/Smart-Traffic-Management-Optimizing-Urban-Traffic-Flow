# FlowCity — Smart Traffic Management

An interactive single-page web simulation of an urban road network modelled as a weighted graph, built to teach graph traversal and shortest-path algorithms through a real-world traffic management scenario (**SDG 11: Sustainable Cities and Communities**).

## Quick Start

No build tools, dependencies, or backend required.

1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. Or serve locally:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.

## Implemented Features

- **Weighted Graph Data Structure**: Custom `Graph` (`Map`-based adjacency list) and binary `MinPriorityQueue` supporting directed (one-way) and undirected (two-way) roads with distance, base time, traffic level, and status.
- **Shortest-Path & Traversal Algorithms**:
  - **Dijkstra's Algorithm** (with min-priority queue)
  - **Yen's K-Shortest Loopless Paths** (up to 3 route alternatives with comparison cards)
  - **Breadth-First Search (BFS)** (hop count comparison)
  - **A\* Search** (admissible straight-line heuristic)
- **Live Traffic & Incident Simulation**: Click any road to change traffic (`Low ×1.0`, `Medium ×1.8`, `High ×3.0`) or set incidents (`Accident`, `Construction`, `Closed`), plus **Rush Hour**, **Clear Traffic**, **Randomize**, and **Random Incident** controls.
- **Emergency Response Mode**: Siren priority routing (`×1.0 / ×1.2 / ×1.5`), normal-vs-emergency time comparison, **Nearest Hospital** Dijkstra lookup, and ambient vehicles yielding on approach.
- **Dynamic Network Editor**: Add/drag/delete intersections and one-way/two-way roads with Undo/Redo history.
- **Educational Visualizer**: Step-by-step algorithm playback (`Step`, `Auto`, speed control), plain-English execution log, tentative distance badges, and collapsible live adjacency list.
- **Demo Scenarios**: *Morning Rush Hour*, *Bridge Accident*, *Airport Emergency*, and *Network Split* (with disconnected component tinting).

## Keyboard Shortcuts

- `Space` — Play / Pause vehicle simulation
- `E` — Toggle Network Edit mode
- `R` — Reset city network to defaults
- `Esc` — Close popovers and modals
