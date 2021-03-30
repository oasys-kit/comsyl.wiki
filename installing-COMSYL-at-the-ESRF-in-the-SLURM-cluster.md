
### Install PETSc
To be written...

### Install SLEPc
To be written...

### Install COMSYL
Load the "comsyl" module setup with
```
   module load comsyl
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