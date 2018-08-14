
In this worked example we will use the same local dataset as that used in section [2.1. Dataset definition and loading local grid data](http://meteo.unican.es/work/loadeR/wiki/html/MDdatasetDefinition.html). This dataset comes from the NCEP/NCAR Reanalysis 1 encompassing the period 1961-2010 for the Iberian Peninsula domain and is available in a tar.gz file that can be downloaded and stored in a local directory as follows:

```r
download.file("http://meteo.unican.es/work/loadeR/data/Iberia_NCEP.tar.gz", 
              destfile = "mydirectory/Iberia_NCEP.tar.gz")
# Extract files from the tar.gz file
untar("mydirectory/NCEP_Iberia.tar.gz", exdir = "mydirectory")

```

```r
# First, the path to the ncml file is defined:
ncep.local <- "mydirectory/Iberia_NCEP/Iberia_NCEP.ncml"
```

### Direct data loading 

Before data loading, we do the inventory of the NcML file to identify the desired variable.
```r
di <- dataInventory(ncep.local)

## [2016-02-17 20:02:39] Doing inventory ...
## [2016-02-17 20:02:39] Retrieving info for 'Z' (5 vars remaining)
## [2016-02-17 20:02:39] Retrieving info for 'T' (4 vars remaining)
## [2016-02-17 20:02:40] Retrieving info for 'Q' (3 vars remaining)
## [2016-02-17 20:02:40] Retrieving info for '2T' (2 vars remaining)
## [2016-02-17 20:02:40] Retrieving info for 'SLP' (1 vars remaining)
## [2016-02-17 20:02:40] Retrieving info for 'pr' (0 vars remaining)
## [2016-02-17 20:02:40] Done.

#e.g. precipitation
str(di$pr)

## List of 4
##  $ Description: chr "Total Precipitation (DM)"
##  $ DataType   : chr "float"
##  $ Units      : chr "m"
##  $ Dimensions :List of 3
##   ..$ time:List of 4
##   .. ..$ Type      : chr "Time"
##   .. ..$ TimeStep  : chr "1.0 days"
##   .. ..$ Units     : chr "days since 1950-01-01 00:00:00"
##   .. ..$ Date_range: chr "1961-01-01T00:00:00Z - 2010-12-31T00:00:00Z"
##   ..$ lat :List of 3
##   .. ..$ Type  : chr "Lat"
##   .. ..$ Units : chr "degrees north"
##   .. ..$ Values: num [1:6] 35 37.5 40 42.5 45 47.5
##   ..$ lon :List of 3
##   .. ..$ Type  : chr "Lon"
##   .. ..$ Units : chr "degrees east"
##   .. ..$ Values: num [1:9] -15 -12.5 -10 -7.5 -5 -2.5 0 2.5 5
```

The corresponding variable name of the total precipitation is "pr" and the units are meters. We can load this data with `loadGridData`as follows:

```r
pr <- loadGridData(ncep.local, 
                  var = "pr",
                  lonLim = c(-12, 5), 
                  latLim= c(35,45), 
                  season= 6:8, 
                  years = 1981:2000)

## [2016-02-17 20:02:40] Defining geo-location parameters
## [2016-02-17 20:02:40] Defining time selection parameters
## [2016-02-17 20:02:40] Retrieving data subset ...
## [2016-02-17 20:02:41] Done
```

### Data loading with the dictionary file (harmonization)

The dictionary file is the tool used in `loadeR` to harmonize the variables according to its vocabulary:

```r
C4R.vocabulary()

##    identifier                           standard_name           units
## 1        hurs               2-meter relative humidity               %
## 2     hursmax       maximum 2-meter relative humidity               %
## 3     hursmin       minimum 2-meter relative humidity               %
## 4         hus                       specific humidity         kg.kg-1
## 5        huss               2-meter specific humidity         kg.kg-1
## 6          ps           air pressure at surface level              Pa
## 7         psl               air pressure at sea level              Pa
## 8        rlds  surface downwelling longwave radiation           W.m-2
## 9        rlut              toa outgoing longwave flux           W.m-2
## 10       rsds surface downwelling shortwave radiation           W.m-2
## 11         ta                         air temperature degrees Celsius
## 12        tas                 2-meter air temperature degrees Celsius
## 13     tasmax             maximum 2-m air temperature degrees Celsius
## 14     tasmin             minimum 2-m air temperature degrees Celsius
## 15       tdps            2-meter dewpoint temperature degrees Celsius
## 16         tp              total precipitation amount              mm
## 17         ua                           eastward wind           m.s-1
## 18        uas              eastward near-surface wind           m.s-1
## 19         va                          northward wind           m.s-1
## 20        vas             northward near-surface wind           m.s-1
## 21        wss                 near-surface wind speed           m.s-1
## 22     wssmax         maximum near-surface wind speed           m.s-1
## 23          z                            geopotential          m2.s-2
## 24         zg                     geopotential height               m
## 25         zs                    surface geopotential          m2.s-2
## 26        zsg             surface geopotential height               m
```

It gives the nomenclature between the standard naming convention of the vocabulary and the dataset naming. In this worked example, the dictionary file can be accessed at the location where the tar.gz file has been extracted (NCEP_Iberia.dic).

```r
dictionary <- "mydirectory/NCEP_Iberia/Iberia_NCEP.dic"
```
```r
read.table(dictionary, header = TRUE, sep = ",")

##   identifier short_name time_step lower_time_bound upper_time_bound aggr_fun  offset        scale deaccum
## 1        hus          Q       24h                0               24     mean    0.00    1.0000000       0
## 2        psl        SLP       24h                0               24     mean    0.00    1.0000000       0
## 3         ta          T       24h                0               24     mean -273.15    1.0000000       0
## 4          z          Z       24h                0               24     mean    0.00    0.1020408       0
## 5        tas         2T       24h                0               24     mean -273.15    1.0000000       0
## 6         tp         pr       24h                0               24      sum    0.00 1000.0000000       0
```

#### Variable name

When loading data with function `loadGridData`, the particular variables of each dataset are translated -and transformed if necessary- into the common vocabulary by means of a dictionary if the argument `dictionary = TRUE` is specified. The function will perform all the necessary transformations to return the standard variables, as defined in the vocabulary. Thus, by means of the dictionary we do not need to care about specific variable names into different datasets.

Next, we illustrate a simple example of the use of the dictionary file. 

The standard variable name for the total precipitation is "pr".

```r
pr2 <- loadGridData(ncep.local, var = "pr", dictionary = TRUE)

## [2016-02-17 20:02:41] Defining homogeneization parameters for variable "pr"
## [2016-02-17 20:02:41] Defining geo-location parameters
## [2016-02-17 20:02:41] Defining time selection parameters
## [2016-02-17 20:02:41] Retrieving data subset ...
## [2016-02-17 20:02:42] Done
```

The NCEP dataset uses the variable name "pr" for precipitation, thus, if we use the standard name "pr" to load the data without a dictionary, function `loadGridData` will return an error:

```r
pr3 <- loadGridData(ncep.local, var = "pr", dictionary = FALSE)
# Returns the error message:
## Error in loadGridData("mydirectory/NCEP_Iberia/Iberia_NCEP.ncml",  : 
##  Variable requested not found
## Check 'dataInventory' output and/or dictionary 'identifier'.
```

#### Variable units

Another useful operation maid by means of the dictionary is the unit transformation. Since the standard units for "pr" are millimeters, in this example, the dictionary also transforms meters into millimeters. This is done by the scaling factor that is set in the dictionary file (in this case 1000). We realize about the transformation comparing the structures of the objects created above: pr (without dictionary) and pr2 (with dictionary).

```r
str(pr[1:2])

## List of 2
##  $ Variable:List of 2
##   ..$ varName: chr "pr"
##   ..$ level  : NULL
##   ..- attr(*, "use_dictionary")= logi FALSE
##   ..- attr(*, "description")= chr "Total Precipitation (DM)"
##   ..- attr(*, "units")= chr "m"
##   ..- attr(*, "longname")= chr "pr"
##   ..- attr(*, "daily_agg_cellfun")= chr "none"
##   ..- attr(*, "monthly_agg_cellfun")= chr "none"
##   ..- attr(*, "verification_time")= chr "none"
##  $ Data    : num [1:1840, 1:5, 1:8] 0 0 0 0 0 ...
##   ..- attr(*, "dimensions")= chr [1:3] "time" "lat" "lon"

str(pr2[1:2])

## List of 2
##  $ Variable:List of 2
##   ..$ varName: chr "tp"
##   ..$ level  : NULL
##   ..- attr(*, "use_dictionary")= logi TRUE
##   ..- attr(*, "description")= chr "Total Precipitation (DM)"
##   ..- attr(*, "units")= chr "mm"
##   ..- attr(*, "longname")= chr "total precipitation amount"
##   ..- attr(*, "daily_agg_cellfun")= chr "none"
##   ..- attr(*, "monthly_agg_cellfun")= chr "none"
##   ..- attr(*, "verification_time")= chr "none"
##  $ Data    : num [1:18262, 1:6, 1:9] 0.2284 0 0 0 0.0308 ...
##   ..- attr(*, "dimensions")= chr [1:3] "time" "lat" "lon"
```
***
NOTE: more advanced features for unit handling and conversion after data loading are available through the climate4R package [`convertR`](https://github.com/SantanderMetGroup/convertR)
***


#### Other parameters 

As shown in the example, there are other parameters which define the temporal characteristics of the data and other conversion operations needed to obtain the final data according to the user's needs. The following parameters need to be included in the *.dic* file:

* **identifier**: this is the name of the standard variable, as defined in the vocabulary
* **short_name**: this is the name with which the original variable has been coded in the dataset 
* **time_step**: time scale of the data. For instance, 24h (for daily data), 3h ...
* **lower_time_bound** and **upper_time_bound**: temporal range of the data. These parameters indicate the lower and upper bound of the time interval for which the data are representative. For instance, instantaneous variables will have identical lower/upper bounds, while a value that is representative of a daily amount (e.g., total accumulated precipitation in 24 h, or mean daily temperature), will have the corresponding lower/upper bounds for which the value apply (e.g. from 00:00 of day 1 to 00:00 of day 2), being the value closed by the left and open by the right.
* **deaccum**: in case of cumulative variables (e.g. precipitation) sometimes to obtain the data associated to a particular period it is needed to subtract two consecutive data (deaccumulate). This case are considered with this parameter when it is activated (deaccum=`1`).
* **cell_method**: function of time aggregation between the lower and upper time bound. For instance, its value is "none" for instantaneous variables, "mean" for mean daily temperatures or "sum" for daily precipitation values. See the example below.
 * **offset**: constant summed to the original variable for units conversion (e.g.: offset = -273.15 for conversion from Kelvin to Celsius)
* **scale**: scale factor applied to the original variable for units conversion (e.g.: scale = 0.001 for conversion from m to mm)
* **deaccum**: This is a logical flag (0 = FALSE, 1= TRUE), which indicates if the variable should be de-accumulated at each time step. Typically applied to precipitation in some forecast datasets.
* **derived**: this value is internally used by the loading functions to know if the variable is derived from any other variable(s) or can be directly read from the dataset.
* **interface**: this is a internal value used by the loading functions.

Note that all the fields above need to be included in the dictionary file. Their ordering is not important, as long as their names are preserved.

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/loadeR/wiki)

```r
print(sessionInfo())

## R version 3.2.3 (2015-12-10)
## Platform: x86_64-pc-linux-gnu (64-bit)
## Running under: Ubuntu 14.04.3 LTS
## 
## locale:
##  [1] LC_CTYPE=en_US.UTF-8          LC_NUMERIC=C                 
##  [3] LC_TIME=es_ES.UTF-8           LC_COLLATE=en_US.UTF-8       
##  [5] LC_MONETARY=es_ES.UTF-8       LC_MESSAGES=en_US.UTF-8      
##  [7] LC_PAPER=es_ES.UTF-8          LC_NAME=es_ES.UTF-8          
##  [9] LC_ADDRESS=es_ES.UTF-8        LC_TELEPHONE=es_ES.UTF-8     
## [11] LC_MEASUREMENT=es_ES.UTF-8    LC_IDENTIFICATION=es_ES.UTF-8
## 
## attached base packages:
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] loadeR_0.2-0      loadeR.java_1.1-0 rJava_0.9-8      
## 
## loaded via a namespace (and not attached):
##  [1] lattice_0.20-31 digest_0.6.8    bitops_1.0-6    grid_3.2.3     
##  [5] formatR_1.2     magrittr_1.5    spam_1.3-0      evaluate_0.7   
##  [9] stringi_0.4-1   sp_1.1-0        akima_0.5-12    rmarkdown_0.6.1
## [13] tools_3.2.3     stringr_1.0.0   RCurl_1.95-4.7  maps_3.0.2     
## [17] fields_8.3-6    yaml_2.1.13     abind_1.4-3     htmltools_0.2.6
## [21] knitr_1.10.5

```
