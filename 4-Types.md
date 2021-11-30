## User-Defined Types

The library uses a user-defined type as the data point for the node. In order for the graph to accept the type, it must inherit from the Node type.

_When reading from a .json file, make sure to match the field names of your class with the json objects'_.
<br>

**Example of a user-defined class:**

<br>

``` C#
public class Airport : Node
{
    public string Name { get; set; }
    public string City { get; set; }
    public string Country { get; set; }
}
```


## Library Types

The library has several types, each carrying a different payload. More details on types and their fields can be found below:

* ### Path

The path type is used to return the payload when an existing path has been found.

``` C#
public class Path<T> where T : Node
{
    public List<T> Nodes { get; internal set; }
    public double TotalWeight { get; internal set; }
    public T Start { get; internal set; }
    public T Target { get; internal set; }
}
```

* **Nodes** - Represents a collection of nodes that makes the path positioned respectively
* **TotalWeight** - Represents the total path weight(distance)
* **Start**             - Represents the starting node
* **Target**          - Represents the targeted node
