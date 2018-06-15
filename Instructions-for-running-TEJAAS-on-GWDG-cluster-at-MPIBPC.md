## Example 1: GWDG Cluster at MPIBPC

1. (Optional) Uninstall mpi4py if you already have it installed
```
source activate {envname}
pip uninstall mpi4py
conda remove mpi4py
```
2. Load the modules
```
module load intel/compiler/64/2017/17.0.2
module load intel/mkl/64/2017/2.174
module load openmpi/intel/64/1.10.7
```
3. Change to your python environment and install mpi4py (so that it will now link to openmpi and mkl)
```
source activate {envname}
conda install mpi4py
```
4. Compile the `C` libraries.
```
cd lib
make clean
make -f Makefile.gwdg
cd ..
```
5. Update file path of TEJAAS executable in job submission file located in `devtools/test.jobsub`
6. Submit job
```
cd devtools
bsub < test.jobsub
```
7. (Optional) If you are using interactive node, you can submit the job directly using
```
EXPRFILE="/scratch/sbanerj/trans-eQTL/data/GTEx_wholeBlood_Normalzed_NoPEER_lmcorrected.txt"
mpirun -n 8 bin/tejaas --gx ${EXPRFILE} --simulate --test --method rr --null maf
```