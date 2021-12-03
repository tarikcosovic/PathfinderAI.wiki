## Overview

Using different algorithms can and will give different results, the recommended algorithm for all operations is Djikstra.<br><br>
The list of all available algorithms can be found in the `EnumHelper.Algorithms` type, which are respectively:

* **Breadth-First Search**
* **Depth-First Search**
* **Djikstra**
* **Prim (Coming soon)**
* **Kruskal (Coming soon)**

## Breadth-First Search

> Breadth-first search (BFS) is an algorithm for searching a tree data structure for a node that satisfies a given property. It starts at the tree root and explores all nodes at the present depth prior to moving on to the nodes at the next depth level.
<br>
Time Complexity:  O(V + E)
<br>
<br>
Supported Methods:

* **HasPath()** - ✔️
* **GetShortestPath()** - ✔️
* **GetAllPaths()** - ❌

## Depth-First Search

> Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking.
<br>
Time Complexity:  O(V)
<br>
<br>
Supported Methods:

* **HasPath()** - ✔️
* **GetShortestPath()** - ✔️
* **GetAllPaths()** - ❌

## Djikstra

> Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph. It was conceived by computer scientist Edsger W. Dijkstra in 1956 and published three years later.
<br>
Time Complexity:  O(V2)
<br>
<br>
Supported Methods:

* **HasPath()** - ✔️
* **GetShortestPath()** - ✔️
* **GetAllPaths()** - ✔️