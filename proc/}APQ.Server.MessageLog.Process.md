## Description
   
 Process which reads _tm1server.log_ file and create a csv file log analysis. This process launches the processes  **}APQ.Cub.ServerMessageLogInfo.Update** and **}APQ.Cub.CubeDependencyMap.Update** which used the csv file.  
  Data Source:  
 File: tm1server.log       
**Use Case:**     
 Read the server message log file, clean the text and get useful information and export to the target csv file  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1.000000`|Record in process log|
  |`pProcessFullLog`|String|`0.000000`|Process full log or today only ( 1 / 0 )|
  |`pSourceFile`|String|`tm1server.log`|Logfile to process|
  |`pFileOut`|String|`tm1server-log-analysis.csv`|Output file of the analysis in the Export directory|
  |`pFileOutDep`|String|`cube-dependency.csv`|Output file of the cube dependicies in the Export directory|
  |`pLoadToTM1`|String|`0.000000`|Load straight to TM1 ( 1 / 0 )|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}APQ.Cub.CubeDependencyMap.Update|Y|N|
  |}APQ.Cub.ServerMessageLogInfo.Update|Y|N|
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
  