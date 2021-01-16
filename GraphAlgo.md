# GraphAlgo CLASS

This class implements several algorithms that can be used on a directed weighted graph.

This class implements the following methods : 

• `get_graph() :` returns the specified graph which this class is working on.

• `load_from_json() :` this method loads a graph from a JSON file.

• `save_to_json() :` this method saves the specified graph to a JSON file.

• `shortest_path(id1: int, id2: int) :` this method return the shortest path between the source node to the destination node which their keys were given in the argument of this method.
This method return the shortest path which is represented by the minimum weight that you can get from the source node to the destination node as well.

• `clearV() :` this method updates all the visited values of the node to False.

• `kickassfunc(stack: [], id1: int) :` this method return a list of all the nodes from the specified graph which this class is working on.

• `reversegraph() :` this method makes a reverse to the specified graph which the class is working on.

• `connected_components() :`  this method returns a list of all the strongly connected components that are in the specified graph which this class is working on.

• `connected_component(id1: int) :` this method returns the strongly connected component which the node with the given key in the argument is taking part of.

• `plot_graph() :` this method prints to the screen the graph in a graphic way.