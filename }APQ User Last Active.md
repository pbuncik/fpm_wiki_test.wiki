## Description
 The cube **}APQ User Last Active** provides a "near real time" record of the last login or logout timestamp of each user on a TM1 instance.  
 Usually this is for compliance purposes where inactive users must be noted and typically excluded from system access following a certain timeframe  of no recorded login activity.  The cube is loaded by the process **}APQ.Cub.UserLastActive.Update.0.Main** which scans the usrcon.log file  for user login and logout activity. This process should be run once per day in order to keep the information in the cube up to date.  
 As the use case for the cube is typically for compliance to identify users who have not logged in for e.g. 60 or 90 days the fact that the  last access timestamp may be one day out of date depending on the timing of save data vs. scheduled process run should not be an issue.  
 If the cube needs to be absolutely up to date manually run **}APQ.Cub.UserLastActive.Update.0.Main**. The process should take only a few seconds.  
      
**Note:**     
 For this process and cube to work the **tm1s-log.properties** file must have an additional logger configured for TM1.Login. Without  this logger the usercon.log file will not be created and updated. The necessary logging configuration entries are provided in the template  CFG folder.  
## Full Cube Dependencies
[}APQ User Last Active](}APQ-User-Last-Active)  
