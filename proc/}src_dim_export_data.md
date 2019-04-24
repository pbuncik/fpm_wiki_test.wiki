## Description
 Assign Data Source ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDimName`|String||The name of the dimension|
  |`pPath`|String||The directory to export the file to|
  |`pMaxElements`|Numeric|`0`|Maximum dimension size|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
## Full Cube Dependencies
  
|Cube|Read|Write|Clear|
  |---|:-:|:-:|:-:|
  |Cube name given in process parameter `pDimName`|Y|N|N|
  