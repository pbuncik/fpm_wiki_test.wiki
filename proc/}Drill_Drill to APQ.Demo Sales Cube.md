## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`CubeName`|String|`APQ.Demo Sales Summary`||
  |`pVersion`|String|`ACT`||
  |`pYear`|String|`Year Rollups`||
  |`pQtr`|String|`Quarter Rollups`||
  |`pCustomer`|String|`Customer Rollups`||
  |`pTimeM`|String|`BASE`||
  |`pScale`|String|`BASE`||
  |`pMeasure`|String|`Sales Units`||
  ## Full Process Dependencies
Process doesn't call any dependencies.  
## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  