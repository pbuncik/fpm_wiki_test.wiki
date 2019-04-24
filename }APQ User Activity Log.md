## Description
 The cube **}APQ User Activity Log** provides analysis of user logon activity and can track unique user logins by day and day part and user session duration.  
 This is extremely useful for time series analysis of user activity. The cube is loaded by by the process **}APQ.Cub.UserActivityLog.Update** which  typically should be scheduled as a _*high frequency chore*_ to run at 5 or 10 minute intra-day intervals in order to capture good quality data.  
 Using parallel interaction there is no risk of locking as the data source for the process is fixed being subset ALL of the }Clients dimension and  checking via CellGetS the STATUS field of the }ClientProperties cube.  This cube and process have been used at several high volume sites with no reported  performance impacts observed.  
      
**Note:**     
 1. For this process and cube to work the parameter **ClientPropertiesSyncInterval** (seconds) must be set to a non-zero value in **tm1s.cfg**.  
    The recommended value is 120 to 300 seconds.  
 2. Transaction logging should be switched on for the **}ClientProperties** cube  
## Full Cube Dependencies
Cube doesn't have any cube dependencies.  
