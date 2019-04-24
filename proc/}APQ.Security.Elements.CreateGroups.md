## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  |`pDimension`|String||Dimension (optional) Blank = ALL|
  |`pClear`|String|`0`|Clear current element security (default = FALSE)|
  |`pSecurityRefresh`|String|`1`|Optional: security refresh (default=TRUE)|
  |`pFramework`|String|`1`|Optional: update APQ Dimension Elements control list dimension (default=TRUE)|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}APQ.Dim.DimensionElements.Update|Y|N|
  |}APQ.Security.Elements.LoadAccessRights|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.security.refresh|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |}APQProcessExecutionLog|N|Y|N|
  |[}ElementAttributes_}APQ Dimensions](}ElementAttributes_}APQ-Dimensions)|Y|N|N|
  |[}APQ Security Manage Element Security Groups](}APQ-Security-Manage-Element-Security-Groups)|Y|Y|N|
  |[}APQ Security Manage Element Access](}APQ-Security-Manage-Element-Access)|N|Y|N|
  |}APQCubeLastUpdatedbyProcess|N|Y|N|
  