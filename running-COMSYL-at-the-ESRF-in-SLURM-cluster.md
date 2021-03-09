### Instruction to run COMSYL at ESRF (SLURM)  **** UNDER CONSTRUCTION -- NOT YET WORKING ****
Loggin in a SLURM machine. From any ESRF machine enter
```
srun --pty /bin/bash -l

```

### Load SLEPC and dependencies

```
module load mpi4py slepc

```

### Install the other python modules needed
I installed them in my a new directory I created in my account /home/esrf/srio/site-packages. 
```
cd 
mkdir site-packages
python3 -m pip install --target=/home/esrf/srio/site-packages syned
python3 -m pip install --target=/home/esrf/srio/site-packages oasys-srwpy
```


 
### Define environment

```
export PYTHONPATH=/home/esrf/srio/site-packages/:$PYTHONPATH

export LD_PRELOAD=$MKLROOT/lib/intel64_lin/libmkl_gnu_thread.so:$MKLROOT/lib/intel64_lin/libmkl_core.so:/lib/gcc/x86_64-linux-gnu/9/libgomp.so
```

### Download and install COMSYL (in developer mode)
```
cd
git clone https://github.com/oasys-kit/comsyl
cd comsyl
git checkout oasys
python3 -m pip install --target=/home/esrf/srio/site-packages -e . --no-deps --no-binary :all:
```

Finally, run the test job
```
cd
cd comsyl/comsyl
python3 calculateAutocorrelation.py configurations/septest_cm_new_u18_2m_1h.json
```

Good luck!




