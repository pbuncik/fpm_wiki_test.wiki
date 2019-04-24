## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDimToBuild`|String||Pick the dimension hierarchy to load (dim:hier for specific alternate hierarchy)|
  |`pID`|String||Step ID for the dimension loading|
  |`pDebug`|String|`0`|Debug 0=false 1=true|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.dim.clone|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}bedrock.hier.create.fromsubset|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  |}bedrock.dim.delete|Y|N|
  |APQ.Process.Execute|Y|N|
  |}bedrock.hier.create.fromattribute|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|Y|N|
  |}bedrock.hier.clone|Y|N|
  |}bedrock.cube.data.copy|N|Y|
  |Process name given in process parameter `pProcess`|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Dimension Definition](}APQ-Dimension-Definition)|N|Y|N|
  |[}APQ Dimension Hierarchies](}APQ-Dimension-Hierarchies)|Y|N|N|
  |[}DimensionProperties](}DimensionProperties)|N|Y|N|
  |}ElementAttributes_' \| sMyAttrDimension|Y|N|N|
  |[}APQ Dimension Attribute Definition](}APQ-Dimension-Attribute-Definition)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  