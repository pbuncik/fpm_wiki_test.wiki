## Description
   
 This process is used to either  * export the contents of all (or selected via wildcard filter) **}APQ** cubes to the defined "export directory" folder  * import any previously exported CSV files of **}APQ** cubes back to the target cubes   Data Source:  
 All **}APQ** cubes or source files       
**Use Case:**     
 * Back-up and restore the user driven input values in **}APQ** settings cubes  * Prior to upgrade export data and import back after upgrade to preserv any custom settings or values  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  |`pFunction`|String|`Export`|Action to perform (Import or Export)?|
  |`pInclude`|String||Include cubes in addition to APQ (blank = NONE) or specify the cubes to Import|
  |`pExclude`|String||Exclude cubes (blank = NONE)|
  |`pFolderName`|String||Sub-Folder name in the Export folder (blank = value of 'Location: Export' parameter from the }APQ Settings cube + datestamp)|
  |`pRulesBkp`|String|`0`|Back-up rule files (1 - back-up, anything else - don't keep a back-up)|
  |`pReAttacheRules`|String|`0`|Drop and re-attach rule file for Non APQ cubes (1 - Yes, anything else - No, don't touch the rule file)|
  |`pUserInputOnly`|String|`1`|Only export cubes with potential for user input (Default: 1=True)|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.data.export|N|Y|
  |}bedrock.cube.data.import|Y|N|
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
  |[}ElementAttributes_}APQ Cubes](}ElementAttributes_}APQ-Cubes)|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  