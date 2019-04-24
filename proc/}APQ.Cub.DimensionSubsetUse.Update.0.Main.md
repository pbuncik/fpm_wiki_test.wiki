## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pCube`|String||Cube (optional): Use with caution! Will take a long time. if given then dimension & subset arguments are ignored and the process will loop through all dimensions of a given cube|
  |`pDim`|String||Dimension (mandatory unless cube given): if given without subset parameter then subset argument is ignored and will loop through all subsets of  the dimension|
  |`pSub`|String||Subset (optional): if given in combination with dimension then restricts search to a single dimension\subset|
  |`pDebug`|String|`0`|Write debug log file?|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}APQ.Cub.DimensionSubsetUse.Update.1.GenerateCmd|Y|N|
  |}APQ.Cub.DimensionSubsetUse.Update.2.FromOutputFile|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  