## Installing from NuGet

The supported platforms are .NET/.NET Core, .NET Framework 4.8+.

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
