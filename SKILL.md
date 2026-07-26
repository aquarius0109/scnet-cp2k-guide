---
name: scnet-cp2k-guide
description: >
  CP2K on SCNet HPC clusters — environment setup, basis/potential naming,
  SLURM/PBS templates, version-specific syntax (9.1/2024.1/2025.1),
  BAND/NEB module usage, and common pitfalls.
tags: [cp2k, scnet, hpc, dft, basis-set, pseudopotential]
version: 1.0.0
created: 2026-07-26
---

# CP2K on SCNet HPC Clusters

> Complete guide for running CP2K calculations on SCNet supercomputing platforms.

---

## A. Cluster Availability Matrix

| Cluster | CP2K Version | Status | Notes |
|---------|-------------|--------|-------|
| Cluster 1 (Kunshan) | 9.1 gcc-930 | ❌ Broken | GLIBCXX version mismatch |
| **Cluster 2 (Xi'an)** | **9.1 imp2018** | **✅ Verified** | Intel MPI, DCU required |
| Cluster 3 (Shandong) | 9.1 gcc-930 | Untested | — |
| **Cluster 6 (Wuhan)** | **2024.1/2025.1** | **✅ Verified** | Self-compiled, PBS scheduler |

---

## B. Environment Setup

### Cluster 2 (Xi'an)

```bash
export LD_LIBRARY_PATH=/public/software/compiler/intel-compiler/2021.3.0/compiler/lib/intel64_lin:${LD_LIBRARY_PATH}
export CP2K_DATA_DIR=/public/software/apps/cp2k/cp2k9.1-imp2018/cp2k-9.1/data

CP2K=/public/software/apps/cp2k/cp2k9.1-imp2018/cp2k-9.1/exe/local/cp2k.psmp
```

### Cluster 6 (Wuhan)

```bash
# Self-compiled 2025.1 (recommended)
CP2K=~/cp2k_build_gcc/cp2k-2025.1/exe/local/cp2k.psmp

# Or system 2024.1
module load cp2k/2024.1-gcc-930
```

---

## C. Basis Set and Potential Naming

### ⚠️ Element-Specific Basis Names (CP2K 9.1 MOLOPT-GTH)

| Element | Correct Basis Set | Notes |
|---------|-------------------|-------|
| Sr | `DZVP-MOLOPT-SR-GTH` | With -SR-GTH suffix |
| Mg | `DZVP-MOLOPT-SR-GTH` | With -SR-GTH suffix |
| K | `DZVP-MOLOPT-SR-GTH` | With -SR-GTH suffix |
| P | `DZVP-MOLOPT-GTH` | **Without** -SR |
| O | `DZVP-MOLOPT-GTH` | **Without** -SR |
| H | `DZVP-MOLOPT-GTH` | Light elements don't need SR |

**All elements use**: `GTH-PBE` potential

**Verify available names**:
```bash
grep ' Sr \| Mg \| K \| P \| O ' /path/to/BASIS_MOLOPT | grep -v '#'
```

---

## D. SLURM Templates

### Cluster 2 (Xi'an, SLURM + DCU)

```bash
#!/bin/bash
#SBATCH --job-name=CP2K_SCF
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=32
#SBATCH --gres=dcu:4
#SBATCH --time=04:00:00
#SBATCH --partition=xahdnormal

export I_MPI_PMI=0
export LD_LIBRARY_PATH=/public/software/compiler/intel-compiler/2021.3.0/compiler/lib/intel64_lin:${LD_LIBRARY_PATH}
export CP2K_DATA_DIR=/public/software/apps/cp2k/cp2k9.1-imp2018/cp2k-9.1/data

CP2K=/public/software/apps/cp2k/cp2k9.1-imp2018/cp2k-9.1/exe/local/cp2k.psmp

cd /work/home/<user>/your_job/

mpirun -np 32 ${CP2K} -i INPUT.inp -o OUTPUT.out
```

**Key**: `export I_MPI_PMI=0` is required to avoid srun/mpirun conflicts.

### Cluster 6 (Wuhan, PBS)

```bash
#!/bin/bash
#PBS -N CP2K_SCF
#PBS -q whhcnormal
#PBS -l nodes=1:ppn=30
#PBS -l walltime=12:00:00

cd $PBS_O_WORKDIR

MPIRUN=/public/software/mpi/openmpi/openmpi-4.1.5/bin/mpirun
CP2K=~/cp2k_build_gcc/cp2k-2025.1/exe/local/cp2k.psmp

$MPIRUN -np 30 ${CP2K} -i INPUT.inp -o OUTPUT.out
```

**Submit**: `qsub job.pbs` (NOT `sbatch`)

---

## E. Version-Specific Syntax Differences

### CP2K 9.1 vs 2024.1 vs 2025.1

| Feature | 9.1 / 2024.1 | 2025.1 |
|---------|--------------|--------|
| `&XC_FUNCTIONAL PBE` | ✅ Single-line | ❌ Must use `&PBE` nested |
| `&SCF_GUESS ATOMIC` | ✅ Valid | ❌ Removed |
| `&REPLICA &COORD` inline | ✅ Valid | ❌ Use `COORD_FILE_NAME` |
| `NPROC_REP` | Per-replica processes | **Per-process replicas** |
| `BAND_TYPE IT-NEB` | ✅ | ✅ |

### 2025.1 XC Functional (Correct Syntax)

```fortran
&XC
  &XC_FUNCTIONAL
    &PBE
    &END PBE
  &END XC_FUNCTIONAL
&END XC
```

### 2025.1 BAND/NEB (Correct Syntax)

```fortran
&MOTION
  &BAND
    NPROC_REP 10        ! = total MPI processes / NUMBER_OF_REPLICA
    BAND_TYPE IT-NEB
    NUMBER_OF_REPLICA 3
    K_SPRING 0.15
    &REPLICA
      COORD_FILE_NAME replica_0.xyz
    &END REPLICA
    &REPLICA
      COORD_FILE_NAME replica_1.xyz
    &END REPLICA
    &REPLICA
      COORD_FILE_NAME replica_2.xyz
    &END REPLICA
    &OPTIMIZE_BAND
      OPT_TYPE DIIS
    &END OPTIMIZE_BAND
    &CONVERGENCE_CONTROL
      MAX_FORCE 0.001
    &END CONVERGENCE_CONTROL
  &END BAND
&END MOTION
```

**⚠️ NPROC_REP pitfall**: In 2025.1, `NPROC_REP=1` with 30 MPI processes creates 30 replicas (not 1). Set `NPROC_REP = total_processes / number_of_replicas`.

---

## F. Slab System Configuration

### PERIODIC and POISSON_SOLVER

For slab systems (XY periodic, Z vacuum):

```fortran
&CELL
  PERIODIC XY              ! NOT NONE (that's for 0D clusters)
&END CELL

&POISSON
  PERIODIC XY              ! Must match CELL
  POISSON_SOLVER MT        ! MT supports 2D slab
&END POISSON
```

**Common error**: Using `PERIODIC NONE` + `POISSON_SOLVER MULTIPOLE` triggers `CPASSERT failed` because MULTIPOLE only works for 0D systems.

---

## G. SCF Convergence Tips

### For Metallic Slab Systems

```fortran
&SCF
  MAX_SCF 500
  EPS_SCF 1.0E-5
  &OT
    PRECONDITIONER FULL_KINETIC
    MINIMIZER CG
  &END OT
  &MIXING
    METHOD BROYDEN_MIXING
    ALPHA 0.2
    BETA 1.5
    NBUFFER 8
  &END MIXING
  &SMEARING
    METHOD FERMI_DIRAC
    ELECTRONIC_TEMPERATURE 300
  &END SMEARING
&END SCF
```

### IGNORE_CONVERGENCE_FAILURE

For NEB exploration (don't need precise convergence):

```fortran
&SCF
  IGNORE_CONVERGENCE_FAILURE
  ...
&END SCF
```

---

## H. Common Errors & Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `unknown subsection SCF_GUESS` | CP2K 9.1 removed this | Remove `&SCF_GUESS` section |
| `basis set not found` | Wrong element name | Check element-specific basis names |
| `CPASSERT failed` (POISSON) | Wrong PERIODIC/PSOLVER combo | Use `PERIODIC XY` + `PSOLVER MT` for slab |
| `srun: unknown option` | SLURM + OpenMPI conflict | Use `mpirun` with full path |
| `NPROC_REP` creates too many replicas | 2025.1 semantic change | Set `NPROC_REP = total_mpi / num_replicas` |
| `A floating point expected` | 2025.1 inline coords removed | Use `COORD_FILE_NAME` external XYZ |
| `libiomp5.so not found` | Missing Intel runtime | Add Intel compiler lib to LD_LIBRARY_PATH |

---

## I. Verification Checklist

Before CP2K submission:

- [ ] LD_LIBRARY_PATH includes Intel compiler libs
- [ ] CP2K_DATA_DIR points to data directory
- [ ] Basis set names match element (SR vs non-SR)
- [ ] PERIODIC matches POISSON_SOLVER (XY + MT for slab)
- [ ] For 2025.1: XC_FUNCTIONAL uses nested syntax
- [ ] For 2025.1: COORD_FILE_NAME for BAND replicas
- [ ] For 2025.1: NPROC_REP = total_mpi / num_replicas
- [ ] CD to /work/home/<user>/ (not /home/)
- [ ] For Cluster 2: `--gres=dcu:4` in SLURM script
- [ ] For Cluster 6: Use `qsub` (PBS, not SLURM)

---

## License

Apache License 2.0
