## Description
   
 Demo - Datatransfer cube -> cube with parallelization with Hustle.exe + tm1runti.exe + }APQ modules for automatic production of parallelization scripts   Data Source:  
 Cube View : APQ.Demo Sales Cube       
**Use Case:**     
 Working example of how to implement the automated process parallelization  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  |`pClear`|String|`0`|pClear|
  |`pVersion`|String||pVersion|
  |`pYear`|String||pYear|
  |`pParallelizationDim`|String||pParallelizationDim|
  |`pEle`|String||pEle|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.cube.viewandsubsets.delete|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.hier.sub.delete|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |APQ.Demo Sales Cube2|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  