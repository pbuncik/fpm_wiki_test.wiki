## Description
 The cube **}APQ Time Month Conversion** is used to store the conversion mapping between calendar month and financial month.  
 This allows the process **}APQ.Dim.Time.Update.Month.CalToFin.Conversion** to be run on any hierarchical time dimension where  the principal element names are code based (e.g. M01-M12) and convert display alias month names from calendar to financial months or vice versa.  
      
**Note:**     
 * This cube contains no rules.  
 * In order for the relative time period reporting to function correctly for fiscal year based time dimensions then a mapping text attribute needs to    also be maintained in the financial month dimension (as a text attribute not alias) so that the rules in **}APQ Time Relative Time Lookup** will function correctly to set the correct relative time periods.  
## Full Cube Dependencies
Cube doesn't have any cube dependencies.  
