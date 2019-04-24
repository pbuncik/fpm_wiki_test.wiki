## Description
 The **}APQ Pulse User Login** cube reads data from the **Pulse** user sessions table via the process **}APQ.Cub.PulseUserLogin.Update** and presents  the user session data in a way that summary statistics can be easily analysed and reported on. (Number of logins, login duration, etc).  
      
**Note:**     
 For this cube to function the following conditions need to be met.  
 1. Pulse must be installed and running  2. Pulse configuration must have tcp console connections enabled  3. In Data sources on the server where TM1 is running an ODBC data source for Pulse must be set up  4. In the **}APQ Settings"" cube the connection parameters for the Pulse ODBC connection must be entered  
## Full Cube Dependencies
Cube doesn't have any cube dependencies.  
