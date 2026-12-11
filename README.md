# Graph Algorithms Project

My second algorithms project, written in C++ as a university project at Wrocław University of Science and Technology.

It implements graph algorithms and compares their execution time for two graph representations: incidence matrix and adjacency list.

## Implemented algorithms

- **Minimum Spanning Tree (MST):** Prim's and Kruskal's algorithms
- **Shortest path:** Dijkstra's and Bellman-Ford algorithms
- **Maximum flow:** Ford-Fulkerson algorithm (using depth-first search, DFS)

The project also includes its own data structures (array and singly linked list), the QuickSort sorting algorithm and a random graph generator.

## Requirements

- C++17 compiler
- CMake 3.28 or newer
- Boost library
- `libparameters.so` library in the `lib/` directory

## Compilation

```bash
cmake -B build
cmake --build build
```

## Getting started

The program works in two modes:

- **File mode:** the graph is loaded from a file.
- **Benchmark mode:** the graph is created by the random graph generator.

Example benchmark (Dijkstra and Bellman-Ford, 60 vertices, 50% density, 50 repetitions):

```bash
./build/algorytmy_projekt2 --benchmark -p 1 -a 0 -s 0 -l 60 -d 50 -n 50 -r wyniki.csv -c 0 -e 59
```

| Parameter | Meaning |
|---|---|
| `-p` | problem: 0 – MST, 1 – shortest path, 2 – maximum flow |
| `-a` | algorithm (0 – all algorithms for the problem) |
| `-s` | data structure (0 – both) |
| `-l` | number of vertices |
| `-d` | graph density in % |
| `-n` | number of repetitions |
| `-r` | results file |
| `-c`, `-e` | start and end vertex |

## Input file format

The first line contains the number of vertices and edges. Each following line describes one edge: start vertex, end vertex and weight. Vertices are numbered from 0 and weights must be positive.

```
3 3
0 1 4
1 2 2
0 2 7
```

## Benchmarks

The `badaniaAB.sh` script runs two studies with 50 repetitions each:

| Study | Variable parameter | Fixed parameter |
|---|---|---|
| A | number of vertices: 30, 60, 90, 120, 150 | 50% density |
| B | density: 50%, 75%, 99% | 60 vertices |

The results are saved in the `Wyniki_Benchmarkow/` directory. Before running the script, set the `EXE` variable to the path of the compiled program.

## Comparison with Boost Graph Library

The `algorytmy_dataset` program compares my implementations of Prim's and Kruskal's algorithms with the Boost implementations on the OpenFlights dataset. It requires the `openflights_connected.txt` file in the working directory.

Single measurement (time in milliseconds):

| Algorithm | Incidence matrix | Adjacency list |
|---|---|---|
| Kruskal (own) | 1113.0 | 259.2 |
| Prim (own) | 2507.8 | 1189.1 |
| Kruskal (Boost) | 15.9 | 15.3 |
| Prim (Boost) | 9.3 | 9.0 |

The time for my implementations includes reading the edges from the data structure, while the Boost time measures only the algorithm on an already built graph. The results should therefore not be compared directly.

## Project structure

```
├── include/               # algorithms, data structures, file handling
├── lib/                   # parameters library header
├── Wyniki_Benchmarkow/    # results of studies A and B
├── main.cpp               # main program
├── main_dataset.cpp       # comparison with Boost
├── badaniaAB.sh           # benchmark script
└── CMakeLists.txt
```
