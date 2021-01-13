## The features of the class:
* key  - The unique values of each node. There can be only 1 node for each key
* pos - The node position
* tag - The value is -1 if we didn't visit this node. In addition we use this variable to store the weight of the path to this node
* in_edges = All the in edges in the node. The key is the keys of the nodes that the edge is from and the value is the weight of the edge
* out_edges = All the out edges from the node. The key is the key of the node that the edge is to and the value is the weight of the edge

## methods
* getters and setters for each feature.
* addNi - Add an edge from this node to the node with the given key with the given weight.
* removeNi - Remove the edge from this node to the node with the given key.
* addInNi - Add an edge to this node from the node with the given key with the given weight.
* removeInNi - Remove the edge to this node from the node with the given key.