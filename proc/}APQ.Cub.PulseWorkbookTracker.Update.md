## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDateFrom`|String||Start Date (Format: YYYY-MM-DD)|
  |`pDateTo`|String||End Date (Format: YYYY-MM-DD)|
  |`pZeroTarget`|String|`1`|Zero out Target Cube PRIOR to Load data? (Boolean 1=True)|
  |`pQuote`|String|`'`|Quotation|
  |`pServer`|String||TM1 Server Name (If Blank, Server Name taken from }APQ Settings|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  |`pClear`|String|`1`|Clear dimension elements|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.view.create|Y|N|
  |}bedrock.hier.sub.create.byelement|Y|N|
  |}APQ.Cub.PulseWorkbookTracker.Update.Weblog|Y|N|
  |}bedrock.hier.unwind|Y|N|
  |}APQ.Cub.DimensionAttributes.Update|Y|N|
  |}APQ.Cub.DimensionSubsets.Update|Y|N|
  |}APQ.Cub.CubeViews.Update|Y|N|
  |}bedrock.hier.sub.create|Y|N|
  |}bedrock.cube.viewandsubsets.delete|Y|N|
  |}bedrock.cube.data.clear|N|Y|
  |}bedrock.hier.sub.exclude|Y|N|
  |}bedrock.hier.sub.delete|Y|N|
  |}bedrock.hier.sub.create.bymdx|Y|N|
  ## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}ElementAttributes_}APQ Time Day in Year](}ElementAttributes_}APQ-Time-Day-in-Year)|Y|N|N|
  |[}ElementAttributes_}APQ Time Year](}ElementAttributes_}APQ-Time-Year)|Y|N|N|
  |[}APQ Pulse Workbook Tracker](}APQ-Pulse-Workbook-Tracker)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  