## Description
 The cube **}APQ Process Response Message** provides a standard framework to return a custom TI process success or failure response message  to a Excel sheet, websheet, or web UI.  Inclusion of the **}Clients** dimension allows for custom messages per user. A standard confirm  message (or success/failure message) can be entered against the Admin user (or a custom non-personal user) and pulled through to all other  users via rule.  
      
**Note:**     
 * Any TI process and or Excel sheet / websheet that requires custom response message functionality plus the TI process being executed    will need to be customized to read from and write to }APQ Process Response Message.  
 * This is a lookup cube with limited dimensionality and so does not require SkipCheck or Feeders.  
## Full Cube Dependencies
[}APQ Process Response Message](}APQ-Process-Response-Message)  
[}APQ Settings](}APQ-Settings)  
