## Installation

The supported platforms are .NET/.NET Core, .NET Framework 4.8+.

``` C# 
$ dotnet add package PathfinderAI
```
#### Dependencies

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

Traversing the graph is done through three main methods:
* [[HasPath()|3-Algorithms]]
* [[GetShortestPath()|3-Algorithms]]
* [[GetAllPaths()|3-Algorithms]]

 [[GetNode()|3-Algorithms]] method.<br>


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