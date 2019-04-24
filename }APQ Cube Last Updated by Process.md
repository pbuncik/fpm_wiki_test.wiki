## Description
 The cube **}APQ Cube Last Updated by Process** is updated automatically by each process using the standard _*process logging module code snippet*_  and the standard variable naming convention cCubTgt for the cube being acted on by the CellPut functions.  A timestamp is recorded when  the cube was updated and by which process.  Via rule the last run timestampt for the process is lookup up from the cube **}APQ Process Execution Log**  which makes side-by-side comparisson possible if the last process run timestamp is consistent with the cube update timestamp.  
## Full Cube Dependencies
[}APQ Cube Last Updated by Process](}APQ-Cube-Last-Updated-by-Process)  
[}ElementAttributes_}APQ Update Frequency](}ElementAttributes_}APQ-Update-Frequency)  
