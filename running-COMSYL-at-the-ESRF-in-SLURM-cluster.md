### Instruction to run COMSYL at ESRF (SLURM)  **** UNDER CONSTRUCTION -- NOT YET WORKING ****
Loggin to SLURM:

```
ssh -X slurm-nice-devel
```


### Load COMSYL dependencies

```
module load comsyl

```

### Download your own COMSYL. Needed only one time. 
```
cd
git clone https://github.com/oasys-kit/comsyl
cd comsyl
git checkout oasys
```


### Not required: define your COMSYL version

```
python3 -m pip install --user -e . --no-deps --no-binary :all:
```

### iNot needed: Run the test job
```
cd
cd comsyl/comsyl
python3 calculateAutocorrelation.py configurations/septest_cm_new_u18_2m_1h.json
```


## Send a batch

```
cd
cd comsyl/comsyl
cp /sware/packages/ubuntu20.04/comsyl/slurm_submit .
./slurm_submit
```



Good luck!




