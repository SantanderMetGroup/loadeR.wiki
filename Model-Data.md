1. [Package Installation (and known problems)](https://github.com/SantanderMetGroup/loadeR/wiki/Installation)
2. [Model Data (reanalysis and climate projections)](https://github.com/SantanderMetGroup/loadeR/wiki/Model-Data)
 1. [Dataset definition and loading local grid data](http://meteo.unican.es/work/loadeR/wiki/html/MDdatasetDefinition.html)
 2. [Loading remote grid data](http://meteo.unican.es/work/loadeR/wiki/html/MDaccessingGridData.html)
 3. [Loading data from the User Data Gateway (UDG)](http://meteo.unican.es/work/loadeR/wiki/html/MDloadingFromUDG.html)
2. Observations (station and gridded data)
 1. [Standard (ASCII) format for station data](http://meteo.unican.es/work/loadeR/wiki/html/OformatStationData.html)
 2. [Accessing and loading station data](http://meteo.unican.es/work/loadeR/wiki/html/OaccessingLoadingStationData.html)
 3. [Accessing and loading grid data](http://meteo.unican.es/work/loadeR/wiki/html/OaccessingGridData.html)
3. Standard data manipulation
 1. [Homogeneization](http://meteo.unican.es/work/loadeR/wiki/html/SDThomogeneization.html)
 2. [Creating multi-grids](http://meteo.unican.es/work/loadeR/wiki/html/SDTmultifield.html)
 3. [Spatio-temporal subsetting](http://meteo.unican.es/work/loadeR/wiki/html/SDTsubsetting.html)
 4. [Regridding and temporal aggregation (data collocation)](http://meteo.unican.es/work/loadeR/wiki/html/SDTregridding.html)

# Introduction

The `loadeR` package relies on the powerful capabilities of the Unidata's [netCDF-Java libraries](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/documentation.htm). A slightly modified version of this open source software (v4.6-SNAPSHOT) is automatically linked when loading the package. This is done by the dependency package [loadeR.java](https://github.com/SantanderMetGroup/loadeR.java), that performs the internal operations to initialize the Java Virtual Machine and the netCDF-Java API. The connection between R and Java is established through the [rJava package](https://cran.r-project.org/web/packages/rJava/index.html) so this package is included as a dependency of `loadeR`and might cause some problems during the installation process (see below).

# Installation

In principle, if your system has java installed (a version >= 1.7x is required), the following command should perform the whole installation without problems (requires the R package `devtools`):

```r
devtools::install_github(c("SantanderMetGroup/loadeR.java", "SantanderMetGroup/loadeR"))
```

Because an adequate configuration of R and Java can be troublesome in many cases, as reported by some users, this section gives some basic information on how to proceed when things do not work fine on the first go.

# Installation problems

## Problems installing the `rJava` dependency

`​rJava` is a R package providing a low-level interface to Java from R. If Java is installed and adequately configured in your computer, the `rJava` package will be automatically downloaded if not present when installing the `loadeR ` package, as any other package dependency. However, in some cases during the installation an error message of this type may appear:

`ERROR: configuration failed for package ‘rJava’`

This type of error most often appears when R does not find Java support in your system. In other words, R can't figure out where java is located in your system. In this case, configure variable JAVA_HOME can be set to point to a specific JRE/JDK, on the configure command line or in the environment (this is detailed in the [R documentation](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Java-support). 

For instance, a typical setting for ‘x86_64’ Linux is

`JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.51-4.b16.fc21.x86_64/jre`

Or for Windows:

`JAVA_HOME=C:\\Program Files (x86)\\Java\jdk1.7.0\\jre`


From R, it is possible to check the JAVA_HOME path by typing:

```{r}
Sys.getenv("JAVA_HOME")
```
Similarly, we can manually set it as follows (for instance a typical windows path):

```{r}
Sys.setenv(JAVA_HOME = "C:\\Program Files (x86)\\Java\jdk1.7.0\\jre")
```

or remove the current JAVA_HOME:

```{r}
Sys.setenv(JAVA_HOME = "")
```

After this, it is necessary to run `R CMD javareconf` from a terminal to update the settings.

### Linux Systems

A useful thread for Debian and similar distributions (Ubuntu...) related to the configuration of Java is given [here](http://askubuntu.com/questions/98319/correct-installation-and-configuration-of-openjdk-and-r)

Help on `rJava` package installation is given [here](http://stackoverflow.com/questions/2170043/r-apt-get-install-r-cran-foo-vs-install-packagesfoo/2170103#2170103)

As a general rule, it is highly recommended to install `rJava` from the terminal, for instance using apt-get install or similar (instructions for different Linux distributions can be seen in [this link](https://cran.r-project.org/bin/linux/)):

`~$ sudo apt-get install r-cran-rjava` 

### MacOSX

* Mac OS X comes with a preinstalled old Java version (1.6). In this case, even if a newer version of Java is installed, it is sometimes troublesome changing the default Java version to be used by R (or RStudio) to a newer one. You can see which version is used in an R session when loading the `loadeR` package (`library('loadeR')` gives a message with the Java version). This can be sometimes solves by opening R (or RStudio) from the terminal instead of directly clicking on the application icon 

`~$ R`

 or 

`~$ /Applications/RStudio.app/Contents/MacOS/RStudio`

Some links with further information follow: 

* java and OS X: ​http://stackoverflow.com/questions/26948777/how-can-i-make-java-use-the-newer-version-of-java-on-osx
* rJava and OS X: https://support.rstudio.com/hc/communities/public/questions/200650933-rJava-fails-to-load-in-RStudio-Desktop-OS-X
* java and Rstudio: https://support.rstudio.com/hc/en-us/community/posts/200650933-rJava-fails-to-load-in-RStudio-Desktop-OS-X

### Windows

As windows is by default installed for both 32 and 64 bit architectures, conflicts are usual. In order to adequately configure R and Java in Windows, the next steps should be followed:

1. As both directories, `C:/Program Files` and `C:/Program Files (x86)` exist, it may happen that R is looking for Java in one of them that does not hold the Java directory  with a suitable Java version (see above). Then, it should match the R version we are running.
2. R (and RStudio if used) must work in the same architecture that the Java version. In RStudio, it is possible to set the R version in the Menu Tools --> Global options --> General
3. The right `rJava` version matching the selected architecture should be installed. This can be checked by inspecting the existence of the directory x64 or i386 within the rJava folder created when installing the package, typically in something like `C:\Users\user\Documents\R\win-library\3.2\rJava`.


## Java version

As indicated before, the `loadeR` package will have limited functionality (and eventually will raise errors) when using obsolete versions of java (v < 1.7x). In order to detect possible problems in advance, a message with the autodetected java version by R will be given on `loadeR` start. Old versions will raise a warning.