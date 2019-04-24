## Description
 This is the ultimate process logging cube, **}APQ Process Execution Log** is updated automatically by each process using the standardized  process logging code module snippet. This is the standard process logging cube which captures to second granularity each unique run of a  process with logging configured.  If configured manually in the prolog of each logged process then the runtime parameters are logged.  
 Automatically logged are start and finish time, execution run time, number of records, number of errors, name of error log, user,  
 execution count per day, total execution count **and process parameters**.  As well as logging to unique time intersections a separate  "last run" element is also logged for easy reference.  
  By integrating with the automated Relative Time subset and consolidation updates standard views are kept up to date for process runs  today & yesterday and other analysis views.  
## Full Cube Dependencies
[}APQ Process Execution Log](}APQ-Process-Execution-Log)  
[}ElementAttributes_}APQ ProcessExit Code](}ElementAttributes_}APQ-ProcessExit-Code)  
