# Halma AI

AI-enabled Halma player with a Tkinter GUI and a headless arena for self-play.

This started as a two-part course assignment (Part 1: playable board and rules; Part 2: the AI player) and is kept here as a portfolio project.

![Halma GUI screenshot](assets/halma-gui.png)

## Features
- Minimax with optional alpha-beta pruning
- Iterative deepening with a per-move time budget
- Move ordering to improve pruning
- Heuristic evaluation that rewards progress toward the goal camp
- GUI for human vs human, human vs AI, or AI vs AI
- Headless arena for benchmarking search settings

## Requirements
- Python 3.10+ (developed on 3.13); standard library only, no extra packages
- Tkinter for the GUI (bundled with most Python installs; on Debian/Ubuntu install `python3-tk`)

## Quick start (GUI)
From the repository root:

```bash
python -m halma
```

Common options:

```bash
python -m halma --size 8 --ai-color red --search-depth 3 --time-limit 20
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--size {8,10,16}` | `8` | Board size |
| `--ai-color {none,green,red,both}` | `red` | Which side(s) the AI plays |
| `--search-depth N` | `3` | Maximum minimax depth (plies) |
| `--time-limit SEC` | `20` | Per-move time limit |
| `--ai-think-time SEC` | time limit | Separate think-time budget for the AI |
| `--no-alpha-beta` | off | Disable alpha-beta pruning (for comparison) |
| `--board-file PATH` | none | Start from a board layout text file |

Run `python -m halma --help` for the full list.

### Board files
A board file has one row per line. `G` and `R` are pieces; `.`, `-`, `_` or `0` are empty squares. Spaces between cells are ignored, and anything after `#` is treated as a comment.

## Headless arena (AI vs AI)

```bash
python -m halma.arena --games 5 --start-player alternate --depth-g 3 --depth-r 4 --time-limit 10
```

The arena supports per-side depth (`--depth-g`, `--depth-r`), per-side time (`--time-limit-g`, `--time-limit-r`), per-side pruning toggles (`--no-alpha-beta-g`, `--no-alpha-beta-r`), and `--max-moves` (plies before a game is called a draw). It prints wins, average moves, time, and nodes evaluated per side. See `halma/tuning_notes.md` for more example runs.

## Project layout
- `halma/ai.py` — minimax/alpha-beta logic and evaluation
- `halma/board.py` — rules, state, and move validation
- `halma/gui.py` — Tkinter interface
- `halma/arena.py` — headless benchmark runner
- `halma/__main__.py` — CLI entry point for the GUI
- `halma/tuning_notes.md` — example benchmark commands

## Notes
Board sizes supported: 8x8, 10x10, and 16x16.

## License
MIT — see [LICENSE](LICENSE).
