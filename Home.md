## Introduction

PathfinderAI is a C# library with a programmatic approach to graph-based operations. Allowing the user to quickly create and traverse graphs with their user-defined data points (nodes).

## Why?

Implement graphs and their core features in just a couple of minutes, the library is extremly lightweight so it will not have any memory or performance hits. 

## Initialization

The graph takes a generic user-defined type which will define the properties of the node.

``` C#
Graph = new Graph<Airport>();
```

## Add data

Adding data to the graph can be done in various ways:
* Programmatically
* Reading from a .json file

<br>

Reading from a .json file:

``` C#
string graphDataPath = "YourPath/GraphData.json";

Graph.ReadFromJson(graphDataPath);
```

Adding data programmatically:
``` C#
var sarajevo = new Airport() { City = "Sarajevo", Country = "BiH" };

Graph.AddNode(sarajevo);
```
