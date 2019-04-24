## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDim`|String|`}Clients`|Mandatory: target dimension }Clients or }Groups or }ClientGroups for group memberships|
  |`pMode`|String|`Export`|Mandatory: Import, Export or Duplicate (Default if blank = Export)|
  |`pCAMOnly`|String|`0`|Optional: Only import/Export CAM Users/Groups (Default if blank ALL elements)|
  |`pImportFile`|String||Mandatory if mode = Import: The file of Users or Groups to import|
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
  |[}ElementAttributes_}Clients](}ElementAttributes_}Clients)|Y|N|N|
  |}ElementAttributes_' \| cDimTgt|Y|N|N|
  |[}ClientProperties](}ClientProperties)|Y|Y|N|
  |[}ClientSettings](}ClientSettings)|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  