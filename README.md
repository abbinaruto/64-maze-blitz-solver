# 64-Maze Blitz: Fastest Python Solver

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/abbinaruto/64-maze-blitz-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/abbinaruto/64-maze-blitz-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

A fast exact shortest-path solver for batches of up to 64 grid mazes (each up to 120×120), in `main.py` (Python 3.13, standard library only, no network). It reads the batch from `/input/<id>.in` and writes one minimum-step count per maze to `/output/<id>.out`, or `-1` when the exit cannot be reached; with no `/input` directory it falls back to stdin/stdout for the public sample check.

Method: bidirectional breadth-first search. Each maze is padded with a wall border so neighbour steps need no bounds checks, frontiers expand one whole level at a time from whichever side is currently smaller, and the search stops the moment a frontier steps onto a cell the other side has already claimed. Measured locally on the public practice batch (40 mazes, 212,393 cells): about 19 ms, roughly 1.8× faster than a plain deque BFS, 4.5× faster than A* with a Manhattan heuristic, and 7.6× faster than a bitset-row BFS. Verified exact on all three public cases (brief, edges, practice) and against a plain BFS on 400 random mazes plus open 120×120, 2×120 and 120×2 grids.

## Run it

```sh
python3 main.py            # reads /input/<id>.in, writes /output/<id>.out
python3 main.py < sample.txt   # stdin/stdout fallback for the sample
```
