## Description
 The cube **}APQ Dimension Static Subsets and UDC** is manually edited by the system administrator and/or power users.  The cube serves  3 potential uses:  
 * Entry of user defined static subsets  * Entry of user defined single level manually defined consolidations (via flat list in the same way as static subset definition)  
 * Entry of hierarchical user defined consolidations (via entry of a list pf child/parent pairs)  
  This cube (and associated TI process) creates a standardized and robust way of maintaining manually defined list based static subsets and  user-defined consolidations.  Even for non-admin users as all that is required is write access to this cube (or limited write access  if combined with element security to the **}APQ Dimensions** dimension.)  
      
**Note:**     
 If power users are to be granted the ability to set up static subsets or user-defined consolidation then they _must have **write** access to this cube_.  
 Element security is set automatically such that users only see the dimensions to which they have access.  
## Full Cube Dependencies
[}APQ Dimension SemiDynamic Subsets](}APQ-Dimension-SemiDynamic-Subsets)  
[}APQ Dimension Static Subsets And UDC](}APQ-Dimension-Static-Subsets-And-UDC)  
[}APQ Settings](}APQ-Settings)  
