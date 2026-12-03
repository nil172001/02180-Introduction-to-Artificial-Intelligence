# 02180 - Introduction to Artificial Intelligence

Group projects from the DTU course **02180 - Introduction to Artificial Intelligence**, written in Python. This repository is my fork of our group's repository, and each assignment lives in its own branch.

---

## 1. Kalaha game AI

- **Branch:** [`board_game`](https://github.com/nil172001/02180-Introduction-to-Artificial-Intelligence/tree/board_game)
- **Description:** the board game **Kalaha** with a terminal user interface (TUI) and an AI opponent that uses **minimax with alpha-beta pruning** to choose its moves. The AI remains unbeaten to this day.
- **Run it with Docker:** the branch includes a `dockerfile` and a `justfile` with the commands to build and start the game.
- **Content:**
    ```
    ├── LICENSE         → Licence for the project.
    ├── README.md       → Overview and instructions.
    ├── dockerfile      → Instructions to build the Docker image.
    ├── justfile        → Task definitions for the Just command runner.
    └── src             → Source code:
        ├── alphabeta.py → Alpha-beta pruning algorithm.
        ├── kalah.py     → Core logic and rules of the game.
        ├── main.py      → Entry point of the application.
        └── min_max.py   → Minimax algorithm.
    ```

## 2. Belief revision engine

- **Branch:** [`belief_revision`](https://github.com/nil172001/02180-Introduction-to-Artificial-Intelligence/tree/belief_revision)
- **Description:** a belief revision engine in which an agent updates its belief base when it receives a new propositional-logic formula.

---

## Topics covered

Adversarial search (minimax, alpha-beta pruning), propositional logic and belief revision.

Feel free to explore the projects and reuse the code.
