## Description
 **}APQ Settings** is the central parameter lookup cube for system values for Apliqode Framework.  This cube is referenced heavily in all  Prolog declarations of each framework TI process to obtain system values all from a central repository. (Change once, change globally everywhere!)  
 Custom model-specific processes should also pull system parameter values from this cube. If the provided _TI process templates_ have been used  then this should be a standard development practice.  
  Warning:  
 Values in this cube MUST be customised for every implementation to ensure proper functioning of the framework.  
 E.g. data directory location, debug location, location of Hustle & RunTI, etc.  
      
**Note:**     
 Custom or model specific parameters can also be added to do away with the need to have an additional "SYS Parameters" cube on the system.  
 **}APQ Parameters** is the defacto _measure_ dimension for the cube.  
## Full Cube Dependencies
[}APQ Settings](}APQ-Settings)  
[}APQ Time Relative Time Lookup](}APQ-Time-Relative-Time-Lookup)  
