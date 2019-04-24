## Description
   
 Adds cube dependencies based on **}APQ Cube Dependency** cube. Cube dependencies are now maintained automatically on server startup and on  rule changes (was not the case prior to 10.2.2). However, there can still be benefits to running this process via reduced locking.  
  Scheduled processing:  
 * at least once a day - before midnight server time  * this way the day's logfiles will be loaded at least once  * also ensures all dependencies are established  * there is no overhead in running the process if all dependencies are already established   Data Source:  
 Cube: }APQ Cube Dependency  File: tm1server.log (ultimate source)  
      
**Note:**     
 * This process should be run **automatically** after metadata updates  * This process should be run **manually** after any rule changes  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1.000000`|Record in process log|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Cube Dependency](}APQ-Cube-Dependency)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  