## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pTargetDim`|String||Dimension to replace/insert hierarchy|
  |`pTempPrefix`|String||Prefix appended to target dim name to derive source object|
  |`pSourceDim`|String||Leave blank if using prefix. If field is not blank then this value will be used instead|
  |`pTargetHier`|String||Hierarchy to replace in target|
  |`pSourceHier`|String||Source hierarchy -blank for whole dimension otherwise specific named sub-hierarchy|
  |`pSourceHierExcl`|String||Named portion of source hierarchy to EXCLUDE|
  |`pSourceDimAlias`|String||Alias name in source dim to match to principal name or alias in target (if required)|
  |`pAttr`|String|`0`|Include alias attributes|
  |`pUnwind`|String|`1`|Unwind the hierarchy (1) or not (0)|
  |`pClearMethod`|String|`Children`|Children / Recursive: Method to clear hierarchy first in target dim|
  |`pAllowInsertN`|String|`1`|Allow insertion of N elements into target dim if they do not already exist|
  |`pPrefix`|String||Add Prefix to Element|
  |`pSuffix`|String||Add Suffix to Element|
  |`pOverrideHierWht`|String|`0`|Weight overwrite value (empty or 0=keep original weight)|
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
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  