# Introduction

The `loadeR` package relies on the powerful capabilities of the Unidata's [netCDF-Java libraries](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/documentation.htm). A slightly modified version of this open source software (v4.6-SNAPSHOT) is automatically linked when loading the package. This is done by the dependency package [loadeR.java](https://github.com/SantanderMetGroup/loadeR.java), that performs the internal operations to initialize the Java Virtual Machine and the netCDF-Java API. Thus, the connection between R and Java must be fully operative in your system before being able to use this software.

Because an adequate configuration of R and Java can be troublesome in many cases, as reported by some users, this section gives some basic information on how to proceed when things do not work fine on the first go.

## Installing the `rJava` package

`​rJava` is a R package providing a low-level interface to Java from R. If Java is installed and adequately configured in your computer, the `rJava` package will be automatically downloaded if not present when installing the `loadeR ` package, as any other package dependency. However, in some cases during the installation an error message of this type may appear:

`ERROR: configuration failed for package ‘rJava’`



