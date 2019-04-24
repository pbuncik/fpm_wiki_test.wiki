## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pSrcGrp`|String||Required: Source Group|
  |`pTgtGrp`|String||Required: List of Target Groups Separated by Delimiter|
  |`pMemberships`|String|`0`|Optional: Copy user memberships to new group (default = FALSE)|
  |`pPermissions`|String|`1`|Optional: Copy object permissions to new group (default = TRUE)|
  |`pMode`|String|`ADD`|Optional: Mode REPLACE or ADD (default = ADD)|
  |`pDelim`|String||Optional: Delimiter (Use for a list of target users. Defaults to standard list delimiter if blank.)|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.cube.data.copy|N|Y|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |}APQProcessExecutionLog|N|Y|N|
  |[}ElementAttributes_}APQ Groups](}ElementAttributes_}APQ-Groups)|Y|N|N|
  |}APQCubeLastUpdatedbyProcess|N|Y|N|
  