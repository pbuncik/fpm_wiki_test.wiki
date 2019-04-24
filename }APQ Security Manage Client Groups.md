## Description
 The cube **}APQ Security Manage Client Groups** allows user group memberships to be managed within the apliqode framework.  
  A useful feature of managing users & groups via this cube is that both users and groups can be selectively deactivated.  
 That is all associations are kept but not applied when setting up the security model. This is useful for example to inactivate a  user which will keep all defined group memberships in the **}APQ Security Manage Client Groups** cube but clear all links within  **}ClientGroups**. This allows the user to be cloned to another user or to be reactivated at a later date. Similarly deactivating  a group can be useful when trouble-shooting the effect of the group on cummulative security access.  
  The memberships entered in this cube are applied by running the **}APQ.Security.AssignClientGroups** process.  
## Full Cube Dependencies
[}APQ Security Manage Client Groups](}APQ-Security-Manage-Client-Groups)  
[}ClientGroups](}ClientGroups)  
