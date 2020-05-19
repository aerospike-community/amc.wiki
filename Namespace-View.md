
In order to see more detail on a particular node:
You can find a description of the variables on the [statistics and variables page](Namespace-Stats).

<table border="0">
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82130125-40ace400-977d-11ea-956c-b36141053d9f.png" alt="1" width="40">
		</td>
		<td>
			Go to the "Namespaces" panel.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82130127-41457a80-977d-11ea-8dbb-36065df0e4a2.png" alt="2" width="40"> 
		</td>
		<td>
			Click on the "View Details" link for the node of interest.
		</td>
	</tr>
</table>


<img src="https://user-images.githubusercontent.com/133497/82272316-16028d00-992f-11ea-8f72-e9cd3c5f6274.png" alt="node detail" width="800">

This will then open the detail page for that namespace:

<table border="0">
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82131023-a7360000-9785-11ea-9d30-964245813b80.png" alt="3" width="40">
		</td>
		<td>
			A window will open up the detail for the namespace.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82131029-b7e67600-9785-11ea-93c4-6bdb9e3c082e.png" alt="4" width="40"> 
		</td>
		<td>
			"Expired Objects" is the count of the number of objects that have exceeded their time-to-live (TTL). This counter continues to increment until the server has been restarted.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82131036-cfbdfa00-9785-11ea-98e8-b11ec8c552c1.png" alt="5" width="40"> 
		</td>
		<td>
			"Evicted Objects" is the count of the number of objects that have been deleted due to space constraints. This counter continues to increment until the server has been restarted.
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82132813-b70b0f80-9798-11ea-99e4-210c22c3a868.png" alt="6" width="40"> 
		</td>
		<td>
		Disk usage. This graphically shows not only the amount of disk used but also the level of the high water mark (HWM) and the stop write level. When the disk usage hits the HWM, the database will begin to evict (delete) data from the database. However, it is possible that the data is continually added so quickly that it may hit the stop write level. At this point the database will effectively be read only. 
		</td>
	</tr>
	<tr>
		<td width="40">
			<img src="https://user-images.githubusercontent.com/133497/82134720-605d0000-97af-11ea-80f6-b4048cea1c8f.png" alt="7" width="40"> 
		</td>
		<td>
			Similar to RAM.
		</td>
	</tr>
</table>


<img src="https://user-images.githubusercontent.com/133497/82272386-519d5700-992f-11ea-8f4a-c55e7cf67280.png" alt="node detail" width="800">

