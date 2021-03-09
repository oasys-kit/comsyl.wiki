### Instruction to run COMSYL at ESRF (SLURM)  **** UNDER CONSTRUCTION -- NOT YET WORKING ****
Loggin in a SLURM machine. From slurm-access machine enter
```
srun --pty /bin/bash -l

```

### Load COMSYL dependencies

```
module load comsyl

```

### Download and install (in developer mode) your own COMSYL. Needed only one time. 
```
cd
git clone https://github.com/oasys-kit/comsyl
cd comsyl
git checkout oasys
python3 -m pip install --user -e . --no-deps --no-binary :all:
```

### Run the test job
```
cd
cd comsyl/comsyl
python3 calculateAutocorrelation.py configurations/septest_cm_new_u18_2m_1h.json
```

Good luck!




