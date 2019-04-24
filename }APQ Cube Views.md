## Description
 The cube **}APQ Cube Views** is automatically compiled by reading the }Views control dimensions which are created automatically per cube from TM1 v11.  
 This is done by a combination of the processes **}APQ.Dim.ControlDimensionCopies.Update** and **}APQ.Cub.CubeViews.Update**.  
 The cube allows for an easy overview of the number of cube views per cube however this is quite trivial in itself. What is of  significant value is that this cube includes an autonatically generated _*TM1 Web URL API string*_ for each public cube view  which is very useful for constructing TM1 Web applications and menus.  
      
**Note:**     
 * In order to implement automated "site map" functionality for cube view URLs _all users must have read access to this cube_.  
 * Element security is set automatically such that users only see the cubes and views to which they have access.  
## Full Cube Dependencies
[}APQ Cube Views](}APQ-Cube-Views)  
