```
conda remove mpich2 mpi4py
module load gcc/7.2.0 intel/mkl/64/2018/1.163 openmpi/gcc720/3.1.0
pip install --user mpi4py
EXPRFILE="gtex/GTEx_wholeBlood_Normalzed_NoPEER_lmcorrected.txt"
mpirun -n 30 tejaas/bin/tejaas --gx ${EXPRFILE} --simulate --test --method rr --null perm --simparams 0.1 0.1 1000
```