## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDimension`|String||REQUIRED: Dimension To analyse|
  |`pHierarchy`|String||OPTIONAL: The specific hierarchy to check (REQUIRED if dimension has > 10000 elements)|
  |`pOrphanCheck`|String|`1`|OPTIONAL: 1/0 Also check for orphans as well as double-ups|
  |`pException`|String||OPTIONAL: List of Exceptions Delimited (no spaces btw element & delimiter)|
  |`pExceptionDelimiter`|String|`&`|OPTIONAL: Delimiter|
  |`pFilePath`|String||OPTIONAL: File path, If blank, the output directory will be the error directory|
  |`pFileName`|String||OPTIONAL: File name with .csv extension. If blank, pDimension\|'_Check.csv'|
  |`pSkipFile`|String|`0`|OPTIONAL: 1/0 Skip File if there is no issue (otherwise a file with "no error" Is generated)|
  |`pDebug`|String|`0`|OPTIONAL: 1/0 Debug. If debugging don't destroy the temp objects|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  |}bedrock.hier.create.fromsubset|Y|N|
  |}bedrock.hier.clone|Y|N|
  |}bedrock.hier.sub.create.orphans|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.cube.data.clear|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.cube.data.copy|N|Y|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |Cube name given in process parameter `pDimension`|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  