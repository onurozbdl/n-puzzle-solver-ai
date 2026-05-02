# N-Puzzle Solver

*This project is a simple implementation of classic Artificial Intelligence search algorithms for solving the N-Puzzle problem.*  
It also includes a small Tkinter GUI, so the solution path can be visualized step by step instead of only printing terminal output.

## Algorithms Used

- Breadth-First Search (BFS)
- Depth-First Search (DFS)
- Iterative Deepening Search (IDS)
- A* Search with Misplaced Tiles heuristic
- A* Search with Manhattan Distance heuristic

## What it can do

- Solve an N-Puzzle state using different search algorithms
- Visualize the puzzle in a GUI
- Move forward and backward through the solution path
- Run the solution automatically with animation
- Generate random solvable puzzle states
- Load an initial puzzle state from a text file
- Run experiment results from the terminal

## Requirements

- Python 3.8 or newer
- Tkinter

Tkinter is included with most Python installations.  
On Linux, install it with:

```bash
sudo apt-get install python3-tk
```

No extra Python package is required.

## How to run the GUI

Open a terminal in the project folder and run:

```bash
python main.py
```

or, depending on your system:

```bash
python3 main.py
```

On Windows, you can also double-click:

```text
calistir.bat
```

On Linux/macOS, you can run:

```bash
chmod +x calistir.sh
./calistir.sh
```

## How to run the experiments

To print the algorithm comparison results in the terminal:

```bash
python run_experiments.py
```

or:

```bash
python3 run_experiments.py
```

## Input file format

The project can load a puzzle from a `.txt` file.  
Use one row per line and separate numbers with spaces.  
The number `0` represents the blank tile.

Example:

```text
2 3 5
0 7 8
6 1 4
```

A sample file is already included as:

```text
sample_state.txt
```

## Results

| Algorithm | Nodes Expanded | Moves | Time | Optimal |
|---|---:|---:|---:|---|
| BFS | 18,344 | 17 | ~0.39s | Yes |
| DFS | 24,046 | 97 | ~0.30s | No |
| IDS | 97,425 | 17 | ~0.99s | Yes |
| A* - Misplaced Tiles | 847 | 17 | ~0.007s | Yes |
| A* - Manhattan Distance | 67 | 17 | ~0.0006s | Yes |

*Manhattan Distance gives the best performance in this test case.*

## Notes

- DFS is not guaranteed to find the shortest solution.
- BFS finds the optimal solution but uses more memory.
- IDS also finds the optimal solution but repeats work across depth limits.
- A* depends heavily on the quality of the heuristic.
- Manhattan Distance performs better than Misplaced Tiles for this puzzle.

## Authors

- Mert Kaymak
- Ahmet Alperen Arslan
- Utkan Onur Özbedel
