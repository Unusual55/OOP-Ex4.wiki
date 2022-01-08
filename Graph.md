Welcome to the graph wiki page

# Node

This object represents a node in the graph, Its properties are his id and his value.

# Vertex

This object represents a vertex in the graph an it extends Node, each vertex contain Node's properties, as well as it's position in an 3 dimensional space.

# Edge

This object represents an edge in the graph. Each each can be represented as a pair (u,v) where u is the id of the source node and v is the id of the destination node, as well as the weight of every edge.
Each edge have it's value, which contains the total value of the pokemon that are currently on the edge.

# DWGraph

This class represent graph data structure- G=(V,E) G- graph object, V- vertices, E- edges We used JGraphT SimpleDirectedWeighted graph as the graph, and kept the Vertices data in different HashMap.