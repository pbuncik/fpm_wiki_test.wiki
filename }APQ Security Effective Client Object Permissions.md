## Description
 The cube **}APQ Security Effective Client Object Permissions** calculates via rule all effective object permissions using the flat  **}APQ TM1 Objects** dimension conbined with **}APQ Groups** (which includes a "total Groups" element) annd numberic representation of  TM1 security level and the ConsolidatedMax function.  
  This cube shows the _**effective permission**_ for users to all cubes, dimension, processes, chores and applications. This is a feature  which is critically missing from TM1 natively.  This allows an administrator to see the security access level in effect for a user and  to trace the access level back to the originating group or groups.  This is a very useful capability for troubleshooting.  As the cube  uses rules referencing the actual TM1 security cubes the cube is always up-to-date as long as the **}APQ TM1 Objects** dimension is up to date.  
 (Which would usually be the case as the **}APQ.Dim.ControlDimensionCopies.Update** process is the first thing to set up.)  
      
**Note:**     
 This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
## Full Cube Dependencies
[}ClientGroups](}ClientGroups)  
[}ElementAttributes_}APQ Security Level](}ElementAttributes_}APQ-Security-Level)  
[}ElementAttributes_}APQ TM1 Object Type](}ElementAttributes_}APQ-TM1-Object-Type)  
