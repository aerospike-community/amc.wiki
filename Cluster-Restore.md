As important as backup a database is the ability to restore the backup. Aerospike allows you to do restores while the cluster is still operating.

You can also use the [command line version of the restore program](https://www.aerospike.com/docs/tools/backup/index.html#restoring).

**For Aerospike with security enabled the user needs to have sys-admin and read-write roles in order to access this functionality.**


<table border="0">
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82130125-40ace400-977d-11ea-956c-b36141053d9f.png" alt="1" width="40">
		</td>
		<td>
			Click on the "Manage" at the top.			
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82130127-41457a80-977d-11ea-8dbb-36065df0e4a2.png" alt="2" width="40"> 
		</td>
		<td>
			Click on "Cluster Restore" on the left.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82131023-a7360000-9785-11ea-9d30-964245813b80.png" alt="3" width="40"> 
		</td>
		<td>
			Enter the information for the restoration. The username and password for the server that will be running the backup.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82131029-b7e67600-9785-11ea-93c4-6bdb9e3c082e.png" alt="4" width="40"> 
		</td>
		<td>
			As an advanced option, you may opt to override the namespace of the data.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82131036-cfbdfa00-9785-11ea-98e8-b11ec8c552c1.png" alt="5" width="40"> 
		</td>
		<td>
			The number of threads will control how fast the restoration will run. Be careful not to run it too high or it will interfere with the database operations.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82132813-b70b0f80-9798-11ea-99e4-210c22c3a868.png" alt="6" width="40"> 
		</td>
		<td>
			If you check the "Ignore Generation Number" checkbox, all data will be overwritten regardless as to the generation number.
		</td>
	</tr>
</table>

<img src="https://user-images.githubusercontent.com/133497/82132873-75c72f80-9799-11ea-87fc-ffaa5c57ad66.png" alt="cluster restore" width="800">


