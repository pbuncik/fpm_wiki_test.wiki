## Description
 The **}APQ Pulse Workbook Tracker** cube reads data from the Pulse user activity table and loads itvia the process **}APQ.Cub.PulseWorkbookTracker.Update**  to this cube where usage statistics of all websheets and Excel files can be reported and analysed. In order to function correctly some "standard folder locations"  need to be defined in **}APQ Settings** (if application files are defined by linked reference as opposed to being loaded to the server.)  
      
**Note:**     
 This cube has no rules.  
 For this cube to function the following conditions need to be met.  
 1. Pulse must be installed and running. Pulse should have tm1web monitoring enabled  2. Pulse configuration must have tcp console connections enabled  3. In Data sources on the server where TM1 is running an ODBC data source for Pulse must be set up  4. In the **}APQ Settings"" cube the connection parameters for the Pulse ODBC connection must be entered  
## Full Cube Dependencies
Cube doesn't have any cube dependencies.  
