### Login in the correct machine
Be sure you login to a hpc3 or hib3 machine. Enter in oar:
```
oarsub -I -l nodes=1/cpu=1/core=8,walltime=10:00:00 -p "host like 'hib3-%'"
source /scisoft/XRayOptics/COMSYLD/define_environment.py

```

### Run from the existing installation

```
mkdir tmp
cd tmp
mkdir calculations
source 

```

### Install a local copy
If you want to install COMSYL locally in your account (recommended for running new systems) you can copy and run the following script:
```
cd ~
mkdir COMSYLD # I use "D" for development
cd COMSYLD
cp /scisoft/XRayOptics/COMSYLD/install_comsyl_using_virtual_environment.sh .
./install_comsyl_using_virtual_environment.sh
```


 
### Define environment

```
export PETSC_ARCH=deb8arch-linux2-c-openmpi
export PETSC_DIR=$HOME/COMSYLD/petsc
export SLEPC_DIR=$HOME/COMSYLD/slepc
source $HOME/COMSYLD/comsyl1env/bin/activate
```

### Try a short test
```
cd $HOME/COMSYLD/comsyl/comsyl

mkdir calculations
python $HOME/COMSYLD/comsyl/comsyl/calculateAutocorrelation.py $HOME/COMSYLD/comsyl/comsyl/configurations/septest_cm_new_u18_2m_1h.json
```

A number of configurations (input files) are in the directory: 
```
$HOME/COMSYLD/comsyl/comsyl/configurations/
```
The results of the calculations (npy,npz files) can be found at: 
```
/scisoft/users/glass/Documents/sources/Orange-SRW/comsyl/calculations/
```

These files can be converted to h5 files for better use with OASYS.
The h5 files obtained from the conversion of the np files are at:
```
/scisoft/data/srio/COMSYL/CALCULATIONS
```

and the h5 files containing the modes up to 95% of total intensity are at:
```
/scisoft/data/srio/COMSYL/CALCULATIONS95
```



