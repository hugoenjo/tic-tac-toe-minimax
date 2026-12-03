# Tic-Tac-Toe Minimax — an unbeatable, optimized AI

[![Tests](https://github.com/hugoenjo/tic-tac-toe-minimax/actions/workflows/tests.yml/badge.svg)](https://github.com/hugoenjo/tic-tac-toe-minimax/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

Terminal tic-tac-toe in pure Python against an AI that never loses. The project starts from a classic **Minimax** search and optimizes it with **alpha-beta pruning, move ordering, a transposition table and board symmetries**, while proving with tests that the optimized AI still plays perfectly.

## Results

Choosing the first move on an empty board:

| | Classic Minimax | Optimized Minimax |
|---|---|---|
| Nodes explored | 549,945 | **241** |
| Alpha-beta cut-offs | — | 87 |
| Transposition-table hits | — | 61 |
| Time | 0.80 s | **0.005 s** |
| Optimal score | 0 (draw) | 0 (draw) ✅ same |

**99.96 % fewer nodes, with the same optimal result.**
*Measured with `python comparar_algoritmos.py`; times depend on the machine.*

The test suite checks the optimized search against a reference Minimax on **all 5,478 legal positions** and verifies that the AI forces at least a draw against every possible first move.

## Features

- Interactive game: human (X) vs. AI (O). The in-game text is in Spanish.
- Minimax with alpha-beta pruning.
- Move ordering: immediate wins, blocks, centre, corners, then edges.
- Transposition table storing exact scores and lower/upper bounds.
- Board canonicalization with rotations and reflections, so symmetric positions are solved once.
- Prefers faster wins and slower losses.
- Search statistics: nodes, cut-offs and cache hits.

## Requirements

- Python 3.10 or newer.
- No external dependencies.

## Run it

```bash
git clone https://github.com/hugoenjo/tic-tac-toe-minimax.git
cd tic-tac-toe-minimax
python main.py
```

On Windows you can also use `py main.py`. Squares are numbered 1–9; type the number of a free square to play.

## Tests and benchmark

```bash
python -m unittest -v          # correctness against reference Minimax
python comparar_algoritmos.py  # classic vs. optimized benchmark
```

Tests run automatically on every push with GitHub Actions.

## How it works

1. **Evaluation:** an O win scores positive, an X win negative; depth is used to prefer quick wins and late losses.
2. **Alpha-beta pruning:** skips branches that cannot change the final decision.
3. **Move ordering:** promising moves are searched first, so more branches get pruned.
4. **Memory:** results and bounds are cached in a transposition table.
5. **Symmetries:** positions that differ only by a rotation or reflection share one cache entry.

## Project structure

```text
tic-tac-toe-minimax/
├── main.py                 # game and AI
├── test_minimax.py         # exhaustive correctness tests
├── comparar_algoritmos.py  # classic vs. optimized benchmark
└── .github/workflows/      # CI
```

## Scope and limitations

The board is small enough for the search to solve the whole game, so the speed-ups shown here are specific to this problem and position; they are not a general claim about every search problem.

## Author

**Hugo Enjo** · [GitHub profile](https://github.com/hugoenjo)
