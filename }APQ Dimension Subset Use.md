## Description
 The cube **}APQ Dimension Subset Use** is automatically compiled by the process **}APQ.Cub.DimensionSubsetUse.Update.0.Main**.  
 The cube tracks the relationship between views and subsets and can show all the views across all cubes in which a particular subset is used.  
 This can be useful when unable to delete subsets dud to the "used by view" error message.  
      
**Note:**     
 As the TI process to compile the view/subset relationships relies on powershell scrips to recurse through the data directory inspecting .vue  files the update can be slow if not limited to specific dimensions during the search.  
## Full Cube Dependencies
[}APQ Dimension Use](}APQ-Dimension-Use)  
