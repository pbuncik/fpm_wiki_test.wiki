## Description
 The cube **}APQ Dimension SemiDynamic Subsets** is manually entered by the system administrators and/or power users. In terms of data entry  the setup is simple; the user enters:-  * a subset name  * alias to apply  * schedule (daily/weekly, day of week if weekly)  
 * Base member for MDX  * MDX Type (for automatic MDX generation or else enter a custom MDX expression)  
  The process **}APQ.Dim.Sub.SemiDynamicSubsets.Update** reads from the cube as a data source to create or update either a static or dynamic subset  based on the MDX expression.  The process accepts a dimension name as a filter or runs for all dimensions if the parameter is blank. The process  should be scheduled as part of a daily maintenance chore and/or called with the dimension name parameter as part of dimension maintenance processes.  
  This cube together with the TI process creates a standardized and robust way of maintaining and/or publishing MDX based static subsets even for  non-admin users as everything that is required is write access to this cube (or limited write access if combined with element security to the  **}APQ Dimensions** dimension).  
      
**Note:**     
 If power users are to be granted the ability to set up semi-dynamic subsets then they _must have **write** access to this cube_.  
 Element security is set automatically such that users only see the dimensions to which they have access.  
## Full Cube Dependencies
[}APQ Dimension SemiDynamic Subsets](}APQ-Dimension-SemiDynamic-Subsets)  
