## Description
   
 Demo - Data transfer with Hustle.exe + tm1runti.exe + }APQ modules for automatic production of parallelization scripts   Data Source:  
 NULL       
**Use Case:**     
 Caller process to transfer data from Sales Cube to Sales Cube 2  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|pDoProcessLogging|
  |`pDebug`|String|`0`|pDebug|
  |`pClear`|String|`1`|pClear|
  |`pVersion`|String|`ACT`|pVersion|
  |`pYear`|String|`2016`|pYear|
  |`pParallelizationDim`|String|`APQ.Demo T Month`|pParallelizationDim|
  |`pParallelizationEle`|String|`Total Year Months`|pParallelizationEle|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.data.clear|Y|N|
  |}bedrock.cube.viewandsubsets.delete|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.sub.delete|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Process Parameters Info](}APQ-Process-Parameters-Info)|N|Y|N|
  |[}APQ Process Parallelization Control](}APQ-Process-Parallelization-Control)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  