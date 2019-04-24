## Description
   
 A 1 - 3 line description of what this process does goes here! You don't need to use all sections, just use the ones that are needed depending on the process.  
  Data Source:  
      
**Use Case:**     
  Notes:  
  Warning:  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.data.clear|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.sub.create|Y|N|
  |}bedrock.cube.viewandsubsets.delete|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.hier.sub.exclude|Y|N|
  |}bedrock.hier.sub.delete|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |}APQProcessExecutionLog|N|Y|N|
  |}APQCubeLastUpdatedbyProcess|N|Y|N|
  