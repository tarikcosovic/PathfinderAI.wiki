## Introduction

PathfinderAI is a C# library with a programmatic approach to graph-based operations. Allowing the user to create and traverse graphs with their user-defined data points (nodes), the user just has to worry about specifying fields/properties for the nodes and the library takes care of the rest!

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

The data in the json file has to be an array of objects while the attributes of the data are all user-defined. An example json file can be found under the JSON Data tab.
<br>Reading from a .json file example:
``` C#
string graphDataPath = Path.Combine(Directory.GetParent(Directory.GetCurrentDirectory()).Parent.FullName, "GraphData.json");
Graph.ReadFromJson(graphDataPath);
```

Adding data programmatically example:
``` C#
Programmatically example...
```
