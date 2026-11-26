# AI Search, Optimisation and Game Theory

Classical AI techniques applied to puzzles and a drone-delivery routing problem.

> Coursework for COMP3410 (Planning and Decision Making under Uncertainty), Macquarie University, 2025.

## 1. Drone delivery routing: [`drone_routing_ga_aco_game_theory.ipynb`](drone_routing_ga_aco_game_theory.ipynb)

A drone fleet must serve delivery requests under battery limits and time windows. This is the **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)**, a harder generalisation of the TSP.

- **Genetic Algorithm and Ant Colony Optimisation**, implemented from scratch, with parameter sweeps:
  - GA performed best at population 80 and mutation rate 0.2. Smaller populations converged too early, and higher mutation destroyed good routes.
  - In ACO, a high pheromone weight (α = 2.0) over-exploited routes; a higher visibility weight (β) improved feasibility until it plateaued.
- **Adversarial search:** two competing fleets claim requests in a zero-sum, turn-based game, solved with minimax and alpha-beta pruning. Move ordering cut node expansions by about 50%.
- **Game theory:** payoff matrices, Nash equilibrium, and repeated-game simulations of cooperate/defect policies.
- A single, seeded evaluation function (distance, lateness penalty, battery feasibility, revenue) shared across all methods, so the results are reproducible.

## 2. Sliding-tile search: [`sliding_tile_search.ipynb`](sliding_tile_search.ipynb)

A generalised two-colour sliding-tile puzzle with n tiles per colour and both slide and jump moves.

- Iterative Deepening Search, A* with a Manhattan-distance heuristic, and Beam Search
- Compared on solution quality and runtime as n grows. Setting the beam width to n let Beam Search solve much larger instances within memory limits.

## Tech

Python · NumPy · matplotlib (all algorithms implemented without external AI libraries)
