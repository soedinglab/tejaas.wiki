The following instructions assume that you have a working version of Tejaas installed in your `$HOME` directory. See [Installation instructions](https://github.com/soedinglab/tejaas/wiki/Installation)

We will create a small pipeline for running Tejaas genome-wide, parallelizing chunks of the genome on different slurm jobs. For that, we will need the following:

1. Create a file and define the path to your important files, i.e genotype, expression and gencode files.
```
GENOFILE="/path/to/data/CHR1.vcf.gz"
EXPRFILE="/path/to/data/expression.txt"
GENEINFO=/path/to/data/gencode.v26.annotation.gtf.gz
```

2. Here we assume you have one vcf.gz file per chromosome. If you have one big VCF, omit this. Create a file with number of SNPs per chromosome like this. You only need to do this once.
```
for i in {1..22}; do
    echo $i `zcat /path/to/data/CHR${i}.vcf.gz |grep -v "#" |wc -l` >> ntot_per_chromosome.txt;
done
```
We will use it later to calculate the chunks on which we will run Tejaas.

3. We will define how many SNPs we want to run on each job. We will use 40000 since it takes about 15-20 minutes if we ran it on 8 cores for 450 samples. 
For each chromosome, find out how many jobs we will need. We will use CHRM=1 for now, we can then put this inside a `for` loop

```
CHRM=1
NMAX=40000
NTOT_CHRM=$( sed "${CHRM}q;d" ${CHRM_NTOT_FILE} | awk '{print $2}' )
NJOBS=$(echo $(( NTOT/NMAX )))
```

4. Iterate through all the jobs and define the range of SNPs to read from the file
```
jobprefix="tejaas_chrm${CHRM}"
for (( i=0; i <= ${NJOBS}; i++ )); do
        index=`echo ${i} | awk '{printf "%03d", $1}'`
        jobname="${jobprefix}_${index}"

        startsnp=$(( nmax * i + 1 ))
        endsnp=$(( nmax * (i + 1) ))
        if [ $endsnp -gt $ntot ]; then
            endsnp=${ntot}
        fi
        INCLUDE_SNPS="${startsnp}:${endsnp}"
        OUTPREFIX="${outdir}/chunk${index}"
```

5. 

```
RUN_PATH=/path/to/tejaas/bin/tejaas
TJMETHOD=jpa-rr
NULLMODL=perm
INDEX=`echo ${SLURM_ARRAY_TASK_ID} | awk '{printf "%03d", $1}'`
OUTPRFIX=/path/to/data/chr${CHROM}/chunk${INDEX}
SNPTHRES=0.00000005
GENTHRES=0.01
SBETA=0.1

mpirun -n 8 ${RUN_PATH} --vcf          ${GENOFILE} \
                        --gx           ${EXPRFILE} \
                        --gtf          ${GENEINFO} \
                        --chrom        ${CHROM}    \
                        --method       ${TJMETHOD} \
                        --null         ${NULLMODL} \
                        --outprefix    ${OUTPREFIX} \
                        --include-SNPs ${INCLUDE_SNPS} \
                        --prior-sigma  ${SBETA} \
                        --gxcorr       ${EXPRFILE_CORR} \
                        --knn 30 \
                        --cismask
