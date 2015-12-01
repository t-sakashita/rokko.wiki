## バッチスクリプトの例

```
#!/bin/sh

SOLVER=eigen_exa:penta
DIM=30000

#QSUB -queue L4cpu
#QSUB -node 4
#QSUB -mpi 8
#QSUB -omp 12
#QSUB -place pack
#QSUB -over false
#PBS -l walltime=0:05:00
#PBS -N sparse_heisenberg_${SOLVER}_${METHOD}_ladder${LEN_LATTICE}

cd ${PBS_O_WORKDIR}
. /etc/profile.d/modules.sh
module load intel/15.0.3.187 mpt/2.12
mpijob /work/k0221/k022100/build/rokko/benchmark/use_rokko/dense_frank_mpi/frank_mpi ${SOLVER} > frank_mpi_${SOLVER}.log 2>&1
```
