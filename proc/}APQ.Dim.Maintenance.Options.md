## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Optional: Log to process logging cube|
  |`pDimSource`|String||Mandatory: Source Dimension (or hierarchy if specified with dim:hier)|
  |`pDimTarget`|String||Target Dimension (Blank = use default name from }APQ Settings). For pMode=5 leave blank|
  |`pMode`|String||Mandatory: 1=Copy 2=Copy as Flat 3=Copy Subset as dimension 4=Copy Hier as dimension 5=Insert Dummy Ns 6=Delete orphan Cs 7=Allocate orphan Ns 8=Top rollup node 9=Insert NA Ele|
  |`pHierOrSub`|String||Only if pMode=3 the subset to copy OR pMode=4 the top node of the hierarchy to copy to dimension|
  |`pToLevel`|String|`0`|Optional: Only used if pMode=4 to optionally truncate the hierarchy to not finish at the leaf of the source or pMode=5 to limit Dummy N insertion to particular level|
  |`pAttr`|String|`1`|Optional: Include attributes if doing dimension copy?|
  |`pDebug`|String|`0`|Optional: Debugging 0=false 1=true|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.dim.clone|Y|N|
  |}bedrock.hier.create.fromsubset|Y|N|
  |}bedrock.hier.emptyconsols.delete|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.clone|Y|N|
  |}bedrock.cube.data.copy|N|Y|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |Cube name given in process parameter `pDimSource`|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  