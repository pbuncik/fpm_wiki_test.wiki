## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pTargetDim`|String||Mandatory: Dimension to update attributes into (can accept dim:hier)|
  |`pSourceDim`|String||Mandatory: The source or reference dimension (can accept dim:hier)|
  |`pSourceHier`|String||Optional: Limit scope to source hierarchy -blank for whole dimension (default) otherwise specific named hierarchy|
  |`pSourceHierExcl`|String||Optional: If source hierarchy named portion of source hierarchy to EXCLUDE|
  |`pSourceDimAlias`|String||Optional: Alias name in source dim to match to principal name or alias in target (if required)|
  |`pAttrFilter`|String||Optional: Filter attribute updates to specified list of attributes|
  |`pFilterDelimiter`|String|`+`|Optional: Delimiter for the attribute filter|
  |`pDirect`|String|`1`|Optional: Directly update attributes or update inderectly via attribute maintenance framework (default=1, direct)|
  |`pDebug`|String|`0`|Debug|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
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
  |Cube name given in process parameter `pSourceDim`|Y|N|N|
  |[}APQ Dimension Attribute Definition](}APQ-Dimension-Attribute-Definition)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  