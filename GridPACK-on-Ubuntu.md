# GridPACK on Ubuntu 16.04 LTS
GridPACK is relatively easy to build or install on Ubuntu Linux.  Working packages for [GridPACK prerequisites](https://www.gridpack.org/wiki/index.php/Software_Required_to_Build_GridPACK) are available from standard repositories.  
## GridPACK Binary Package Installation
If you do not need to modify the GridPACK source, e.g.use the GridPACK example applications or just build your own application, you can install the binary package from the GridPACK PPA.  Add the PPA to your system, and install GridPACK with
```
sudo add-apt-repository ppa:wperkins/gridpack-ppa
sudo apt-get update
sudo apt-get install gridpack-dev
```
To use GridPACK, you will also need to install [CMake](https://cmake.org/):
```
sudo apt-get install cmake
```
Make sure your installation works by building and running one of the example applications, e.g. power flow:
```
mkdir tmpbuild
cd tmpbuild
cmake /usr/share/gridpack/example/powerflow
make
mpiexec -np 4 ./powerflow.x
```
Also, you can run the installed powerflow application on this same input:
```
mpiexec -np 4 /usr/bin/pf.x
```
GridPACK can be removed with
```
sudo apt-get purge gridpack-dev
sudo apt autoremove
```

## Build GridPACK from Source
