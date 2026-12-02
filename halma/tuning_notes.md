# Halma AI Tuning Notes

- `halma/arena.py` supports per-side depth/time, alpha-beta toggles, and alternating start player.
- Starting player:
  - `--start-player G|R|alternate` (alternate is recommended for fairness).
- Time per side:
  - Global: `--time-limit`
  - Per-side: `--time-limit-g`, `--time-limit-r`

Example runs (from the repository root):
- Baseline deterministic: `python -m halma.arena --games 10 --start-player alternate --depth-g 3 --depth-r 3 --time-limit 10`
- Depth handicap: `python -m halma.arena --games 20 --start-player alternate --depth-g 3 --depth-r 4 --time-limit 10`
- Time handicap: `python -m halma.arena --games 20 --start-player alternate --time-limit-g 8 --time-limit-r 12 --depth-g 3 --depth-r 3`
- No pruning comparison: `python -m halma.arena --games 10 --start-player alternate --no-alpha-beta`
