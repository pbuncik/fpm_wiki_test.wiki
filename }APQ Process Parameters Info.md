## Description
 The cube **}APQ Process Parameters Info** is automatically compiled by the process **}APQ.Cub.ProcessParametersInfo.Update.0.Main**  by reading the contents of all the .pro files in the data directory and compiling into the cube the parameters of each process,  
 their type and the default value. This information is used by the process **}APQ.Server.ProcessParallelization.Run** which writes out  the tm1runti.exe and hustle.exe command files.  This allows for parallel loading to be set up in a very quick and seamless way with  little development overhead.  
## Full Cube Dependencies
[}APQ Process Parameters Info](}APQ-Process-Parameters-Info)  
