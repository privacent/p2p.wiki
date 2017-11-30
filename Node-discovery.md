In this section, we explain how new nodes are discovered by a node in the PrivaCent network.  

1. A node should saves and recovers list of (known) nodes it has previously connected to.  
    + This requires that the node has previously connected to other nodes.  
    + If it has been long since last connection, most of these previous nodes in the saved list might not still be working.  
2. Get nodes that are connected to the connected node using 'get_nodes' RPC method. 
    + This requires that the current node is connected to at least one other node.  
3. Connect to IP addresses of well known nodes and use method 2 to get connected nodes.  
4. DNS seeeding