## Description
 CUBEWISE APLIQODE FRAMEWORK VERSION 3.02  Copyright 2016-2019, Apliqo AG, a Cubewise Company. All rights reserved.  
 This software and related documentation are provided under a license agreement containing restrictions on use and disclosure  and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law,  you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish,  or display any part, in any form, or by any means.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`CubeName`|String|`}APQ Security Effective Client Object Permissions`||
  |`pClient`|String|`Total APQ Clients`||
  |`pGroup`|String|`Total APQ Groups`||
  |`pType`|String|`Total TM1 Object Types`||
  |`pObject`|String|`Total APQ TM1 Objects`||
  |`pMeasure`|String|`Value`||
  ## Full Process Dependencies
Process doesn't call any dependencies.  
## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |}Clients|Y|N|N|
  |[}APQ Process Execution Log](}APQ-Process-Execution-Log)|N|Y|N|
  |[}ElementAttributes_}APQ TM1 Object Type](}ElementAttributes_}APQ-TM1-Object-Type)|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  