## Description
 The cube **APQ.Demo Sales Reconciliation Check Extended** is part of the **}APQ Reconciliation** family of cubes which perform automated reconciliation  checks of inter- or intra- cube values.  An example of how to use and configure the Reconciliation Application is included in the Apliqode  Framework using the **Sales Cube** family as an example.  
  **APQ.Demo Reconciliation Check Extended** displays a _range of values_ for each defined reconciliation item.  The dimensionality of the  cube is multi-dimensional however the _*exact dimensionlity will vary depending on the particular implementation*_.  The idea is  to add to the pre-defined automated checks dimensionality that is common or shared accross cubes in the model (e.g. currency, version, year, month, ...).  
 This allows for extended reporting on variances AND equally importantly when there is a variance it can be immediately drilled down on  to locate the source of the variance.  In a full implementation there may be one or several extended reconciliation cubes depending on  which dimensions are shared between which cubes.  
  The way the **APQ.Demo Reconciliation Check Extended** cube functions is via flexible generic rules which locate whether a dimension exists  in the cube in the appropriate TabDim order and replace the generic DB() formula reference with a specific !Dimension reference for the  dimensions use din the extended check cube.  For all other dimensions not present in the Extended cube the the single cell references defined  in **}APQ Reconciliation Setup Detail** are used.  
## Full Cube Dependencies
[APQ.Demo Sales Reconciliation Check Extended](APQ.Demo-Sales-Reconciliation-Check-Extended)  
[}APQ Reconciliation Setup](}APQ-Reconciliation-Setup)  
[}APQ Reconciliation Setup Detail](}APQ-Reconciliation-Setup-Detail)  
[}ElementAttributes_}APQ Reconciliation Item](}ElementAttributes_}APQ-Reconciliation-Item)  
