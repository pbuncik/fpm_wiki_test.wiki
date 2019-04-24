## Description
   
 Delete all objects on server matching a given string e.g. APQ.Demo\* to remove all demo objects.  
  Data Source:  
 None.  
      
**Use Case:**     
 * Cleanly remove demo application from fresh apliqode framework install.  
 * Can be used to remove any group of objects following a distinct naming convention.  
  Warning:  
 **TO BE USED WITH CAUTION!** Process accepts wildcard string and can be used to clean up a model by deleting any set of objects in bulk.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDoProcessLogging`|String|`1`|Record in process log|
  |`pDebug`|String|`0`|Write debug log file?|
  |`pType`|String||Object type (optional): Blank=ALL otherwise specify cube, dimension, process, chore|
  |`pMatch`|String|`APQ.Demo*`|Wildcard match (mandatory): string* = begins with, *string = ends with, string = contains, *string* = contains|
  |`pConfirm`|String|`0`|Confirm (mandatory): Must be 1 and override the default value of 0 to run. Safeguard against accidental usage|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}APQ.Dim.ControlDimensionCopies.Update|Y|N|
  |}bedrock.cube.delete|Y|N|
  |}bedrock.dim.delete|Y|N|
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
  