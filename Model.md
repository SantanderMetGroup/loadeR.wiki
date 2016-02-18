# Model Data (reanalysis and climate projections)

The `loadeR` package relies on the powerful capabilities of the Unidata's [netCDF-Java libraries](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/documentation.htm). A slightly modified version of this open source software (v4.6-SNAPSHOT) is automatically linked when loading the package. This Java library lets `loadeR` to handle many different binary files formats besides NetCDF, such as HDF, GRIB, NEXRAD and access to local and remote datasets through [OPeNDAP](http://www.opendap.org/) and other remote access protocols. 

As we shall see, by using the [NetCDF Markup Language (NcML)](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/), which is an XML dialect, one can create virtual datasets by modifying and aggregating other files and/or datasets. The purpose of NcML is to allow:
      
* Metadata to be added, deleted, and changed.
* Variables to be renamed, added, deleted and restructured.
* Data from multiple CDM files to be combined (a.k.a. "aggregated").

Extended examples on how to create/modify NcML datasets can be accessed at [the NcML tutorial](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/Tutorial.html) and [the NcML cookbook](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/Cookbook.html).

***In `loadeR`, the NcML representation of a dataset will be often referred to simply as a "dataset".***
