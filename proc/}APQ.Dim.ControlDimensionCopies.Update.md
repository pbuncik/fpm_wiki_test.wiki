## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pClear`|String|`0`|Clear control dim replicas|
  |`pViewSub`|String|`0`|Also update APQ View & Subset cubes|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.cube.view.create|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Settings](}APQ-Settings)|N|Y|N|
  |[}ElementAttributes_}APQ Groups](}ElementAttributes_}APQ-Groups)|Y|N|N|
  |}Groups|Y|N|N|
  |[}ElementAttributes_}APQ Clients](}ElementAttributes_}APQ-Clients)|Y|N|N|
  |[}APQ Dimension Use](}APQ-Dimension-Use)|N|Y|Y|
  |[}CubeProperties](}CubeProperties)|N|Y|N|
  |[}DimensionProperties](}DimensionProperties)|N|Y|N|
  |[}ElementAttributes_}Clients](}ElementAttributes_}Clients)|Y|N|N|
  |[}ElementAttributes_}Groups](}ElementAttributes_}Groups)|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  