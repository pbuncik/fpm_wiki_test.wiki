## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pClear`|String|`0`|Clear the existing process execution tree before the new load? It will clear all the historic outside of the scope of date to extract|
  |`pDateFrom`|String||Date to process from. If blank yesterday|
  |`pDateTo`|String||Date to process to. If blank today|
  |`pProcess`|String||Process. Wildcard string to match against process names|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  |}APQ.Cub.ProcessExecutionTree.Update|Y|N|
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
  |[}CubeProperties](}CubeProperties)|N|Y|N|
  |[}ElementAttributes_}APQ Time Day in Year](}ElementAttributes_}APQ-Time-Day-in-Year)|Y|N|N|
  |[}APQ Process Execution Tree](}APQ-Process-Execution-Tree)|Y|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  