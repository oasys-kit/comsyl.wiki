This guide documents the installation of COMSYL at the ESRF SLURM cluster. The installation was performed by Rainer Wilcke who also  wrote this guide.

The installation requires to work on a node where "/sware" write-enabled, and the user has rights to write on it. 

This guide is for system maintainers, not for users. To run COMSYL on SLURM at ESRF please visit https://github.com/oasys-kit/comsyl/wiki/running-COMSYL-at-the-ESRF-in-SLURM-cluster

This guide contains the instructions for installing

- [PETSC](###Installation%20of%20PETSC)
- [petsc4py](###Installation%20of%20petsc4py)
- [SLEPc](###Installation%20of%20SLEPc)
- [slepc4py](###Installation%20of%20slepc4py)
- [mpi4py](###Installation%20of%20mpi4py)
- [COMSYL](#Installation%20of%20COMSYL)


- [Installation of PETSC](#installation-of-petsc)
- [Installation of petsc4py](#installation-of-petsc4py)
- [Installation of SLEPc](#installation-of-slepc)
- [Installation of slepc4py](#installation-of-slepc4py)
- [Installation of mpi4py](#installation-of-mpi4py)
- [Installation of COMSYL](#installation-of-comsyl)

as well as information on creating the "module" configuration files for PETSC,
SLEPc, mpi4py and COMSYL.


### Installation of PETSC

Follow the information of the "PETSC Installation" guide in
https://www.mcs.anl.gov/petsc/documentation/installation.html

The instructions are for the PETSC version "3.14.4". If a different version is
to be installed, change the commands below accordingly.

Download "petsc-3.14.4.tar.gz" from https://www.mcs.anl.gov/petsc and untar it
into a convenient directory.

In the "petsc-3.14.4" subdirectory, define the environment variable

```
export PETSC_DIR=`pwd`
```

Then select the OpenMPI 4.1.0 environment and, following the information of
the PETSC Installation Guide, also provide the Intel 2019 MKL libraries with
the two commands
```
   module load Intel/2019
   module load openmpi/4.1.0
```

Note: that has to be done in this order, because Intel also provides an MPI
environment. If it is done in the reverse order, the compilation would use the
Intel MPI and not the OpenMPI one.

Use the "configure" command with the added parameter
```
   --with-blaslapack-dir=$MKLROOT
```

for the Intel MKL libraries, as specified in the PETSC Installation Guide. The
environment variable "MKLROOT" is set by the "module load Intel/2020" command.

Switch off the default "debug" mode with the option
```
   --with-debugging=0
```

To configure with complex number arithmetic, use the option
```
   --with-scalar-type=complex
```

Finally, in order to install the software into the "module" repertory, add the
option
```
   --prefix=/sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4
```

The configuration command is therefore
```
   python2 ./configure \
   --prefix=/sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4 \
   --with-scalar-type=complex --with-debugging=0 \
   COPTFLAGS='-O3 -march=native -mtune=native' \
   CXXOPTFLAGS='-O3 -march=native -mtune=native' \
   FOPTFLAGS='-O3 -march=native -mtune=native' --with-blaslapack-dir=$MKLROOT
```

If the configuration went without problems, continue with
```
   make PETSC_DIR=$PETSC_DIR PETSC_ARCH=arch-linux2-c-opt all
```

Following the advice at the end of the "make" process, do
```
   make PETSC_DIR=$PETSC_DIR PETSC_ARCH=arch-linux2-c-opt install
```

This should finish with
```
      *** Installing PETSc at prefix location: 
      /sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4  ***
      ====================================
      Install complete.
```

Again following the advice at the end of the install, do
```
   make PETSC_DIR=/sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4 \
   PETSC_ARCH="" check
```

This should produce the following output:
```
   Running check examples to verify correct installation
   Using PETSC_DIR=/sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4 and 
   PETSC_ARCH=
   C/C++ example src/snes/tutorials/ex19 run successfully with 1 MPI process
   C/C++ example src/snes/tutorials/ex19 run successfully with 2 MPI processes
   Fortran example src/snes/tutorials/ex5f run successfully with 1 MPI process
   Completed test examples
```

This means that PETSC was successfully installed.

Create a "module" file for this version of PETSC, containing the following
commands
```
   conflict petsc
   module load Intel/2019
   module load openmpi/4.1.0

   set path /sware/exp/packages/ubuntu20.04/x86_64/petsc
   prepend-path LD_LIBRARY_PATH $path/$version/lib

   setenv PETSC_DIR $path/$version
```
with
```
   path:     "/sware/exp/packages/ubuntu20.04/x86_64/petsc"
   version:  "3.14.4"
```

## Installation of petsc4py

The instructions are for the "petsc4py" version "3.14.1" and PETSC version
"3.14.4". If the version of "petsc4py" and/or PETSC is different, change the
commands below accordingly.

Note: "petsc4py" depends on PETSC. These two packages must have the same first
two parts of the version number (here "3.14").

Download "petsc4py" version 3.14.1 from https://pypi.org/project/petsc4py/ and
untar it into a convenient subdirectory.

In the "petsc4py-3.14.1" subdirectory, do
```
   module load petsc
   python3 setup.py build
```

This uses python 3.8.5 from the Ubuntu 20.04 system installation.

If the "build" for "petsc4py" terminates successfully, then in order to put
"petsc4py" in the same installation directory as "petsc" run
```
   python setup.py install --prefix=$PETSC_DIR
```

This installs "petsc4py" into
```
/sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4/lib/python3.8/site-packages
```

Add the following lines to the "module" file for "petsc", version 3.14.4:
```
   prepend-path PYTHONPATH $path/$version/lib/python3.8/site-packages
   prepend-path MANPATH $path/$version/docs/petsc4py
```

Unload and load "petsc" again in order to get the newly set PYTHONPATH, then
```
   python3
   from petsc4py import PETSc
```

If this works, "petsc4py" was successfully installed.

## Installation of SLEPc

The instructions are for the SLEPc version "3.14.2". If a different version is
to be installed, change the commands below accordingly.

Note: SLEPc depends on PETSC. These two packages must have the same first two
parts of the version number (here "3.14").

Download "slepc-3.14.2.tar.gz" from https://slepc.upv.es/download/ and untar it
into a convenient directory.

Follow the installation information in the "SLEPc Users Manual" (file
"slepc.pdf" in the "slepc-3.14.2/docs" subdirectory).

In the "slepc-3.14.2" subdirectory, define the environment variable
```
   export SLEPC_DIR=`pwd`
```
and do
```
   module load petsc
```
This also loads Intel/2020 and openmpi/4.1.0, and sets the environment variable 
PETSC_DIR.

Ran the following "configure" command:
```
   python2 ./configure \
   --prefix=/sware/exp/packages/ubuntu20.04/x86_64/slepc/3.14.2
```

If it completes without error, follow the suggestion at the end of "configure" 
and do

   make SLEPC_DIR=$SLEPC_DIR PETSC_DIR=$PETSC_DIR all

If it completes without error, install it following the suggestion at the end of
"make" with
```
   make SLEPC_DIR=$SLEPC_DIR PETSC_DIR=$PETSC_DIR install
```

If it completes without error, test it following the suggestion at the end of
"install" with
```
   make SLEPC_DIR=/sware/exp/packages/ubuntu20.04/x86_64/slepc/3.14.2 \
   PETSC_DIR=$PETSC_DIR PETSC_ARCH="" check
```

This should produce the following output:
```
   Running test examples to verify correct installation
   Using SLEPC_DIR=/sware/exp/packages/ubuntu20.04/x86_64/slepc/3.14.2, 
   PETSC_DIR=/sware/exp/packages/ubuntu20.04/x86_64/petsc/3.14.4 and PETSC_ARCH=
   C/C++ example src/eps/tests/test10 run successfully with 1 MPI process
   C/C++ example src/eps/tests/test10 run successfully with 2 MPI process
   Fortran example src/eps/tests/test7f run successfully with 1 MPI process
   Completed test examples
```

This means that SLEPC was successfully installed.

Create a "module" file for this version of SLEPc, containing the following
commands
```
   conflict slepc
   module load petsc/3.14.4

   set path /sware/exp/packages/ubuntu20.04/x86_64/slepc
   prepend-path LD_LIBRARY_PATH $path/$version/lib

   setenv SLEPC_DIR $path/$version
```

with
```
   path:     "/sware/exp/packages/ubuntu20.04/x86_64/slepc"
   version:  "3.14.2".
```
## Installation of slepc4py

The instructions are for the "slepc4py" version "3.14.0" and SLEPc version
"3.14.2". If the version of "slepc4py" and/or SLEPc is different, change the
commands below accordingly.

Note: "slepc4py" depends on SLEPc. These two packages must have the same first
two parts of the version number (here "3.14").

Download "slepc4py" version 3.14.0 from https://pypi.org/project/slepc4py/ and
untar it into a convenient subdirectory "swdev/slepc/slepc4py-3.14.0"

In the subdirectory "slepc4py-3.14.0" do
```
   module load slepc
   python3 setup.py build
```

This uses python 3.8.5 from the Ubuntu 20.04 system installation.

If the "build" for "slepc4py" terminates successfully, then in order to put 
"slepc4py" in the same installation directory as "slepc" run
```
   python3 setup.py install --prefix=$SLEPC_DIR
```

This installs "slepc4py" into
```
/sware/exp/packages/ubuntu20.04/x86_64/slepc/3.14.2/lib/python3.8/site-packages
```

Add the following lines to the "module" file for "slepc", version 3.14.2:
```
   prepend-path PYTHONPATH $path/$version/lib/python3.8/site-packages
   prepend-path MANPATH $path/$version/docs/slepc4py
```

Unload and load "slepc" again in order to get the newly set PYTHONPATH, then
```
   python3
   from slepc4py import SLEPc
```

If this works, then "slepc4py" was successfully installed.

## Installation of mpi4py

Follow the information of the "PETSC Installation" guide in
https://www.mcs.anl.gov/petsc/documentation/installation.html

The instructions are for the "mpi4py" version "3.0.3" using OpenMPI version
"4.1.0". If a different version is to be installed, change the commands below
accordingly.

Download "mpi4py-3.0.3.tar.gz" from https://pypi.org/project/mpi4py and untar it
into a convenient directory.

Then select the OpenMPI 4.1.0 environment with the command
```
   module load openmpi/4.1.0
```

To build "mpi4py", follow the "Installation" instructions in the "MPI for
Python" users guide (file "mpi4py.pdf" in the "mpi4py-3.0.3/docs" subdirectory),
but replacing "python" by "python3":

In the "mpi4py-3.0.3" subdirectory do
```
   python3 setup.py build
```

This uses python 3.8.5 from the Ubuntu 20.04 system installation.

If the "build" for "mpi4py" terminates successfully, then in order to install it
in the appropriate "module" directory run
```
   python3 setup.py install \
   --prefix=/sware/devel_tools/packages/ubuntu20.04/x86_64/mpi4py/3.0.3
```

This installs "mpi4py" into
```
/sware/devel_tools/packages/ubuntu20.04/x86_64/mpi4py/3.0.3/lib/python3.8/site-packages
```

Create a "module" file for this version of "mpi4py", containing the following
commands
```
   conflict mpi4py
   module load openmpi/4.1.0

   set path /sware/devel_tools/packages/ubuntu20.04/x86_64/mpi4py

   prepend-path PYTHONPATH $path/$version/lib/python3.8/site-packages
   prepend-path MANPATH $path/$version/docs
```

with
```
   path:     "/sware/devel_tools/packages/ubuntu20.04/x86_64/mpi4py"
   version:  "3.0.3"
```

Unload "openmpi/4.1.0" and load "mpi4py/3.0.3" to get the new PYTHONPATH
```
   module unload openmpi/4.1.0
   module load mpi4py
```

To test the installation, follow the instructions "Testing" in the users guide,
replacing again "python" by "python3". E.g. instead of
```
   mpiexec -n 5 python -m mpi4py.bench helloworld
```
do
```
   mpiexec -n 5 python3 -m mpi4py.bench helloworld
```

### Installation of COMSYL

Load the "comsyl" module setup with
```
   module load comsyl
```

Install the python libraries needed by COMSYL
```
    python3 -m pip install syned
    python3 -m pip install oasys-srwpy
```

In the directory
```
   /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13
```
do
```
   git clone https://github.com/oasys-kit/comsyl
```

Output:
```
   Cloning into 'comsyl'...
```
followed by several lines starting with "remote:", then "Receiving objects:" and
finally "Resolving deltas:".

In the directory
```
   /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/comsyl
```
do
```
   git checkout oasys
```
Output:
```
   Branch 'oasys' set up to track remote branch 'oasys' from 'origin'.
   Switched to a new branch 'oasys'
```
In the directory
```
   /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/comsyl
```
do
```
   python3 -m pip install \
      --prefix=/sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13 -e . \
      --no-deps --no-binary :all: --upgrade
```
Output:
```
   Obtaining file:///mnt/multipath-shares/sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/comsyl
   Installing collected packages: comsyl
     Running setup.py develop for comsyl
   Successfully installed comsyl 
```


Create a "module" file for this version of "comsyl", containing the following
commands
```
   conflict comsyl
   module load slepc/3.14.2
   module load mpi4py/3.0.3
   
   # Define the location of the Intel MKL libraries, using the MKLROOT
   # environment variable. This variable is defined by the Intel 2019 software
   # package, which in turn gets loaded by loading "slepc".

   set MKLLIB [getenv MKLROOT]/lib/intel64_lin
   
   set path /sware/exp/packages/ubuntu20.04/x86_64/comsyl/$version
   
   prepend-path PATH $path/bin
   prepend-path PYTHONPATH $path/lib/python3.8/site-packages
   
   # Setting LC_PRELOAD is necessary to make the three libraries available to
   # COMSYL. Setting LD_LIBRARY_PATH does not work for that. Not clear why.
   
   prepend-path LD_PRELOAD
   $MKLLIB/libmkl_gnu_thread.so:$MKLLIB/libmkl_core.so:/lib/gcc/x86_64-linux-gnu/9/libgomp.so
```

with
   version:  "3.0.3"