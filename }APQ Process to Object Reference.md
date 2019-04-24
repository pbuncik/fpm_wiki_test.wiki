## Description
 The cube **}APQ Process to Object Reference** is an in TM1 augmentation to the relationships feature of Pulse. This cube is updated  by the processes **}APQ.Cub.ProcessToObjectReference.Update.0.Main** which reads the contents of all .pro files searching for CellPut,  
 DimensionElement, AttrPut and ProcessExecute function references and updates the respective Process to cube, dimension and process links.  
 The process **}APQ.Cub.ProcessToChoreReference.Update.0.Main** reads the contents of all .cho files and updates the process to chore  relationships.  
  This cube can be very useful for impact analysis to determine which processes act on which TM1 objects via a means which is very quick  and easy to use and adaptible for reporting in Excel or TM1 Web for documentation purposes.  
      
**Note:**     
 It is important to set the "SKIPMAP" attribute to True for cubes, dimensions, processes which should not have their TM1 model links  mapped due to interacting with large numbers of other objects such as **}APQ Settings** or **}APQ Process Execution Log**.  
## Full Cube Dependencies
[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)  
[}APQ Process Execution Log](}APQ-Process-Execution-Log)  
[}APQ Server Message Log Info](}APQ-Server-Message-Log-Info)  
[}DimensionProperties](}DimensionProperties)  
