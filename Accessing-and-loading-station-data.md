 


### Obtaining a quick overview of the dataset

The `loadeR` package contains the function `dataInventory` for a quick overview of the data contained in the dataset. In the case of stations data, the main argument to be provided is the path to the directory where the dataset (`stations.txt`, `variables.txt` and associated data) are stored (see section [3.1. Standard (ASCII) format for station data](http://meteo.unican.es/work/loadeR/wiki/Rmd_html/OformatStationData.html) of the Wiki for details on station data format).

For instance, this is a quick overview of the VALUE ECA\&D dataset using `dataInventory`. This dataset contains weather data of 86 stations spread over ***Europe***, and is available for download:



```r
download.file("http://meteo.unican.es/work/loadeR/data/VALUE_ECA_86_v2.tar.gz", 
              destfile = "mydirectory/VALUE_ECA_86_v2.tar.gz")
# Extract files from the tar.gz file
untar("mydirectory/VALUE_ECA_86_v2.tar.gz", exdir = "mydirectory")
# Data inventory
value <- "mydirectory/VALUE_ECA_86_v2"

```
```r
di <-dataInventory(value)

## [2016-02-18 11:05:49] Doing inventory ...
## [2016-02-18 11:05:50] Done.
```

The object loaded contains all the necessary information in order to make a call to the loading function `loadStationData`, including station codes, geolocation and details on the variable names, units ... :

```r
str(di)

## List of 3
##  $ Stations     :List of 4
##   ..$ station_id    : chr [1:86] "000012" "000013" "000014" "000015" ...
##   ..$ LonLatCoords  : num [1:86, 1:2] 15.4 11.4 13 12.9 16.4 ...
##   .. ..- attr(*, "dimnames")=List of 2
##   .. .. ..$ : chr [1:86] "000012" "000013" "000014" "000015" ...
##   .. .. ..$ : chr [1:2] "lon" "lat"
##   ..$ times         :List of 3
##   .. ..$ startDate: POSIXlt[1:1], format: "1961-01-01"
##   .. ..$ endDate  : POSIXlt[1:1], format: "2010-12-31"
##   .. ..$ timeStep :Class 'difftime'  atomic [1:1] 24
##   .. .. .. ..- attr(*, "units")= chr "hours"
##   ..$ other.metadata:List of 3
##   .. ..$ name    : chr [1:86] "GRAZ" "INNSBRUCK" "SALZBURG" "SONNBLICK" ...
##   .. ..$ altitude: int [1:86] 366 577 437 3106 198 100 156 4 139 179 ...
##   .. ..$ source  : chr [1:86] "ECA&D" "ECA&D" "ECA&D" "ECA&D" ...
##  $ Variables    :'data.frame':   4 obs. of  3 variables:
##   ..$ variable    : Factor w/ 4 levels "precip","tmax",..: 1 3 4 2
##   ..$ unit        : Factor w/ 2 levels "degC","mm": 2 1 1 1
##   ..$ missing.code: Factor w/ 1 level "NaN": 1 1 1 1
##  $ Summary.stats: NULL
```


Note that the last element of the inventory, named `Summary.stats` is NULL. By default, the inventory will return the basic information, but setting the argument `return.stats` to TRUE will return also a table summarizing the characteristics of the data (percentage of missing data, mean, min and max values):

```r
di2 <- dataInventory(value, return.stats= TRUE)

## [2016-02-18 11:05:50] Doing inventory ...
## [2016-02-18 11:05:56] Done.

di2$Summary.stats
```

A more concise summary of the available stations can be obtained using the `stationInfo` command. By default, it also returns a map with the locations of the available stations, labelled by their identification codes.

```r
stationInfo(value)

## [2016-02-18 11:05:56] Doing inventory ...
## [2016-02-18 11:05:56] Done.
```
![](http://meteo.unican.es/work/loadeR/wiki/figs/Observations1.png)

```r
##    stationID longitude latitude                          name altitude
## 1     000012  15.45000  47.0831                          GRAZ      366
## 2     000013  11.40000  47.2667                     INNSBRUCK      577
## 3     000014  13.00000  47.8000                      SALZBURG      437
## 4     000015  12.95000  47.0500                     SONNBLICK     3106
## 5     000016  16.35000  48.2331                          WIEN      198
## 6     000017   4.36640  50.8000                         UCCLE      100
## 7     000021  15.97810  45.8167                   ZAGREB-GRIC      156
## 8     000028  24.94780  60.1750           HELSINKI-KAISANIEMI        4
## 9     000029  25.67830  62.4019          JYVASKYLA-LENTOASEMA      139
## 10    000030  26.63310  67.3658                     SODANKYLA      179
## 11    000032   2.36670  47.0667                       BOURGES      161
## 12    000038   2.33670  48.8231                     PARIS-14E       75
## 13    000039   5.22670  43.4417           MARSEILLE-MARIGNANE        5
## 14    000042   8.79920  53.0464                        BREMEN        4
## 15    000048  11.01170  47.8017              HOHENPEISSENBERG      977
## 16    000054  13.06390  52.3833                       POTSDAM       81
## 17    000058  10.98670  47.4219                     ZUGSPITZE     2964
## 18    000059  19.91670  39.6167                         CORFU       11
## 19    000062  22.45000  39.6500                       LARISSA       72
## 20    000063  21.70000  36.8331                       METHONI       51
## 21    000107   8.31670  56.7667                     VESTERVIG       18
## 22    000113  10.60000  55.8500                    TRANEBJERG       11
## 23    000173   9.18920  45.4717                         MILAN      150
## 24    000175   9.05000  39.2331                      CAGLIARI       21
## 25    000176  12.58310  41.7831                 ROMA-CIAMPINO      105
## 26    000177  10.86670  45.3831            VERONA-VILLAFRANCA       68
## 27    000190  25.50310  69.4667                      KARASJOK      129
## 28    000191   9.05000  62.1000                KJOEREMSGRENDE      626
## 29    000192  10.53000  59.0267                       FAERDER        6
## 30    000194   4.87810  59.3078                        UTSIRA       55
## 31    000195  31.08440  70.3669                        VARDOE       14
## 32    000200  23.83310  54.8831                        KAUNAS       77
## 33    000201  21.06670  55.7331                      KLAIPEDA        6
## 34    000212  -6.73310  41.8000                      BRAGANCA      690
## 35    000214  -9.15000  38.7167              LISBOA-GEOFISICA       77
## 36    000217  21.35000  46.1331                          ARAD      116
## 37    000219  26.08310  44.5167             BUCURESTI-BANEASA       90
## 38    000229  -6.82920  38.8831        BADAJOZ-TALAVERALAREAL      185
## 39    000231  -4.48810  36.6667                        MALAGA        7
## 40    000232  -4.01030  40.7806                   NAVACERRADA     1894
## 41    000234  -2.03920  43.3075         SAN-SEBASTIAN-IGUELDO      251
## 42    000236   0.49139  40.8206 TORTOSA-OBSERVATORIO-DEL-EBRO       44
## 43    000239   7.58310  47.5500               BASEL-BINNINGEN      316
## 44    000242   8.96670  46.0000                        LUGANO      300
## 45    000243   9.35000  47.2500                       SAENTIS     2502
## 46    000244   8.56670  47.3831              ZUERISWITZERLAND      556
## 47    000272  -3.20000  55.3167                   ESKDALEMUIR      242
## 48    000274  -1.26670  51.7667                        OXFORD       63
## 49    000275  -3.08310  58.4500                          WICK       36
## 50    000322  -1.73310  48.0667                        RENNES       36
## 51    000330   9.28310  62.1167                       FOKSTUA      952
## 52    000332  17.53310  54.7500                          LEBA        2
## 53    000333  22.25000  52.2500                       SIEDLCE      152
## 54    000339  24.14390  65.8269                     HAPARANDA        5
## 55    000349  -6.32000  58.3300                     STORNOWAY        9
## 56    000350  -4.53310  53.2500                        VALLEY       11
## 57    000351   0.52389  53.1658                    WADDINGTON       68
## 58    000355   3.58310  44.1167                  MONT-AIGOUAL     1567
## 59    000450  24.15000  45.8000                         SIBIU      444
## 60    000462  11.99420  57.7158                      GOTEBORG        5
## 61    000465  18.33310  57.6667                         VISBY       42
## 62    000468   7.89310  54.1764                     HELGOLAND        4
## 63    000483  13.75580  51.1292             DRESDEN-KLOTZSCHE      227
## 64    000708  23.50060  60.8139          JOKIOINEN-JOKIOISTEN      104
## 65    000800   1.37810  43.6231              TOULOUSE-BLAGNAC      151
## 66    000951  27.63310  47.1667                          IASI      102
## 67    001009  24.76670  56.2000                        BIRZAI       60
## 68    001020  23.51670  54.2331                      LAZDIJAI      133
## 69    001051   7.41670  62.2333                       TAFJORD       15
## 70    001394  -8.41060  42.8878        SANTIAGO-DE-COMPOSTELA      370
## 71    001427  17.00000  66.3797                       JACKVIK      430
## 72    001662   7.33310  46.2167                          SION      482
## 73    001684  15.36670  44.5500                        GOSPIC      564
## 74    001686  16.45000  43.1667                          HVAR       20
## 75    001687  14.98310  44.8167                       ZAVIZAN     1594
## 76    002006  10.62000  51.8000                       BROCKEN     1142
## 77    002062  28.63000  44.2200                     CONSTANTA       13
## 78    002762   8.33080  48.9733                  RHEINSTETTEN      116
## 79    003919   2.73670  39.5606             PALMA-DE-MALLORCA        8
## 80    003946  -3.55560  40.4667                MADRID-BARAJAS      609
## 81    003991   8.65060  50.6008            GIESSEN-WETTENBERG      203
## 82    003994  13.43670  54.6817                        ARKONA       42
## 83    004002  10.27670  47.3989                    OBERSTDORF      806
## 84    004004  12.10310  49.0433                    REGENSBURG      365
## 85    005585  13.26000  61.1700                         SALEN      360
## 86    007682  25.09250  64.6833          SIIKAJOKI-REVONLAHTI       48
##    source
## 1   ECA&D
## 2   ECA&D
## 3   ECA&D
## 4   ECA&D
## 5   ECA&D
## 6   ECA&D
## 7   ECA&D
## 8   ECA&D
## 9   ECA&D
## 10  ECA&D
## 11  ECA&D
## 12  ECA&D
## 13  ECA&D
## 14  ECA&D
## 15  ECA&D
## 16  ECA&D
## 17  ECA&D
## 18  ECA&D
## 19  ECA&D
## 20  ECA&D
## 21  ECA&D
## 22  ECA&D
## 23  ECA&D
## 24  ECA&D
## 25  ECA&D
## 26  ECA&D
## 27  ECA&D
## 28  ECA&D
## 29  ECA&D
## 30  ECA&D
## 31  ECA&D
## 32  ECA&D
## 33  ECA&D
## 34  ECA&D
## 35  ECA&D
## 36  ECA&D
## 37  ECA&D
## 38  ECA&D
## 39  ECA&D
## 40  ECA&D
## 41  ECA&D
## 42  ECA&D
## 43  ECA&D
## 44  ECA&D
## 45  ECA&D
## 46  ECA&D
## 47  ECA&D
## 48  ECA&D
## 49  ECA&D
## 50  ECA&D
## 51  ECA&D
## 52  ECA&D
## 53  ECA&D
## 54  ECA&D
## 55  ECA&D
## 56  ECA&D
## 57  ECA&D
## 58  ECA&D
## 59  ECA&D
## 60  ECA&D
## 61  ECA&D
## 62  ECA&D
## 63  ECA&D
## 64  ECA&D
## 65  ECA&D
## 66  ECA&D
## 67  ECA&D
## 68  ECA&D
## 69  ECA&D
## 70  ECA&D
## 71  ECA&D
## 72  ECA&D
## 73  ECA&D
## 74  ECA&D
## 75  ECA&D
## 76  ECA&D
## 77  ECA&D
## 78  ECA&D
## 79  ECA&D
## 80  ECA&D
## 81  ECA&D
## 82  ECA&D
## 83  ECA&D
## 84  ECA&D
## 85  ECA&D
## 86  ECA&D
```

### Loading station data

The function `loadStationData` is the interface to acces observational datasets. There are several ways in which observations data can be queried. The most common cases are next presented.

#### Loading station data from station codes

Given the station codes provided by the inventory, it is possible to retrieve a time series for a selected station or several time series for several stations directly by the identification codes. This will load summer temperature data (JJA) for the period 1981-2000 for two stations: San Sebastian-Igueldo and Madrid-Barajas:

```r
example1 <- loadStationData(dataset = value, 
                            var="tmax", 
                            stationID = c("000234", "003946"), 
                            season = 6:8, 
                            years = 1981:2000)

## [2016-02-18 11:05:57] Loading data ...
## [2016-02-18 11:05:58] Retrieving metadata ...
## [2016-02-18 11:05:58] Done.

str(example1)

## List of 5
##  $ Variable:List of 1
##   ..$ varName: chr "tmax"
##  $ Data    : num [1:1840, 1:2] 29 22.4 15.2 18.2 23 20 27.4 28.8 17.6 16.8 ...
##   ..- attr(*, "dimensions")= chr [1:2] "time" "station"
##  $ xyCoords: num [1:2, 1:2] -2.04 -3.56 43.31 40.47
##   ..- attr(*, "dimnames")=List of 2
##   .. ..$ : chr [1:2] "000234" "003946"
##   .. ..$ : chr [1:2] "longitude" "latitude"
##  $ Dates   :List of 2
##   ..$ start: chr [1:1840] "1981-06-01 00:00:00" "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" ...
##   ..$ end  : chr [1:1840] "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" "1981-06-05 00:00:00" ...
##  $ Metadata:List of 4
##   ..$ station_id: int [1:2] 234 3946
##   ..$ name      : chr [1:2] "SAN-SEBASTIAN-IGUELDO" "MADRID-BARAJAS"
##   ..$ altitude  : int [1:2] 251 609
##   ..$ source    : chr [1:2] "ECA&D" "ECA&D"

```

#### Loading station data from geographical coordinates

Alternatively, we can choose a location by its coordinates. From the `stationInfo` output, we know the geographical coordinates of the San Sebastian-Igueldo (-2.03920, 43.3075). We can introduce these coordinates in the `lonLim` and `latLim` arguments. Note that it is not necessary to specify all the decimals, as the function will take care of finding the closest station to the given coordinate:

```r
example2 <- loadStationData(dataset = value, 
                            var="tmax", 
                            lonLim = -2.03, 
                            latLim = 43.3, 
                            season = 6:8, 
                            years = 1981:2000)

## [2016-02-18 11:05:58] Closest station located at 0.0119 spatial units from the specified [lonLim,latLim] coordinate
## [2016-02-18 11:05:59] Loading data ...
## [2016-02-18 11:06:00] Retrieving metadata ...
## [2016-02-18 11:06:00] Done.

str(example2)

## List of 5
##  $ Variable:List of 1
##   ..$ varName: chr "tmax"
##  $ Data    : num [1:1840, 1] 29 22.4 15.2 18.2 23 20 27.4 28.8 17.6 16.8 ...
##   ..- attr(*, "dimensions")= chr [1:2] "time" "station"
##  $ xyCoords: num [1, 1:2] -2.04 43.31
##   ..- attr(*, "dimnames")=List of 2
##   .. ..$ : chr "000234"
##   .. ..$ : chr [1:2] "longitude" "latitude"
##  $ Dates   :List of 2
##   ..$ start: chr [1:1840] "1981-06-01 00:00:00" "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" ...
##   ..$ end  : chr [1:1840] "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" "1981-06-05 00:00:00" ...
##  $ Metadata:List of 4
##   ..$ station_id: int 234
##   ..$ name      : chr "SAN-SEBASTIAN-IGUELDO"
##   ..$ altitude  : int 251
##   ..$ source    : chr "ECA&D"
```

#### Loading station data within a given geographical bounding box

A particular case of selection by coordinates is when all data within a given bounding box is desired. In this case, the `lonLim` and `latLim` arguments are filled with a vector of length two, defining the corners of the bounding box. For instance, running the next example, MARSEILLE-MARIGNANE, CAGLIARI, NAVACERRADA, SAN-SEBASTIAN-IGUELDO, etc. are loaded.

```r
example3 <- loadStationData(dataset = value, 
                            var="tmax", 
                            lonLim = c(-5,10), 
                            latLim = c(37,45), 
                            season = 6:8, 
                            years = 1981:2000)

## [2016-02-18 11:06:01] Loading data ...
## [2016-02-18 11:06:01] Retrieving metadata ...
## [2016-02-18 11:06:01] Done.

str(example3)

## List of 5
##  $ Variable:List of 1
##   ..$ varName: chr "tmax"
##  $ Data    : num [1:1840, 1:9] 30.4 27.8 25 22.2 27.2 30.1 28.1 28.2 30.3 31.2 ...
##   ..- attr(*, "dimensions")= chr [1:2] "time" "station"
##  $ xyCoords: num [1:9, 1:2] 5.227 9.05 -4.01 -2.039 0.491 ...
##   ..- attr(*, "dimnames")=List of 2
##   .. ..$ : chr [1:9] "000039" "000175" "000232" "000234" ...
##   .. ..$ : chr [1:2] "longitude" "latitude"
##  $ Dates   :List of 2
##   ..$ start: chr [1:1840] "1981-06-01 00:00:00" "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" ...
##   ..$ end  : chr [1:1840] "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" "1981-06-05 00:00:00" ...
##  $ Metadata:List of 4
##   ..$ station_id: int [1:9] 39 175 232 234 236 355 800 3919 3946
##   ..$ name      : chr [1:9] "MARSEILLE-MARIGNANE" "CAGLIARI" "NAVACERRADA" "SAN-SEBASTIAN-IGUELDO" ...
##   ..$ altitude  : int [1:9] 5 21 1894 251 44 1567 151 8 609
##   ..$ source    : chr [1:9] "ECA&D" "ECA&D" "ECA&D" "ECA&D" ...
```


#### Loading all stations

By default, the arguments defining the spatial domain of the query (`lonLim` and `latLim` or `stationID`) are NULL. If none of them is indicated, the function will load all available stations for the time domain selected:

```r
example4 <- loadStationData(dataset = value, 
                            var="tmax", 
                            season = 6:8, 
                            years = 1981:2000)

## [2016-02-18 11:06:02] Loading data ...
## [2016-02-18 11:06:03] Retrieving metadata ...
## [2016-02-18 11:06:03] Done.

str(example4)

## List of 5
##  $ Variable:List of 1
##   ..$ varName: chr "tmax"
##  $ Data    : num [1:1840, 1:86] 28.4 29.1 30.1 29.3 21.8 20.4 24.7 27.4 26.8 24.9 ...
##   ..- attr(*, "dimensions")= chr [1:2] "time" "station"
##  $ xyCoords: num [1:86, 1:2] 15.4 11.4 13 12.9 16.4 ...
##   ..- attr(*, "dimnames")=List of 2
##   .. ..$ : chr [1:86] "000012" "000013" "000014" "000015" ...
##   .. ..$ : chr [1:2] "longitude" "latitude"
##  $ Dates   :List of 2
##   ..$ start: chr [1:1840] "1981-06-01 00:00:00" "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" ...
##   ..$ end  : chr [1:1840] "1981-06-02 00:00:00" "1981-06-03 00:00:00" "1981-06-04 00:00:00" "1981-06-05 00:00:00" ...
##  $ Metadata:List of 4
##   ..$ station_id: int [1:86] 12 13 14 15 16 17 21 28 29 30 ...
##   ..$ name      : chr [1:86] "GRAZ" "INNSBRUCK" "SALZBURG" "SONNBLICK" ...
##   ..$ altitude  : int [1:86] 366 577 437 3106 198 100 156 4 139 179 ...
##   ..$ source    : chr [1:86] "ECA&D" "ECA&D" "ECA&D" "ECA&D" ...

```

The same behaviour can be expected with the time definition of the query. For instance, when `season` and/or `years` are left to their default value NULL, all months and/or years within the dataset will be returned.

### Plotting example

The next example plots the time series retrieved in the [example 1](https://github.com/SantanderMetGroup/loadeR/wiki/Accessing-Station-Data#loading-station-data-from-station-codes). Note that time is defined by lower and upper time bounds, rather than one single verification date:

```r
time <- as.POSIXlt(example1$Dates$start)
#First station
plot(time, example1$Data[,1],, ty = 'l', col = "blue", xlab = "time", ylab = "T (ºC)")
#Second station
lines(time, example1$Data[,2], ty = 'l', col = "red")
legend("bottomright", c("San Sebastian", "Madrid"), col = c("blue", "red"), lty = 1)
title("Tmax - JJA (1981-2000)")
```
![](http://meteo.unican.es/work/loadeR/wiki/figs/Observations2.png)

###Examples of available station datasets

####GSN 

The GSN dataset contains data for a ***World*** station network. A subset of the stations with at least the 75% of the data in the period 1979-2012 (374 stations), can be downloaded as follows:



```r
download.file("http://meteo.unican.es/work/loadeR/data/GSN_World.tar.gz", 
              destfile = "mydirectory/GSN_World.tar.gz")
# Extract files
untar("mydirectory/GSN_World.tar.gz", exdir = "mydirectory")
# Define the path to the data directory
gsn <- "mydirectory/GSN_World"
```


```r
gsnload <- loadStationData(gsn, var = "tmean")

## [2016-02-18 11:06:07] Loading data ...
## [2016-02-18 11:06:09] Retrieving metadata ...
## [2016-02-18 11:06:10] Done.
```
```r
library(downscaleR)
x <- getCoordinates(gsnload)$x
y <- getCoordinates(gsnload)$y
plot(x,y, pch = 10, col = "blue")
library(fields)
world(add=TRUE)
```
![](http://meteo.unican.es/work/loadeR/wiki/figs/Observations3.png)


___NOTE: The unit for temeparture variables in this dataset is 0.1 ºC. Characteristics of the variables in station data can be checked opening the *Variables.txt* file (see section [3.1. Standard (ASCII) format for station data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/OformatStationData.html))


####VALUE

The VALUE ECA&D dataset contains weather data of 86 stations spread over ***Europe***, and is available for download:


```r
download.file("http://meteo.unican.es/work/loadeR/data/VALUE_ECA_86_v2.tar.gz", 
              destfile = "mydirectory/VALUE_ECA_86_v2.tar.gz")
# Extract files from the tar.gz file
untar("mydirectory/VALUE_ECA_86_v2.tar.gz", exdir = "mydirectory")
# Data inventory
value <- "mydirectory/VALUE_ECA_86_v2"
```

```r
valueload <- loadStationData(value, var = "tmean")

## [2016-02-18 11:06:11] Loading data ...
## [2016-02-18 11:06:12] Retrieving metadata ...
## [2016-02-18 11:06:12] Done.
```
```r
library(downscaleR)
x <- getCoordinates(valueload)$x
y <- getCoordinates(valueload)$y
plot(x,y, pch = 10, col = "blue")
library(fields)
world(add=TRUE)
```

![](http://meteo.unican.es/work/loadeR/wiki/figs/Observations4.png)


***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/loadeR/wiki)


```{r}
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
## [1] grid      stats     graphics  grDevices utils     datasets  methods  
## [8] base     
## 
## other attached packages:
## [1] downscaleR_0.9-0      downscaleR.java_1.1-0 fields_8.3-6         
## [4] maps_3.0.2            spam_1.3-0            loadeR_0.2-0         
## [7] loadeR.java_1.1-0     rJava_0.9-8          
## 
## loaded via a namespace (and not attached):
##  [1] Rcpp_0.12.0       knitr_1.10.5      magrittr_1.5     
##  [4] MASS_7.3-44       munsell_0.4.2     evd_2.3-0        
##  [7] colorspace_1.2-6  lattice_0.20-31   plyr_1.8.3       
## [10] stringr_1.0.0     CircStats_0.2-4   tools_3.2.3      
## [13] parallel_3.2.3    nnet_7.3-11       dtw_1.17-1       
## [16] htmltools_0.2.6   abind_1.4-3       yaml_2.1.13      
## [19] digest_0.6.8      akima_0.5-12      formatR_1.2      
## [22] bitops_1.0-6      RCurl_1.95-4.7    evaluate_0.7     
## [25] rmarkdown_0.6.1   sp_1.1-0          proxy_0.4-15     
## [28] stringi_0.4-1     scales_0.2.5      boot_1.3-17      
## [31] verification_1.42
```
