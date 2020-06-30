# Key Things 

Building [GridPACK](https://www.gridpack.org/) on Windows is not for
the faint of heart. [GridPACK](https://www.gridpack.org/) was
developed on and for high performance Linux or UNIX-like
systems. [GridPACK](https://www.gridpack.org/) depends on several
libraries that were also developed on and for UNIX-like systems. The
Windows programming model is very different from Linux or UNIX.  If
one is familiar with one, the other is very confusing.

On the other hand, a sucessful build will allow
[GridPACK](https://www.gridpack.org/) to take advantage full of multi-core
Windows systems.  

There are a number key things to keep in mind while attempting to
build [GridPACK](https://www.gridpack.org/) on Windows:

  * Make sure all code is compiled with the same compiler.  Even if
    you think only one version of MS Visual C++ is installed, there
    may be different compiler versions. Need to make certain that that
    the compiler `CL.EXE` is the same one that CMake uses.  Make sure
    all the libraries are built with the same compiler. 
    
  * Make sure all libraries are built with the same run time library
    option. There are 6 run time libraries. Code cannot be linked
    unless it all is built referencing the same run time library.  

  * The build description here is that recorded when GridPACK was
    built on a single system.  Your system is different. Adjustments
    will probably be required. 
    
  * A Windows user account building and/or debugging programs may need to
    have special permissions. Administrator privileges may also be
    necessary. 

# System Preparation

There are several requirements that need be installed.  These can be
installed in the normal Windows way:

  * [Visual C++](https://visualstudio.microsoft.com/) in some form.

     * A C++ compiler is necessary.  Instructions for this are
       elsewhere. The "free" ones, Visual Studio Express and
       Community, should work.
       
     * To get the 64-bit compilers for Visual Studio 2015, you need to
       run the "x64 Native Tools Command Prompt" (you may need to go
       into the Visual Studios folder and then into the Visual
       Studio Tools subfolder and then into the Windows Desktop
       Command Prompts folder under that to find it).

  * [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk/) 
  
    Usually, this is just installed with Visual Studio
    
  * [CMake](https://cmake.org/) is required. 
  
      During the installation    process, the dialog will ask if you
      want CMake added to PATH    variable. For some reason, the
      default is not to include    CMake. You should change the
      selection to add CMake to the PATH    for all users.  
      
  * A minimal [Cygwin](https://www.cygwin.com/) installation is necessary.

    * [Cygwin](https://www.cygwin.com/) is required to build, and test for,
      [PETSc](https://www.mcs.anl.gov/petsc/index.html). If the system
      has a Cygwin installation that is being used, it would probably
      be best to make another installation for GridPACK installation
      exclusively. If gcc and cmake are already installed in Cygwin,
      you can rerun the installer and deselect these packages (they
      can be found under the developer category).

    * Minimum required packages:
      * Base
      * Python
      * Make
    
    * Rename `/usr/bin/link.exe so` it does not interfere with Windows `LINK.EXE`
    
    * If you want to use a [Cygwin](https://www.cygwin.com/) shell to
      build and/or debug GridPACK applications:
      * Do not install a compiler set.
      * Do not install CMake. 

  * [Microsoft MPI](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi?redirectedfrom=MSDN)

    This appears to be the only modern implementation available for
    Windows. In the past, the OpenMPI and MPICH implementations were
    available for Windows, but no more. You will need to download both
    the .msi and .exe files.
    
    Some software to unpack .zip, .gz, and tar archives. Commands to
    unpack all of these archives are available with Cygwin. Windows
    can handle .zip archives natively.
    
  * (optional)
    [MS-MPI Debugger Extension](https://www.microsoft.com/en-us/download/details.aspx?id=39964)
    is useful for debugging problem with parallel programs.

  * (optional) [GIT](https://git-scm.com/)

    Git is used to obtaining the GridPACK and other code from the
    Github repository.  It also supplies a Linux-like command prompt,
    that is easier to use than [Cygwin](https://www.cygwin.com)'s,
    with some necessary Linux commands, like `patch` and `tar`.

# Build System Description

These instructions were produced while building on a single system.  

Batch files and shells scripts used to build GridPACK and its
dependencies on this system are in the source repository.

The writer had Administrator privileges on this system, which may be
necessary.    

# Build Prerequisite Libraries
## Boost


## Global Arrays



## METIS and ParMETIS

## Required PETSc Dependencies

On Linux/UNIX platforms, one would just have PETSc download and build its
dependencies during configuration.  Apparently the PETSc configuration
`--download` options do not work on Windows, however. Consequently,
those dependencies must be built individually.

### BLAS and LAPACK (CLAPACK)
### Suitesparse
### SuperLU_DIST

 [SuperLU_DIST]() is needed so a parallel direct linear solver is avaialble
to GridPACK Do not simply download the latest version of SuperLU_DIST. This will
not work with most versions of PETSc.  


## PETSc

Use version 3.10.5.  Newer versions have trouble. 
# Build GridPACK 
