# FlowCity — Smart Traffic Management

<p align="left">
  <img src="https://img.shields.io/badge/Vanilla_JS-ES6+-111111?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5_%2F_CSS3-Single_Page-222222?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/Algorithms-Dijkstra_%7C_A*_%7C_Yen's_%7C_BFS-333333?style=flat-square" alt="Graph Algorithms" />
  <img src="https://img.shields.io/badge/SDG_11-Sustainable_Cities-111111?style=flat-square" alt="SDG 11" />
</p>

> An interactive single-page web simulation of an urban road network modelled as a weighted graph, built to visualize graph traversal, shortest-path routing, and emergency response prioritization (**SDG 11: Sustainable Cities and Communities**).

**Live Demo (GitHub Pages):** https://pavanchakravarti23.github.io/Smart-Traffic-Management-Optimizing-Urban-Traffic-Flow/

---

## Core Engineering & Implemented Features

- **Custom Weighted Graph & Min-Heap:** `Map`-based adjacency list (`Graph`) paired with a binary `MinPriorityQueue` supporting directed (one-way) and undirected (two-way) roads with distance, base travel time, live traffic multipliers, and road status.
- **Shortest-Path & Traversal Engine:**
  - **Dijkstra's Algorithm** using a custom binary min-priority queue
  - **Yen's K-Shortest Loopless Paths** generating up to 3 alternative routes with comparison cards
  - **A\* Search** with an admissible straight-line Euclidean heuristic
  - **Breadth-First Search (BFS)** for unweighted hop-count comparison
- **Live Traffic & Incident Simulation:** Interactive road controls (`Low ×1.0`, `Medium ×1.8`, `High ×3.0`), incident states (`Accident`, `Construction`, `Closed`), plus **Rush Hour**, **Clear Traffic**, **Randomize**, and **Random Incident** controls.
- **Emergency Response Mode:** Priority siren routing (`×1.0 / ×1.2 / ×1.5`), normal-vs-emergency travel time comparison, **Nearest Hospital** Dijkstra lookup, and ambient vehicles yielding on approach.
- **Dynamic Network Editor:** Add, drag, and delete intersections and one-way/two-way roads with full Undo/Redo history.
- **Step-by-Step Educational Visualizer:** `Step` / `Auto` playback with speed control, plain-English execution log, tentative distance badges, and a collapsible live adjacency list.

---

## Algorithm Complexity & Design Summary

| Algorithm / Structure | Role in FlowCity | Time Complexity |
| :--- | :--- | :--- |
| **Binary `MinPriorityQueue`** | Priority frontier for Dijkstra & A\* | `O(log V)` push / pop |
| **Dijkstra's Algorithm** | Optimal weighted shortest path & Nearest Hospital lookup | `O((V + E) log V)` |
| **A\* Search** | Goal-directed routing with straight-line heuristic | `O((V + E) log V)` worst-case |
| **Yen's K-Shortest Paths** | Computes top `K = 3` loopless alternative routes | `O(K · V · (E + V log V))` |
| **Breadth-First Search** | Minimum-hop baseline & connected-component discovery | `O(V + E)` |

<details>
<summary><strong>Demo Scenarios & Keyboard Shortcuts</strong> (click to expand)</summary>

### Built-in Demo Scenarios
- **Morning Rush Hour** — High-congestion arterial simulation
- **Bridge Accident** — Rerouting around closed chokepoints
- **Airport Emergency** — Priority siren routing & yield behavior
- **Network Split** — Disconnected component detection and tinting

### Keyboard Shortcuts
- `Space` — Play / Pause vehicle simulation
- `E` — Toggle Network Edit mode
- `R` — Reset city network to defaults
- `Esc` — Close popovers and modals

</details>

---

## Quick Start

Zero build tools, dependencies, or backend required.

1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. Or serve locally:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.

---

## Author

**Pavan Chakravarti** — B.E. CSE, RNS Institute of Technology, Bengaluru  
[GitHub](https://github.com/pavanchakravarti23) · [LinkedIn](https://www.linkedin.com/in/pavanchakravarti) · [Email](mailto:chakravarti.official.23@gmail.com)
