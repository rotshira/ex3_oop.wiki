 # Dijkstra:
 Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph. Given a node ID, we iterated over all of its neighbors and found the lowest edge weight between the node and its neighbors. We then continue doing this for every node and its neighbors until we've visited them all. The function returns a list of node IDs. In the i'th place, is the ID of the node that will come before reaching i, in the shortest path from the source. It also returns a list of floats, each representing the shortest path's distance between the source and i.

# Shortest path: 
we Searching for the shortest path existing between two given nodes, we run the Dijkstra function on the source. We then track the route between the source and the destination by iterating over Dijkstra's result, until reaching the destination. We also add the weights between the nodes in the path to find its length.

# TSP:  
we find the shortest path between the needed nodes and continue until we've gone through all the nodes in the graph and have reached the node we started in.

# Center: 
we run Dijkstra for every node. We create a new list. In the i'th index in the list, we place the greatest distance between the node and every other node in its shortest path to it. We do this by finding the greatest value in the list returned by Dijkstra. We then iterate through the list and return the minimal value in it, as well as the index in which it was found, which is that node's ID.