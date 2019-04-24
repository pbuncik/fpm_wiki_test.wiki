## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDimToBuild`|String||Dimension To Create|
  |`pHier`|String||Hierarchy To Create (blank for named hierarchy)|
  |`pDebug`|String|`0`|Debug 0=false 1=true|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.hier.create|Y|N|
  |}APQ.Dim.Sub.StandardSubsets.Update|Y|N|
  |}APQ.Dim.Sub.SemiDynamicSubsets.Update|Y|N|
  |}APQ.Dim.Sub.StaticSubsets.Update|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.sub.delete|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  