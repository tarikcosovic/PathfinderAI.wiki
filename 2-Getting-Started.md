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
