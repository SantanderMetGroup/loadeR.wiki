**loadeR: An R package for climate data access**

_Bedia, J., Iturbide, M., Herrera, S. and Gutiérrez, J.M._

**loadeR** is an R package for climate data access in a user-transparent way building on NetCDF Java. It allows loading either local or remote data (from OPeNDAP servers) and is fully integrated with the User Data Gateway ([UDG](http://www.meteo.unican.es/udg-wiki)). This package has been conceived to work in the framework of both seasonal forecasting and climate change studies. Thus, it considers ensemble members as a basic dimension of the data structure. Moreover, loadeR is enhanced by [loadeR.ECOMS](https://github.com/SantanderMetGroup/loadeR.ECOMS) package which allows to remotely access harmonized data from several state-of-the-art seasonal forecasting databases stored at the [ECOMS-UDG](http://meteo.unican.es/ecoms-udg) (take a look at the current [ECOMS-UDG catalog](http://meteo.unican.es/trac/wiki/udg/ecoms/dataserver/catalog)).

This package is part of the **climate4R bundle**, formed by loadeR, [transformeR](https://github.com/SantanderMetGroup/transformeR), [downscaleR](https://github.com/SantanderMetGroup/downscaleR) and [visualizeR](https://github.com/SantanderMetGroup/visualizeR).

This wiki provides an up-to-date description of the package functionalities, with some worked examples:

1. [Package Installation (and known problems)](https://github.com/SantanderMetGroup/loadeR/wiki/Installation)
2. [Model Data (reanalysis and climate projections)](https://github.com/SantanderMetGroup/loadeR/wiki/Model-Data-(reanalysis-and-climate-projections))
   1. [Dataset definition and loading local grid data](https://github.com/SantanderMetGroup/loadeR/wiki/Dataset-definition-and-loading-local-grid-data)
   2. [Loading remote grid data](https://github.com/SantanderMetGroup/loadeR/wiki/Loading-remote-grid-data)
   3. [Loading data from the User Data Gateway (UDG)](https://github.com/SantanderMetGroup/loadeR/wiki/Loading-data-from-the-User-Data-Gateway-(UDG))
3. Observations (station and gridded data)
   1. [Standard (ASCII) format for station data](https://github.com/SantanderMetGroup/loadeR/wiki/Standard-(ASCII)-format-for-station-data)
   2. [Accessing and loading station data](https://github.com/SantanderMetGroup/loadeR/wiki/Accessing-and-loading-station-data)
   3. [Accessing and loading grid data](https://github.com/SantanderMetGroup/loadeR/wiki/Accessing-and-loading-grid-data)
4. Standard data manipulation
   1. [Harmonization](https://github.com/SantanderMetGroup/loadeR/wiki/Harmonization)
   2. [Exporting to netCDF](https://github.com/SantanderMetGroup/loadeR/wiki/Exporting-to-netCDF)