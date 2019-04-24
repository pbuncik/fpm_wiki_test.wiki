## Description
   
 Associate CAMID group to TM1 group.  
      
**Use Case:**     
 When group memberships are managed in an external system (e.g. Active Directory) which is synced to CAM, but security group permissions are managed  within TM1 security groups. By associating a CAM group to a native TM1 group all mambers of the CAM group will automatically be assigned to the  native group also.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pTM1Group`|String||Required: Native TM1 group|
  |`pCAMGroup`|String||Required: CAM Group ( can be principal name OR }TM1_DefaultDisplayValue )|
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
  |[}ElementAttributes_}Groups](}ElementAttributes_}Groups)|Y|N|N|
  |[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)|N|Y|N|
  