# SAT 求解器 SAT Solver (CDCL)

Single-file, zero-dependency interactive CDCL SAT solver (zh-Hant, mobile-first).

- Two-watched-literal unit propagation, VSIDS branching with phase saving
- 1UIP conflict analysis, Sörensson–Biere learned-clause minimization, backjumping
- Luby restarts, LBD-based learned-clause database reduction
- Implication-graph canvas for the deepest conflict; DIMACS-like input
- Presets: pigeonhole (UNSAT), graph coloring (K4/Petersen), random 3-SAT generator
- `window.__app` exposes `solve`, `parseDIMACS`, `bruteForce`, `verify`, generators

Open `index.html` in a browser. Non-profit educational use; not for safety-critical decisions.
