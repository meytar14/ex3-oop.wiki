## The features of the class:
* nodes - All the nodes in the graph. the key is the node key and the value if the node itself.
* edge_size - Count the number of edges in the graph
* MC - Count the number of changes in the graph

## Methods
* getters for each feature.
* v_size - return the number of nodes
* all_in_edges_of_node - get a key and return all the in edges to the node with the given key
* all_out_edges_of_node - get a key and return all the out edges from the node with the given key
* add_edge - get 2 keys and weight and add a node between the first node to the other one with with the given weight 
* add_node - adding a new node to the graph by the given key and position
* remove_node - remove the node with the given key from the graph
* remove_edge - remove the edge from the first given node to the other
* reversed_graph - return a reversed graph of this graph