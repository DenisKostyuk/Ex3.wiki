## DiGraph CLASS:

This class implements a directed weighted graph .

This class implements the following methods:

• `v_size() :` this method returns the number of the nodes that were added to a specified graph.

• `e_size() :` this method returns the number of edges that were added to a specified graph.

• `gett_all_v() :` this method return all the nodes that are in a specified graph.

• `all_in_edges_of_node(id1: int) :` this method returns all the neighbors (a neighbor is a node that connected to an other node) that are connected into the specified node which his key is given in the argument.

• `all_out_edges_of_node(id1: int) :` this method returns all the neighbours (a nighbour is a node that connected to an other node) that are connected out of a specified node which his key is given in the argument.

• `get_mc() :` this method return the number of changes that were done on a specified graph.

• `add_edge(id1: int, id2: int, weight: float) :` this method adds an edge between two nodes that their keys were given in the argument and connects them with an edge which the weight of this specified edge is given as argument as well.

• `add_node(id1: int, pos: tuple = None) :` this method adds a node with a given key in the argument and also adds the position of this specified node which the position is given as well in the argument of the method.

• `remove_node(node_id: int) :` this method removes a specified node which the key of this node is given in the argument.

• `remove_edge(node_id1: int, node_id2: int) :` this method gets two keys and removes the edge between the nodes which their keys were given in the argument.
  