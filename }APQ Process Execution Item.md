## Description
 The cube **}APQ Process Execution Item** needs to be manually entered by the system administrator/developer as part of the setup of process  orchestration which can be either serialized or parallelized performed by the process **}APQ.Process.Item.Run**.  This setup can be used  either for complex process scheduling or as an almost complete replacement of TM1 chores.  
  A scheduled chore needs to contain only one process **}APQ.Process.Item.Run** which via parameter instructions is determined which "list"  of "execution items" to run.  This enables processes to be added or removed from a schedule or the order of execution to be changed very  flexibly just be writing into the **}APQ Process Execution Item** cube.  
      
**Note:**     
 This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
## Full Cube Dependencies
[}APQ Process Execution Item](}APQ-Process-Execution-Item)  
[}APQ Process Parameters Info](}APQ-Process-Parameters-Info)  
