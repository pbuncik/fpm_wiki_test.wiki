## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  |`pSourceUser`|String||Source user (blank - Default User from }APQ Settings)|
  |`pTargetType`|String|`Group List`|User, User List, Group or Group List (blank - User)|
  |`pTarget`|String||Mandatory, separated by delimiter|
  |`pDelimiter`|String|`+`|Delimiter (blank standard bedrock delim)|
  |`pOverwrite`|String|`0`|Overwrite existing settings if not blank (0 - don't overwrite, 1 - overwrite)|
  |`pCube`|String|`}APQ Picklist Dimension`|Cube to copy (blank - both }APQ Picklist Dimension and }APQ Picklist General)|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}APQ.Cub.Picklist.Copy.UserSettings|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |Cube name given in process parameter `pCube`|Y|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  