# Software environment

All MLIP and DFT calculations and all agent runs used one container image (Python 3.12, PyTorch 2.8 with CUDA 12.8)
on NVIDIA H100 GPUs. `packages.txt` lists every Python package in the image with its version. The main ones:

| Package | Version |
|---|---|
| ase | 3.29.0 |
| pymatgen | 2025.10.7 |
| icet | 3.2 |
| mace-torch (MACE-MH-1) | 0.3.15 |
| fairchem-core (UMA uma-s-1p2) | 2.19.0 |
| matcalc | 0.4.5 |
| gpaw | 26.7.0 |
| scikit-learn | 1.9.0 |
| pydantic-ai | 2.30.0 |
| torch | 2.8.0 |
