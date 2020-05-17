One important function for any database is backing it up. Aerospike allows you to do backups while the cluster is still operating. This is done one namespace at a time. The output will be spread throughout a set of text files in a directory of the admin's choosing.

You can also use the [command line version of the backup program](https://www.aerospike.com/docs/tools/backup/index.html#backing-up).

**For Aerospike with security enabled the user needs to have sys-admin and read roles in order to access this functionality.**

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
			Click on "Cluster Backup" on the left.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82131023-a7360000-9785-11ea-9d30-964245813b80.png" alt="3" width="40"> 
		</td>
		<td>
			Enter the information for the backup. The username and password for the server that will be running the backup.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82131029-b7e67600-9785-11ea-93c4-6bdb9e3c082e.png" alt="4" width="40"> 
		</td>
		<td>
			As an advanced option, you may opt to backup only a specific set of data.
		</td>
	</tr>
	<tr>
		<td>
			<img src="https://user-images.githubusercontent.com/133497/82131036-cfbdfa00-9785-11ea-98e8-b11ec8c552c1.png" alt="5" width="40"> 
		</td>
		<td>
			The backup priority can be set to higher or lower in order to minimize impact to the database.
		</td>
	</tr>
</table>

<img src="https://user-images.githubusercontent.com/133497/82132190-ff72ff00-9791-11ea-8724-1a3e0c72f3cb.png" alt="cluster backup" width="800">


