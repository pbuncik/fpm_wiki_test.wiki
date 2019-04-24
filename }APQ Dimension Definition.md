## Description
 The cube **}APQ Dimension Definition** stores information on the mapping of dimension data sources (CSV, ODBC, Cube, Dimension, Process) for maintaining  dimensions using a standard format and consistent framework which is loaded by process **}APQ.Dim.Definition.Load...**   This allows for a standard modular approach to define & maintain TM1 dimensions which is easily extended to additional dimensions with no additional  coding.  All that is needed is for the selected datasource to conform to the defined apliqode framework standard (in terms of columns for element  definition, parent definition & attribute definition).  
  When configuring dimensions in this cube:  
 * **Global Dimension Parameters** are defined at the **Total Item** level (Group, Dimension ID, Sort Order, Unwinding) as these parameters    are independent of data source and need only be defined once  * **Source Type** & **Attribute** parameters are defined at the ITEM level as these are specific to a data source  * **Dimension Update** parameters are informational and are entered by TI  
## Full Cube Dependencies
[}APQ Dimension Definition](}APQ-Dimension-Definition)  
[}APQ Settings](}APQ-Settings)  
[}ElementAttributes_}APQ Dimension Definition Parameter](}ElementAttributes_}APQ-Dimension-Definition-Parameter)  
