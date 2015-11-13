For the latest stable release, the recommended installation procedure is to use the `install_github` command from the devtools R package. 
```R
￼devtools::install_github(c("SantanderMetGroup/loadeR.java","SantanderMetGroup/loadeR"))
```
Note that the auxiliary package `loadeR.java` is first installed. It contains the netCDF-Java API internally used by `loadeR`.

If your current installed version is not up-to-date, a warning message will be prompted on package load. 

An historic log of former versions and changes can be found [here](https://github.com/SantanderMetGroup/downscaleR/releases).