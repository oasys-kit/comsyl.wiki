

```
git clone https://github.com/s-sajid-ali/spack
cd spack
export SPACK_ROOT=$(pwd)
. $SPACK_ROOT/share/spack/setup-env.sh
spack bootstrap


git checkout add_py_comsyl
spack install py-comsyl
```



For now you can try 

```spack load --dependencies py -comsyl```

 and confirm that everything is loaded correctly by ‘module show’. It may be necessary to source the file at ```$SPACK_ROOT/share/spack/setup-env.sh``` Doing this would append they ```$MODULEPATH``` to include the location of spack generated module files. 

