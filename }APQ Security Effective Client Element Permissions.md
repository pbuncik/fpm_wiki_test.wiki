## Description
 The cube **}APQ Security Effective Client Element Permissions** calculates via rule all effective dimension element permissions using the flat  **}APQ Dimension Elements** dimension in combination with **}APQ Dimensions** to exclude elements not existing in the dimension.  
  This cube shows the effective element permissions for users to all dimension elements for dimensions where element security has been applied  by the originating group or groups. This is a very useful capability for troubleshooting.  As the cube uses rules referencing the actual  TM1 security cubes the cube is always up-to-date as long as the **}APQ Dimension Elements** dimension has been updated with the current set of  elements in all dimensions where element security is applied.  
      
**Note:**     
 This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
## Full Cube Dependencies
[}APQ Security Effective Client Object Permissions](}APQ-Security-Effective-Client-Object-Permissions)  
[}ClientGroups](}ClientGroups)  
:warning:}elementsecurity_' | !}apq dimensions  
[}ElementAttributes_}APQ Security Level](}ElementAttributes_}APQ-Security-Level)  
