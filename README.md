# Design & Analysis of Algorithms (DAA) – Submissions

| | |
|---|---|
| **Name** | Anushka |
| **Roll No.** | 2501010054 |
| **Course** | Design & Analysis of Algorithms (`ETCCDA302`) |
| **Programme** | B.Tech CSE (AI & ML) |
| **Institution** | K.R. Mangalam University, Gurugram, Haryana |
| **Faculty** | Dr. Shweta Agarwal |

This repository contains my lab submissions and the capstone project for the DAA course. Every program is written in Python 3 and can be run on its own.

---

## Repository Structure

```text
.
├── Lab 1/                     # Algorithm analysis fundamentals
├── Lab 2/                     # Sorting, greedy and dynamic programming
├── Lab 3/                     # Backtracking and graph algorithms
├── Capstone/
│   └── mini-courier-planner/  # End-to-end capstone project
└── README.md
```

---

## Lab Index

### Lab 1 – Algorithm Analysis Basics
| File | Topic |
|---|---|
| `Lab 1/Lab 1.1.py` | Recursive vs iterative implementations (factorial, Fibonacci) with operation counts |
| `Lab 1/Lab 1.2.py` | Linear search vs binary search comparison |
| `Lab 1/Lab 1.3.py` | Execution observation table across input sizes (search and sorting algorithms) |
| `Lab 1/Lab 1.4.py` | Runtime complexity comparison (linear, binary, bubble sort, insertion sort) |

### Lab 2 – Sorting, Greedy and Dynamic Programming
| File | Topic |
|---|---|
| `Lab 2/Lab 2.1.py` | Task prioritization: Merge Sort vs Quick Sort comparison counts |
| `Lab 2/Lab 2.2.py` | Activity Selection Problem (greedy, earliest finish time) |
| `Lab 2/Lab 2.3.py` | Knapsack comparison: 0/1 Knapsack (DP) vs fractional approach |
| `Lab 2/Lab 2.4.py` | Longest Common Subsequence (LCS) using DP |

### Lab 3 – Backtracking and Graph Algorithms
| File | Topic |
|---|---|
| `Lab 3/Lab 3.1.py` | N-Queens using backtracking |
| `Lab 3/Lab 3.2.py` | Dijkstra's shortest path report |
| `Lab 3/Lab 3.3.py` | Prim's Minimum Spanning Tree report |

---

## Capstone Project – Mini-Courier Planner

A prototype courier dispatch engine that combines several course algorithms in one pipeline:

1. **Merge Sort** – prioritizes parcels by urgency tier, then delivery deadline (stable, O(n log n)).
2. **0/1 Knapsack (DP)** – picks the most valuable set of parcels within the vehicle's weight limit (O(n·W)).
3. **Dijkstra's Algorithm** – computes shortest road distances between stops.
4. **Nearest-Neighbor TSP heuristic** – builds a delivery tour that starts and ends at the depot.
5. **Benchmarking** – measures runtime for 10 to 600 parcels and exports a chart (`outputs/runtime_chart.png`).

### Sample result (bundled dataset, 25 kg capacity)
- Parcels selected: `P103`, `P101`, `P105` (20 / 25 kg, total value 265)
- Delivery tour: Depot → Node_5 → Node_2 → Node_4 → Depot, total **24.9 km**

For the full project layout and details, see the [capstone README](Capstone/mini-courier-planner/README.md).

---

## How to Run

**Requirements:** Python 3.10 or newer. `matplotlib` is optional and only needed to export the benchmark chart.

```bash
# Clone the repository
git clone https://github.com/Anushka-Btech/DAA-Submissions-Commit-2501010054-.git
cd DAA-Submissions-Commit-2501010054-

# Run a single lab program
python "Lab 1/Lab 1.1.py"

# Run the capstone (optional: pip install matplotlib)
cd Capstone/mini-courier-planner
python src/main.py
```

---

## Algorithms Covered

| Technique | Where used |
|---|---|
| Recursion vs iteration | Lab 1 |
| Searching (linear, binary) | Lab 1 |
| Sorting (bubble, insertion, merge, quick) | Labs 1, 2, Capstone |
| Greedy method | Lab 2 (Activity Selection) |
| Dynamic Programming | Lab 2 (Knapsack, LCS), Capstone |
| Backtracking | Lab 3 (N-Queens) |
| Graph algorithms (Dijkstra, Prim) | Lab 3, Capstone |
| Heuristic approximation (TSP) | Capstone |

---

*Submitted by Anushka (Roll No. 2501010054) for the DAA course, K.R. Mangalam University.*
