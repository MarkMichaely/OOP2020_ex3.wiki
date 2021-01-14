This class is to use algorithms on a directed weighted graph.

**get_graph(self)** is to simply crate a shallow copy of the graph that is used in the algorithm class

**load_from_json(self, file_name: str)** this loads a graph from a [json](https://en.wikipedia.org/wiki/JSON) file, should only be used on files that look like this {'Nodes': [{'id':, 'pos':}, .... ] 'Edges': [{'src':, 'dest':, 'w':},....]}. file_name should be a directory path to load successfully.

**save_to_json(self, file_name: str)** this saves graph to file_name directory path.

![shortest path](https://www.101computing.net/wp/wp-content/uploads/Dijkstra-Algorithm.png)

**shortest_path(self, id1: int, id2: int)** the first algorithm in this class. this method returns a tuple of weight of path and path itself from node id1 to id2. using the [Dijkstras_algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).

![scc](https://cdn.programiz.com/sites/tutorial2program/files/scc-strongly-connected-components.png)

**connected_component(self, id1: int)** Finds the Strongly Connected Component(SCC) that node id1 is a part of using [Kosarajus_algorithm](https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm)

**connected_components(self)** this method finds all the [Strongly connected component](https://en.wikipedia.org/wiki/Strongly_connected_component)(SCC) in the graph using Kosarajus_algorithm on each node in graph. to avoid duplicates I change the tag of each node to 1 if said node already a part of a scc

**plot_graph(self)** this draws the graph using [mathplotlib](https://matplotlib.org/) library
