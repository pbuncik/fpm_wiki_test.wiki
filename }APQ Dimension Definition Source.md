## Description
 The cube **}APQ Dimension Definition Source** stores information on the mapping of dimension metadata when the source type is specified as  **CUBE** in the configuration cube **}APQ Dimension Definition**.  This cube is then read be the **}APQ.Dim.Definition.Load...** processes to build  dimensions from the entered data.  
  This allows for a standard modular approach to define & maintain TM1 dimensions which is easily extended to additional dimensions with no  additional coding.  All that is needed is for the selected datasource to conform to the defined apliqode framework standard (in terms of  columns for element definition, parent definition & attribute definition).  Providing a string cube as a data source ensures that no formatting  is required for the process to "just work".  _Note that a maximum of **100K rows**_ is allowed for.  
## Full Cube Dependencies
[}APQ Dimension Definition](}APQ-Dimension-Definition)  
[}APQ Dimension Definition Source](}APQ-Dimension-Definition-Source)  
