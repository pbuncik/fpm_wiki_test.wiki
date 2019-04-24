## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDimToBuild`|String||Hierarchy or dimension to load (if dimension will call all child hiers. to load only a specific hierarchy use dim:hier)|
  |`pSubCall`|String|`0`|Used internally if process called recursively in case of dim looping through hiers|
  |`pDebug`|String|`0`|Debug 0=false 1=true|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |APQ.Process.Execute|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Dim.Definition.Load.Dimension.Step|Y|N|
  |}bedrock.dim.clone|Y|N|
  |}bedrock.dim.delete|Y|N|
  |}APQ.Dim.Maintenance.Options|Y|N|
  |}APQ.Dim.Sub.StandardSubsets.Update|Y|N|
  |}APQ.Dim.Sub.SemiDynamicSubsets.Update|Y|N|
  |}APQ.Dim.Sub.StaticSubsets.Update|Y|N|
  |}APQ.Dim.UDC.Flat.Update|Y|N|
  |}APQ.Dim.UDC.Hier.Update|Y|N|
  |}APQ.Dim.DimensionElements.Update|Y|N|
  |}APQ.Dim.Attr.Definition.Update|Y|N|
  |}APQ.Dim.Sub.DimensionAttributeType.Update|Y|N|
  |}APQ.Dim.Definition.Load.Dimension|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |Process name given in process parameter `pProcess`|Y|N|
  |}bedrock.hier.create.fromsubset|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  |}bedrock.hier.create.fromattribute|Y|N|
  |}bedrock.hier.clone|Y|N|
  |}bedrock.hier.emptyconsols.delete|Y|N|
  |}bedrock.hier.sub.delete|Y|N|
  |}APQ.Dim.Attr.Definition.Setup|Y|N|
  |}bedrock.cube.data.copy|N|Y|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Dimension Definition](}APQ-Dimension-Definition)|N|Y|N|
  |}ElementAttributes_' \| sDimFinale|N|N|Y|
  |[}DimensionProperties](}DimensionProperties)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  