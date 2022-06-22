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




