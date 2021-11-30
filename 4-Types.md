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

### _Path_

The path type is used to return the payload when an existing path has been found.

``` C#
public class Path<T> where T : Node
{
    public List<T> Nodes { get; internal set; }
    public double TotalWeight { get; internal set; }
    public T Start { get; internal set; }
    public T Target { get; internal set; }

    public string ToString<R>(Expression<Func<T, R>> expression);
}
```
### Fields
* **Nodes** - Represents a collection of nodes that makes the path positioned respectively
* **TotalWeight** - Represents the total path weight(distance)
* **Start**             - Represents the starting node
* **Target**          - Represents the targeted node

### Methods
* **ToString(Expression<Func<T, R>> expression)** - Returns a _string_ of the path based on the expression.
<br><br>

### _Node_

The node type is the base type that we use to represent a node in our graph.

``` C#
public class Node
{
    public Node AddNeighbor(Node neighbor, double pathWeight);
    public Node AddNeighborReverse(Node neighbor, double pathWeight);
    public Node AddNeighbors(Dictionary<Node, double> paths);
    public Node AddNeighborsReverse(Dictionary<Node, double> paths);
    public Node RemoveNeighbor(Node neighbor);
    public bool HasNeighbor(Node neighbor);
    public Dictionary<Node, double> GetNeighbors();
}
```
### Methods
* **Node AddNeighbor(Node neighbor, double pathWeight)** - Unidirectionally adds a neighbor _Node_ with the specified path weight of type _double_ and returns this _Node_
* **Node AddNeighborReverse(Node neighbor, double pathWeight)** - **_Bidirectionally_**
* **Node AddNeighbors(Dictionary<Node, double> paths)** - Unidirectionally adds a dictionary of _Node_ and path weight values of _double_ and returns this _Node_
* **Node AddNeighborsReverse(Dictionary<Node, double> paths)** - **_Bidirectionally_**
* **Node RemoveNeighbor(Node neighbor)** - Removes the selected _Node_ from the neighbouring list and returns this _Node_
* **bool HasNeighbor(Node neighbor)** - Returns _true_ if the _Node_ is neighboors with the specified node else returns _false_
* **Dictionary<Node, double> GetNeighbors()** - Returns the collection of _Node_ and their path weights of type _double_

