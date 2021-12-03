## Installation

The supported platforms are .NET/.NET Core, .NET Framework 4.8+.

``` C# 
$ dotnet add package PathfinderAI
```
## Dependencies

* The library uses [[Jil|https://www.nuget.org/packages/Jil/3.0.0-alpha2]] for Serialization/Deserialization
* The library uses [[Serilog|https://www.nuget.org/packages/Serilog/2.11.0-dev-01371]] for Logging



## Initialization

The graph takes a generic user-defined type which will define the properties of the node.<br><br>
_The user-defined type **must** inherit the Node type._

``` C#
public class Airport : Node
{
    public string Name { get; set; }
    public string City { get; set; }
    public string Country { get; set; }
}

```

Then we pass the user-defined type while instantiating the graph object.

``` C#
Graph = new Graph<Airport>();
```

## Add data

Adding data to the graph can be done in two ways:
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

## Connect Nodes

In order to connect Nodes we can use method chaining on the Node object. 
<br><br>
We have two methods for connecting nodes:

* AddNeighbor(_Node_ target, _double_ pathWeight) - **Unidirectional**
* AddNeighborReverse(_Node_ target, _double_ pathWeight) - **Bidirectional**

``` C#
var zagreb= Graph.GetNode(x => x.City == "Zagreb");
var rome = Graph.GetNode(x => x.City == "Rome");

zagreb.AddNeighbor(rome, 44);        //Unidirectional
        
zagreb.AddNeighborReverse(rome, 44); //Bidirectional
```

## Get data

Reading graph data can be achieved using the [[GetNode()|3-Algorithms]] method.<br>

The method has two overrides, the parameters are:
* Lambda Expressions
* Attribute Parameters via Reflection

Both approaches have their benefits, the lambda expressions require you to specify the field, but are generally faster. While the reflection method will be slower, but does not require specifying a field, it will search all of the fields for a match with the provided value.
<br><br>
Lambda Expression:
<br>

``` C#

var sarajevo = Graph.GetNode(x => x.City == "Sarajevo");
```
<br>
Attribute Parameter via Reflection:
<br><br>

``` C#

var sarajevo = Graph.GetNode("Sarajevo");
```

## Traverse graph

Traversing the graph can be done via following methods:
* [[HasPath()|3-Algorithms]] - Returns true if the specified path exists
* [[GetShortestPath()|3-Algorithms]] - Returns the shortest existing path
* [[GetAllPaths()|3-Algorithms]] - Returns all existing paths from specified Node

<br><br>
The **HasPath()** method can be used to check if a path exists between two nodes in a graph.<br>It takes two parameters (_Node_ start, _Node_ target) and returns a boolean _true_ or _false_ if the path exists.
<br>

``` C#
var sarajevo = Graph.GetNode(x => x.City == "Sarajevo");
var moscow   = Graph.GetNode(x => x.Name == "The Soyuz Airport");

bool hasPath = Graph.HasPath(sarajevo, moscow);
```
<br><br>
The **GetShortestPath()** method can be used to get an existing path between two nodes in a graph. 
<br>It takes two mandatory and one optional parameter(_Node_ start, _Node_ target, _EnumHelper.Algorithms_ algorithm) and returns an existing path otherwise returns _null_.
<br>

``` C#
var path = Graph.GetShortestPath(sarajevo, moscow, EnumHelper.Algorithms.Djikstra);
```

<br><br>
The **GetAllPaths()** method can be used to get all paths from start node to existing nodes in the graph.
<br>It takes two mandatory and one optional parameter(_Node_ start, _Node_ target, _EnumHelper.Algorithms_ algorithm) and returns a collection of existing paths or _null_.
<br>

``` C#
var path = Graph.GetAllPaths(sarajevo, moscow, EnumHelper.Algorithms.Djikstra);
```