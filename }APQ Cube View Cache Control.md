## Description
 The cube **}APQ Cube View Cache Control** needs to be manually entered by the system administrator or authorised power user.  
 The purpose of the cube is to select per cube the views which should be pre-calculated or cached using the TI ViewConstruct function.  
 This can significantly improve user query time where cube data is relatively static. After selection of views to cache via picklist  this is done simply by calling the process **}APQ.Cub.Vue.Cache** with the (optional) pCube parameter for the selected cube for which to cache views.  
 If this parameter is blank or omitted then all configured views for all cubes will be pre-calculated.  
      
**Note:**     
 * It is imortant before using this process that **VMM** and **VMT** are properly configured in **}CubeProperties**.  
 * To grant power users the ability to set up view caching then they _*must have write access to this cube*_.  
 * Element security is set automatically such that users only see the cubes and views to which they have access.  
## Full Cube Dependencies
[}APQ Cube View Cache Control](}APQ-Cube-View-Cache-Control)  
[}APQ Cube Views](}APQ-Cube-Views)  
