> Maintaining good quality documentation is a priority for PathfinderAI. If you find missing or inaccurate content, or if you'd like to extend the wiki with a topic or tutorial, please let me know via the issue tracker.

## Introduction

PathfinderAI is a C# library with a programmatic approach to graph-based operations.
<br><br>
PathfinderAI is a generic and configurable library, the generic part is defined in _"Data Points"_ (Node Details), in which the properties from a user-defined class reflect the attributes of a Node. The available configuration options can be found [[here|3-Algorithms]].

## Why PathfinderAI?

Unlike other .Net libraries PathfinderAI allows the user to quickly create graphs with their **user-defined data points** (nodes)
<br> <br> Library features:


* Configurable Graph Operations

* Generic User-Defined Nodes

* Facilitated Node Creation and Mapping

* Lightweight and Does Not Have Any Memory or Performance Hits

<br>
Example of a quick graph creation and traversal:
<br><br>


``` C# 

var Graph = new Graph<Airport>();

Graph.ReadFromJson("...");

var sarajevo = Graph.GetNode(x => x.City == "Sarajevo");
var belgrade = Graph.GetNode(x => x.City == "Belgrade");
var zagreb = Graph.GetNode(x => x.City == "Zagreb");
var rome = Graph.GetNode(x => x.City == "Rome");

zagreb.AddNeighbor(rome, 44);
sarajevo.AddNeighbor(zagreb, 25).AddNeighborReverse(belgrade, 23);

var path = Graph.GetShortestPath(belgrade, rome, EnumHelper.Algorithms.DepthFirstSearch);

```