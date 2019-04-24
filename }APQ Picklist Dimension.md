## Description
 The cube **}APQ PickList Dimension** if added as a reference to websheets can be used as a standard functionality to allow users to select  a dimension element via a DBR PickList as a replacement for a SUBNM selection.  Alternatively this cube can be referenced on a "user settings page"  where users select their default preferences for dimension element selection and other websheets reference this cube in order to pre-populate  title/filter SUBNMs with the user's default value for the dimension.  
  The functionality of this cube could easily be extended or modified to include other application/implementation specific picklists  or alter picklists from the standard options on a dimension by dimension basis.  
      
**Note:**     
 * All users must have write access to this cube. (Element security is set such that users only have write access to their user and users    only see the dimensions to which they have at least read access.)  
 * This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
## Full Cube Dependencies
[}APQ Dimension Defaults](}APQ-Dimension-Defaults)  
[}APQ Picklist Dimension](}APQ-Picklist-Dimension)  
[}APQ Settings](}APQ-Settings)  
[}ElementAttributes_}APQ Picklist Dimension Measure](}ElementAttributes_}APQ-Picklist-Dimension-Measure)  
