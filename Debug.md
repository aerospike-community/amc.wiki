
In an attempt to do a root cause analysis, end user can turn ON the debug feature (Available in AMC version >= 3.6.6) and reproduce the issue for the logs and stats to be collected in the log file on the AMC server. Log files can then be used for investigation and fact finding. After turning the debug feature ON, logging will begin and write to a file at the AMC log location. Every activity done by the user is then intelligently captured and logged in the log file that will enable smart investigation within a quick turn around time.

Default time to record activity is 10 minutes, or user can set the time according to requirements.

Please refer to the steps below to use debug feature:
<table border="0">
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82130125-40ace400-977d-11ea-956c-b36141053d9f.png" alt="1" width="40">
                </td>
                <td>
                       Click on Settings icon.
                </td>
        </tr>
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82130127-41457a80-977d-11ea-8dbb-36065df0e4a2.png" alt="2" width="40">
                </td>
                <td>
                       Turn the logging option ON.
               </td>
        </tr>
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82131023-a7360000-9785-11ea-9d30-964245813b80.png" alt="3" width="40">
                </td>
                <td>
                      Set time and click on START.
                </td>
        </tr>
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82131029-b7e67600-9785-11ea-93c4-6bdb9e3c082e.png" alt="4" width="40">
                </td>
                <td>
                      Repeat the steps required to reproduce the observed issues.                   
                </td>
        </tr>
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82131036-cfbdfa00-9785-11ea-98e8-b11ec8c552c1.png" alt="5" width="40">
                </td>
                <td>
                      Queries will be recorded in the log file.
                </td>
        </tr>
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82132813-b70b0f80-9798-11ea-99e4-210c22c3a868.png" alt="6" width="40">
                </td>
                <td>
                      Once the process is complete, logging option can be turned OFF.
                </td>
        </tr>
        <tr>
                <td>
                        <img src="https://user-images.githubusercontent.com/133497/82134720-605d0000-97af-11ea-80f6-b4048cea1c8f.png" alt="7" width="40">
                </td>
                <td>
                      User can click on restart (when logging is on) to start recording queries from the start.
                </td>
        </tr>
</table>
User can find log file at `/var/log/amc/aerospike-amc.log`

<img src="https://user-images.githubusercontent.com/133497/82158400-7cf34980-983c-11ea-9e88-f5f041ce39b7.png" alt="Debug" width="800">

<img src="https://user-images.githubusercontent.com/133497/82158400-7cf34980-983c-11ea-9e88-f5f041ce39b7.png" alt="Debug" width="800">

Note: As all queries and responses are recorded, log files generated after enabling debug feature may get larger over the time.
