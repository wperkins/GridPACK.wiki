# Key Things 

Building [GridPACK](https://www.gridpack.org/) on Windows is not for
the faint of heart. [GridPACK](https://www.gridpack.org/) was
developed on and for high performance Linux or UNIX-like
systems. [GridPACK](https://www.gridpack.org/) depends on several
libraries that were also developed on and for UNIX-like systems. The
Windows programming model is very different from Linux or UNIX.  If
you are familiar with one, the other is usually confusing.

On the other hand, a sucessful build will allow
[GridPACK](https://www.gridpack.org/) to take full advantage of multi-core
Windows systems, or perhaps a Windows cluster. 

There are a number key things to keep in mind while attempting to
build [GridPACK](https://www.gridpack.org/) on Windows:

  * Make sure all code is compiled with the same compiler.  Even if
    you think only one version of MS Visual C++ is installed, there
    may be different compiler versions. Need to make certain that that
    the compiler `CL.EXE` is the same one that
    [CMake](https://cmake.org/) uses.  Make sure all the libraries are
    built with the same compiler.
    
  * Make sure all libraries are built with the same run time library
    option. There are 6 run time libraries. Code cannot be linked
    unless it all is built referencing the same run time library.  

  * The build description here is that recorded when GridPACK was
    built on a single system.  Your system is different. Adjustments
    will probably be required. 
    
  * A Windows user account building and/or debugging programs may need to
    have special permissions. Administrator privileges may also be
    necessary. 
    
  * In these instructions, everything is done from the Command
    Prompt. Open a 64-bit Visual Studio command prompt, which should
    be available from the Start Menu. If your version of Visual Studio
    has more than one type of Command Prompt, use the "Developer"
    prompt. You may need to open Command Prompts as administrator,
    depending on your installation and user account. To do this, mouse
    over the Command Prompt field and right-click. A menu should show
    up with "Run as Administrator" as one of the options. Type, or
    copy and paste, the commands below into that command prompt
    window.
    
  * **Disclaimer**: Some of the actions listed here may require
    Administrator privileges. Mistakes made with Administrator
    privileges can do serious damage to your system.  If you are
    uncomfortable using Administrator privileges, don't. If you damage
    your system, it is *your* fault.
    
  * **Disclaimer**: The writer is not a Windows developer.

# System Preparation

There are several requirements that need be installed.  These can be
installed in the normal Windows way:

  * [Visual C++](https://visualstudio.microsoft.com/) in some form.

     * A C++ compiler is necessary.  Instructions for this are
       elsewhere. The "free" ones, Visual Studio Express and
       Community, should work, but were not tested.  Visual Studio
       2015 was used here.  
       
     * Use 64-bit compilers on a 64-bit system. To get the 64-bit
       compilers for Visual Studio 2015, you need to use the "x64 Native
       Tools Command Prompt" (you may need to go into the Visual
       Studios folder and then into the Visual Studio Tools subfolder
       and then into the Windows Desktop Command Prompts folder under
       that to find it).

  * [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk/),
    which is usually installed with Visual Studio
    
  * [CMake](https://cmake.org/) is required. 
  
      During the installation process, the dialog will ask if you
      want CMake added to `PATH` variable. For some reason, the
      default is not to include CMake. You should change the
      selection to add CMake to the `PATH` for all users.
      
  * A minimal [Cygwin](https://www.cygwin.com/) installation is necessary.

    [Cygwin](https://www.cygwin.com/) is required to build, and test
    for, [PETSc](https://www.mcs.anl.gov/petsc/index.html). If the
    system has a Cygwin installation that is being used, it would
    probably be best to make another installation for GridPACK
    installation exclusively. If gcc and cmake are already installed
    in Cygwin, you can rerun the installer and deselect these packages
    (they can be found under the developer category).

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

    This appears to be the only modern MPI implementation available for
    Windows. Download and install both
    the .msi and .exe files.
    
  * Some software to unpack .zip, .gz, and tar archives. Commands to
    unpack all of these archives are available with
    [Cygwin](https://www.cygwin.com/) or the
    [GIT](https://git-scm.com/) shell. Windows can handle .zip
    archives natively. [7-Zip](https://www.7-zip.org/) also handles
    these archive types.
    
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

## Compiler Identification



# Build Prerequisite Libraries

  * Choose a single place to install
    [GridPACK](https://www.gridpack.org/) and related libraries,
    `C:\GridPACK` or `C:\Users\TheUser\gridpack`. Avoid a path with
    spaces or special characters in it. It's convenient to set an
    (user) environment variable to hold this path. `GridPACKDir` is
    used here. 
    
  * Make a folder in a convenient location in which source archives
    can be unpacked and the builds can be
    performed. `%GridPACKDir%\src` is used here[^1]. Again, avoid a path
    with spaces or special characters in it.
    
  * Open an appropriate "Developer" Command Prompt as described
    above.  It may be necessary to adjust the `PATH` environment
    variable to remove anything that might interfere with the build
    process. These steps are suggested
    * In the Command Prompt, type
      ```
      echo %PATH%
      ```
    * Mark and copy the result and paste it into a text editor like
      NotePAD. Make it into a single line, being careful to preserve
      any spaces.
    * Examine each path entry, separated by `;`, and remove those that
      are unneeded or might interfere.  Some examples:
      * The R statistics package has commands like `make` that
        interfere with [Cygwin](https://www.cygwin.com/).
      * The only Python available should be that from
        [Cygwin](https://www.cygwin.com/). 
    * Save the editted `PATH` in a text file for future reference.
    * Mark and copy the editted `PATH` and in the Command Prompt, type
      ```
      set PATH=
      ``` 
      and paste the new path. 
      
  * Make sure that MPI variables are set correctly by typing,
    ```
    set msmpi
    ```
    The response should be something like
    ```
    MSMPI_BIN=C:\Program Files\Microsoft MPI\Bin\
    MSMPI_INC=C:\Program Files (x86)\Microsoft SDKs\MPI\Include\
    MSMPI_LIB32=C:\Program Files (x86)\Microsoft SDKs\MPI\Lib\x86\
    MSMPI_LIB64=C:\Program Files (x86)\Microsoft SDKs\MPI\Lib\x64\
    ```

  * Make sure the `MPIEXEC` command is available.
  
  * The caret ^ character is the line continuation character for
    Command Prompt window. 
    
## Boost

  * Download source from
    [here](https://sourceforge.net/projects/boost/files/boost/and) and
    unpack in the source directory. Version 1.68.0 was used here and
    seemed to work out of the box.  
    
  * Bootstrap `boost.build`, with
    ```
    .\bootstrap.bat
    ```
  * Add `using mpi ;` to `project-config.jam`
  
  * Configure, build, and install:
    ```
    .\b2 ^
       --prefix="%GridPACKDir%" ^
       --with-mpi ^
       --with-serialization ^
       --with-random ^
       --with-filesystem ^
       --with-system ^
       --build-type=complete ^
       threading=single ^
       address-model=64 ^
       link=static runtime-link=shared ^
       install
    ```

Notes:

  * Boost decorates the library names with the compiler version, so
    explicitly specify the compiler and make sure that's the compiler
    you use for GridPACK. If multiple compilers are available, it is
    possible to force the boost configuration to pick a specific one
    by adding an option like `-toolchain=msvc-11.0` to the `.\b2`
    arguments. 
    
  * Some references:
    * [A pretty complete set of instructions for building Boost on Windows with MPI](https://stackoverflow.com/questions/26147564/how-to-build-boost-mpi-for-ms-mpi-with-visual-studio-2012) 
    * [Official Boost build instructions](https://www.boost.org/doc/libs/1_61_0/more/getting_started/windows.html).
        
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

# Notes
  * CMake refuses to use 

[^1]: The value of an environment or batch script variable is obtained
by placing the name between `%`. 
