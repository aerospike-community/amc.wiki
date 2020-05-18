
<table border="0">
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82130125-40ace400-977d-11ea-956c-b36141053d9f.png" alt="1" width="40" style="max-width: none">
		</td>
		<td>
		Cluster Disk Usage:  This displays the overall disk space, with the amount of space used marked in blue.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82130127-41457a80-977d-11ea-8dbb-36065df0e4a2.png" alt="2" width="40" style="max-width: none"> 
		</td>
		<td>
			Cluster RAM Usage: This displays the overall disk space, with the amount of space used marked in blue.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82131023-a7360000-9785-11ea-9d30-964245813b80.png" alt="3" width="40" style="max-width: none"> 
		</td>
		<td>
			Cluster Summary: Shows the total number of nodes in the cluster and the number that are up (in green) and down (in red)
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82131029-b7e67600-9785-11ea-93c4-6bdb9e3c082e.png" alt="4" width="40" style="max-width: none"> 
		</td>
		<td>
			Cluster Throughput: Shows the total number of requests (read and write) for each node. The total and successful no of transactions are the top of each graph, In graph by default you can see only clusterwide transactions,If you want to see node wise transactions then there is switch button to change to node wise details.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82131036-cfbdfa00-9785-11ea-98e8-b11ec8c552c1.png" alt="5" width="40" style="max-width: none">
		</td>
		<td>
Nodes: Important information about each node. 
<ul>
<li> "Cluster Visibility" means that this cluster agrees with the other nodes on the current state of the cluster. 
<li> "Replicated Objects" is the total number of objects (primary + secondary copies) 
<li> "Migrates Incoming" is the number of data partitions currently incoming from other nodes. A non-zero value means the cluster is in a dynamic state and is rebalancing data.
<li> "Migrates Outgoing" is the total number of partitions that must be sent to other nodes. As with the incoming number, a non-zero value means the cluster is in a dynamic state.
</ul>
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82132813-b70b0f80-9798-11ea-99e4-210c22c3a868.png" alt="6" width="40" style="max-width: none"> 
		</td>
		<td>
			Namespaces: Information on each of the namespaces in the cluster.
		</td>
	</tr>
</table>

<img src="https://user-images.githubusercontent.com/133497/82265780-b13e3700-991c-11ea-86c7-2d2bb3b98d3c.png" alt="AMC dashboard" width="800">


