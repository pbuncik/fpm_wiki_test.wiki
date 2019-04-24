## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pSrcClient`|String||Required: Source Client|
  |`pTgtClient`|String||Required: List of Target Clients Separated by Delimiter|
  |`pMode`|String|`REPLACE`|Optional: Mode REPLACE or ADD (default = REPLACE)|
  |`pDelim`|String||Optional: Delimiter (Use for a list of target users. Defaults to standard list delimiter if blank.)|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.security.client.clone|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.security.client.create|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |}APQProcessExecutionLog|N|Y|N|
  |[}APQ Security Manage Client Groups](}APQ-Security-Manage-Client-Groups)|Y|Y|N|
  |}APQCubeLastUpdatedbyProcess|N|Y|N|
  