## Description
   
 This process acts as a "wrapper" for calling any other process on the same TM1 instance. The intention behind this process is to streamline process security management  **as the only process end users need access to**. End users need only have READ access to this process (except drill processes which users also muse have direct access to).  
 _Sensitive_ processes can be disabled for running via **APQ.Process.Execute** in which case standard read access and direct call are needed for those processes. This can  greatly simplify security management as users don't see or need access to any TI processes except for this one.  
      
**Note:**     
 Using this wrapper and the concept of user access only to the wrapper does infer 2 important caveats ...  
 1. end users can effectivaly ONLY run processes via a UI which has been built for that purpose (e.g. a websheet action button or Canvas)  
 2. Security is effectively via the UI. If the user has been granted access to the UI then it is implicit that the user is enabled to run and TI processes that are called from that UI screen   Steps:  
 * Prolog: Logs, Define constants, Check if process is disabled, Determine process parameters, Run process either via ExecuteProcess or RunTI  * Epilog: Logs   Interface:  
 * Canvas UI or UX  * TM1 Websheet   Target:  
 Any process on the same TM1 instance  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pProcess`|String||The process to run (required: a valid process name)|
  |`pParamArray`|String||Array of parameters and parameter values e.g. pParam1:Value1&pParam2:Value2. Leave blank if process has no params or run with all default values (optional)|
  |`pParamDelim`|String|`&`|Delimiter between parameters (optional)|
  |`pParamValueStartDelim`|String|`:`|Delimiter between parameter name and parameter value (optional)|
  |`pUseRunTI`|String|`0`|Use ExecuteCommand to TM1RunTI.exe rather than ExecuteProcess (optional: default=0, false)|
  |`pRunTIWait`|String|`0`|If using Tm1RunTI wait for completion or run in background (optional: default=0, background)|
  |`pDebug`|String|`0`|Debug 0=false 1=true (optional: default=0, false)|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |Process name given in process parameter `pProcess`|Y|N|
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
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  