
# EGFR Molecular Docking Protocol Validation

## Project Overview

This project investigates the recovery of native ligand binding conformations in the epidermal growth factor receptor (EGFR) using structure-based molecular docking.

The study examines how alternative ligand states generated during protein preparation influence docking scores and predicted binding conformations.

## Research Objectives

- Assess the ability of Glide XP to reproduce native ligand binding conformations.
- Investigate the influence of alternative ligand states on docking outcomes.
- Evaluate docking performance using RMSD and scoring metrics.
- Document a reproducible molecular docking workflow.

## Structural Data

- Target: Epidermal growth factor receptor (EGFR)
- PDB ID: 7U9A
- Structure source: RCSB Protein Data Bank
- Software: Schrödinger Maestro
- Docking algorithm: Glide XP
- Force field: OPLS4

[Access the original protein structure](https://www.rcsb.org/structure/7U9A)

## Methodology

### Protein Preparation

The protein-ligand complex was processed using the Protein Preparation Workflow in Schrödinger Maestro.

Preparation included bond order assignment, hydrogen replacement, missing side-chain reconstruction, missing loop reconstruction using Prime, and conversion of selenomethionine to methionine.

Heteroatom states were generated using Epik at pH 7.4 ± 2.0. Hydrogen bond assignments were optimized using PROPKA at pH 7.4.

Restrained minimization was configured using the OPLS4 force field with a maximum RMSD of 0.30 Å. Water molecules beyond 5 Å from ligands were selected for removal.

### Ligand State Generation

The co-crystallized ligand was retained during protein preparation. Four prepared ligand states were subsequently extracted for docking.

### Molecular Docking

The four ligand states were docked using Glide Extra Precision (XP).

## Preliminary Results

| Ligand state | Glide XP score | Glide Emodel | RMSD to input (Å) |
|---|---:|---:|---:|
| Structure24 | -9.453 | -74.248 | 0.209 |
| Structure25 | -9.098 | -74.685 | 0.239 |
| Structure26 | -8.946 | -61.657 | 0.373 |
| Structure27 | -5.494 | -63.457 | 0.325 |

## Preliminary Interpretation

Structure24 exhibited the most favourable Glide XP score and the lowest RMSD relative to its input coordinates.

The variation in docking scores highlights the importance of considering ligand chemical states during structure-based drug discovery.

Direct comparison with the original crystallographic ligand is required before concluding that the docking protocol successfully reproduces the experimental binding pose.

## Project Status

- Protein preparation: Completed
- Ligand state generation: Completed
- Glide XP docking: Completed
- Preliminary results extraction: Completed
- Receptor grid documentation: Pending
- Crystallographic pose comparison: Pending
- Protein-ligand interaction analysis: Pending

## Author

Simbiat O. Fatai, MSc

Computational Drug Discovery | Integrative Molecular Research
