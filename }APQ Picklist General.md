## Description
 The cube **}APQ PickList General** if added as a reference to websheets can be used as a standard functionality to allow users to input  data (e.g a forecast driver or user preference) via a PickList.  For any settings that are generic accross all users this cube can still  be used but with the user writing to the _default user_ in **}APQ Clients** not their own user ID.  
  This allows for one generic cube to cater for PickList data entry for a variety of use cases where the picklist content itself is not  dependent of data elsewhere in the model.  
      
**Note:**     
 * All users must have write access to this cube.  
 * This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
      
**:warning:Caution:**  With parallel interaction there is no locking or contention risk, but over-using this cube in a large data entry model accross multiple applications  could cause constant clearing of cached values due to cube dependencies.  
## Full Cube Dependencies
[}APQ Picklist General](}APQ-Picklist-General)  
[}APQ Settings](}APQ-Settings)  
