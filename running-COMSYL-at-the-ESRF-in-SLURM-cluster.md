### Instruction to run COMSYL at ESRF (SLURM)  

Loggin to SLURM:

```
ssh -X slurm-nice-devel
```


### Load COMSYL dependencies

```
module load comsyl
```

### Create a directory and populate with the minimum files 
```
cd
mkdir mycomsyl
cd mycomsyl
mkdir calculations
mkdir configurations
cp /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/comsyl/comsyl/configurations/septest_cm_new_u18_2m_1h_lightsource.json configurations
cp /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/comsyl/comsyl/configurations/id18_ebs_u18_2500mm.json configurations
cp /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/comsyl/comsyl/calculateAutocorrelation.py .
cp /sware/exp/packages/ubuntu20.04/x86_64/comsyl/1.0.13/slurm_submit.sh .
```


### Run the test job (not needed)
```
python3 calculateAutocorrelation.py configurations/septest_cm_new_u18_2m_1h_lightsource.json
```
(Note that this example uses a syned lightsoure to define the lattice and undulator.)

### Send a batch

```
./slurm_submit.sh configurations/id18_ebs_u18_2500mm.json
``` 

Check the status: 

```
squeue -u yourusername
```


Note that you should modify `slurm_submit.sh` to adapt the job dimension, and create new json files with your inputs in the `configuration` directory. 

Good luck!

### Create Oasys environment with comsyl

If one wants to analyze and use the comsyl files in Oasys, one should construct and install by hand an Oasys version that access comsyl. For that, we can create a virtual environment on top of the python used in comsyl: 
```
module load comsyl
python3 -m venv comsyl2env .
. ./comsyl2env/bin/activate 
```
Then reinstall comsyl dependencies:
```
python3 -m pip install numpy
python3 -m pip install scipy matplotlib pillow h5py
#python3 -m pip install wheel
python3 -m pip install srxraylib syned wofry
```
now oasys and some dependencies
 
```
python -m pip install https://silx.gitlab-pages.esrf.fr/bob/xraylib/xraylib-4.1.2-cp38-cp38-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip install oasys1

```

launch ```python -m oasys.canvas```, ignore the update of syned, and install the add-ons SYNED and WOFRY (do not install ShadowOui nor SRW, as we did not install their dependencies). 


Install manually SRW:
```
#python -m pip install https://silx.gitlab-pages.esrf.fr/bob/oasys1-srwpy/oasys_srwpy-1.0.5-cp38-cp38-manylinux_2_17_x86_64.manylinux2014_x86_64.whl

python -m pip install wofrysrw --no-deps
python -m pip install oasys1-srw --no-deps
python -m pip install scikit-image




```



