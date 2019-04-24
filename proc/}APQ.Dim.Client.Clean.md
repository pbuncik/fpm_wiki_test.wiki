## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDay`|String|`90`|Delete all users with inactivity since more than pDay|
  |`pSkipAdmin`|String|`0`|Optional: skip users in ADMIN group (e.g. even if inactivity exceeds limit users will not be removed)|
  |`pSkipNew`|String|`0`|Optional: skip new users who have never logged in and don't have a last login timestamp recorded|
  |`pDebug`|String|`0`|Debug (1/0) if debug=true then output a list of users to be deleted without actually deleting|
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
  |[}ElementAttributes_}APQ Clients](}ElementAttributes_}APQ-Clients)|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  