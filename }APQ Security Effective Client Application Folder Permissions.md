## Description
 The cube **}APQ Security Effective Client Application Folder Permissions** is an augmentation to **}APQ Security Effective Client Object Permissions**  where all the user effective permissions are calculated (and transferred to this cube via rule). There is no additional information in this cube, however by substituting the structured  **}APQ Applications** dimension for the flat **}APQ TM1 Objects** dimension means that the Application folder permissions can be browsed in a more natural  and intuitive way using the folder structure of the **}APQ Applications** dimension.  
  This cube shows the effective permission for users to all application folders and application entries which is a feature critically missing from TM1 natively.  
 This allows an administrator to see the security access level in effect for a user as the cummulative result of all group memberships and to trace the  access level back to the originating group or groups.  
      
**Note:**     
 This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
## Full Cube Dependencies
[}APQ Security Effective Client Object Permissions](}APQ-Security-Effective-Client-Object-Permissions)  
