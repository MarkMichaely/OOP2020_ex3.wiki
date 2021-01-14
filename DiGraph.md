This is the beginning of the project, you can't do algorithms if you don't have a graph.
firstly I implemented a class representing nodes called NodeData.
NodeData when initilzied holds id, posistion in 3D space, and directories for both edges out of node and edges into node. 
as well as two parameters for later use in algorithms. weight is used for shortest path algorithm in GraphAlgo and tag is used in strong connected components algrotihm. 

the methods of DiGraph are:

**v_size(self)** method to return the number of vertices in the graph, returns an Integer

**e_size(self)** method to return the number of edges in the graph, returns an Integer

**get_all_v(self)** returns a dictionary of all the nodes in the graph, each node is represented using a pair (node_id, node_data) 

**all_in_edges_of_node(self, id1: int)** return a dictionary of all the nodes connected to (into) node_id ,each node is represented using a pair (other_node_id, weight)

**all_out_edges_of_node**(self, id1: int) return a dictionary of all the nodes connected from node_id , each node is represented using a pair (other_node_id, weight)

**get_mc**(self) method returns integer representing the current version of graph, each change in the state of the graph should change this number

**add_node**(self, node_id: int, pos: tuple) method adds node to graph with node_id as it's key and pos and it's position, if not given position add node without a position. returns true on being successful

**add_edge**(self, id1: int, id2: int, weight: float) method adds an edge from node with key of id1 to node with key of id2 with weight representing the weight of this edge this method returns true on being successful

**to_json**(self) method to write graph in JSON format as follows {'Nodes': [{'id':, 'pos':}, .... ] 'Edges': [{'src':, 'dest':, 'w':},....]}

