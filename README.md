# MLIAP Benchmarking

## Setup
### Frameworks:
- N2P2
- DeePMD
- MACE
- UPET

## MD Engines:
- LAMMPS
- OpenMM

### Additional:
- FlashMD

## Variables:
- System size
- Simulation length
- Traning set size

## KPI's
- Accuracy w.r.t. DFT (E & F)
- Training time
- Inference time

## Installation
#### UPET
```
micromamba create -n upet
micromamba activate upet
```
```
pip install upet
```
```
# for example with nompi
conda install -c metatensor -c conda-forge "lammps-metatomic=*=*nompi*"

# or with openmpi
conda install -c metatensor -c conda-forge "lammps-metatomic=*=*openmpi*"
```
