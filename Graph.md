Welcome to the graph wiki page
Authored By Ofri Tavor and Nir Sasson.

# Node

This object represents a node in the graph, Its properties are his id and his value.

# Vertex

This object represents a vertex in the graph an it extends Node, each vertex contain Node's properties, as well as it's position in an 3 dimensional space.

# Edge

This object represents an edge in the graph. Each each can be represented as a pair (u,v) where u is the id of the source node and v is the id of the destination node, as well as the weight of every edge.
Each edge have it's value, which contains the total value of the pokemon that are currently on the edge.

# DWGraph

This class represent graph data structure- G=(V,E) G- graph object, V- vertices, E- edges We used JGraphT SimpleDirectedWeighted graph as the graph, and kept the Vertices data in different HashMap.

# Graph Algorithms:

## Dijkstra shortest path algorithm:

The function get two function which represent two vertices in the graph which we would like to calculate and return the shortest distance and the shortest path between them.

Using Dijkstra algorithm which we implemented using Priority Queue we get two dictionaries, the first contains the distance to any other vertex in the graph and the second contain the previous node of every node. Using support function and the second dictionary we can restore the path.

Time Complexity: O(|E|+|V|log|V|+|V|) ~ O(|E|+|V|log|V|) where E is the number of edges in the graph and V is the number of nodes

## Center algorithm:

Max shortest path: The longest path among all of the shortest paths of vertex v. -> M_i, where i is the index of the node. Let M be a set of Max shortest paths of every vertex in the graph.

Assuming k is the key of the centre node, then for each m in M M_k<m. In this case we can say that k is the centre node, since it's max shortest path is the minimal among all of the vertices in the graph. The function using Dijkstra algorithm calculate all of the shortest path to all of the vertices and check which node has the minimal max shortest path.

Time Complexity: O(|V|*(|E| +|V|log|V|)) where V is the number of vertices and E is the number of edges