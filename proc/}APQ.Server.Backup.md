## Description
   
  Process to create a back up of the application (after a save data if entered in the parameter)  
  Scheduled processing:  
 * at least once a day - before midnight server time       
**Note:**     
 * This process has a dependency on **7-zip** which must be available on the server in order fo rthe backup process to work  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Debug log|
  |`pDoSaveData`|String|`1`|Save data first|
  |`pExclude`|String|`-x!*.blb -x!*.feeders -x!*.cma -x!*.csv -x!*.log -x!*.txt -x!*.feeders$ -x!*.cub$ -x!*.dim$ -x!*.log$`|File type exclusion list|
  |`pFramework`|String|`0`|Backup the APQ Framework directory rather than the main data directory|
  |`pFull`|String|`0`|1 to do a full folders backup except Backup folder|
  |`pWeekly`|String|`0`|Copy over latest weekly backup|
  |`pMonthly`|String|`1`|Copy over latest monthly backup|
  |`pPurgeDayDays`|String|`30`|Delete daily backups older than X days|
  |`pPurgeWkDays`|String|`70`|Delete weekly backups older than X days|
  |`pPurgeMthDays`|String|`182`|Delete monthly backups older than X days|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.server.savedataall|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.cube.view.create|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  