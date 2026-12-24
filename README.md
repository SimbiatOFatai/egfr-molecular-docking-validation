# EGFR Molecular Docking Protocol Validation

**Author:** Simbiat O. Fatai, MSc Biochemistry

**Research Area:** Computational Drug Discovery | Structural Bioinformatics | Cheminformatics

## Project Overview

This project evaluates the ability of Glide XP molecular docking to reproduce the experimentally determined binding pose of the EGFR inhibitor M19 (PDB ID: 7U9A).

The workflow integrates structure-based molecular docking, Python-based data analysis, chemical identity verification and independent structural validation using RDKit.

### Key Findings

- Best-scoring ligand state: Structure24
- Glide XP docking score: -9.453
- Glide RMSD to input: 0.209 Å
- Independent crystallographic pose RMSD: 0.229 Å
- Heavy atoms compared: 23
- Reference ligand identity verified using InChIKey

## Research Objectives

- Prepare an experimentally determined EGFR protein–ligand complex.
- Evaluate four prepared ligand states using Glide XP.
- Compare docking scores and RMSD values.
- Independently calculate crystallographic pose RMSD.
- Verify ligand identity using canonical SMILES and InChIKeys.
- Develop a reproducible computational analysis workflow.

## Structural Information

| Parameter | Description |
|---|---|
| Target | Epidermal Growth Factor Receptor (EGFR) |
| Organism | Homo sapiens |
| PDB ID | 7U9A |
| Experimental method | X-ray diffraction |
| Resolution | 2.60 Å |
| Ligand ID | M19 |
| Molecular formula | C15H11ClFN3O3 |
| Heavy atom count | 23 |
| InChIKey | FFOVHTBAXFHJMK-UHFFFAOYSA-N |

## Computational Tools

| Tool | Application |
|---|---|
| Schrödinger Maestro 2024-1 | Molecular modelling |
| Protein Preparation Wizard | Protein preparation |
| Prime | Missing loop and side-chain reconstruction |
| Epik | Ligand state generation |
| PROPKA | Protonation state assessment |
| Glide XP | Molecular docking |
| OPLS4 | Protein preparation and restrained minimization |
| OPLS_2005 | Receptor grid generation| Force field |
| Python 3.14.6 | Computational analysis |
| Pandas 3.0.3 | Data processing |
| NumPy 2.4.6 | Numerical analysis |
| Matplotlib 3.11.0 | Data visualization |
| RDKit 2026.09.3 | Cheminformatics and structural validation |
| Jupyter Notebook | Reproducible analysis |

## Methodology

### 1. Protein Preparation

The EGFR crystal structure was prepared using the Schrödinger Protein Preparation Wizard.

Preparation included:

- Bond order assignment
- Hydrogen atom addition
- Zero-order bond assignment to metals
- Disulfide bond creation
- Missing side-chain reconstruction
- Missing loop reconstruction using Prime
- Conversion of selenomethionine to methionine
- Epik state generation at pH 7.4 ± 2.0
- PROPKA assessment at pH 7.4
- Hydrogen-bond network optimization
- Restrained minimization using OPLS4
- Maximum minimization RMSD of 0.30 Å
- Removal of water molecules beyond 5 Å from ligands

### 2. Ligand State Preparation

The co-crystallized ligand was retained during protein preparation. Four prepared ligand states were subsequently extracted:

- Structure24
- Structure25
- Structure26
- Structure27

These entries were evaluated individually using Glide XP.

### 3. Receptor Grid Generation

The following grid parameters were recovered from the Maestro docking export.

| Parameter | Value |
|---|---|
| Grid centre X | 52.413 Å |
| Grid centre Y | 0.485 Å |
| Grid centre Z | 22.693 Å |
| Inner grid dimensions | 10 × 10 × 10 Å |
| Outer grid dimensions | 25.188 × 25.188 × 25.188 Å |

The receptor grid was generated using the prepared EGFR
structure (PDB ID: 7U9A) with the OPLS_2005 force field.

Receptor identity was verified using the original Maestro
structure metadata, grid-generation input and execution log.
Grid coordinates and dimensions were cross-checked against
the exported docking results.

### 4. Molecular Docking

The four prepared ligand states were evaluated using Glide Extra Precision (XP) docking.

Docking results were exported from Maestro for subsequent computational analysis.

### 5. Python-Based Data Analysis

The original Maestro dataset contained five entries and 155 variables.

The prepared receptor entry was excluded, retaining four docked ligand entries and eight relevant variables.

The analytical workflow included:

- Data inspection
- Variable selection
- Ligand state filtering
- Missing value assessment
- Descriptive statistical analysis
- Docking score ranking
- RMSD comparison
- Scientific visualization

### 6. Independent Structural Validation

The crystallographic ligand and selected redocked ligand were exported in SDF format.

RDKit was used to:

- Load molecular structures
- Exclude hydrogen atoms
- Verify heavy-atom counts
- Compare canonical SMILES
- Verify molecular identity using InChIKeys
- Calculate heavy-atom pose RMSD using `rdMolAlign.CalcRMS()`

RMSD was calculated without independent spatial alignment of the ligands.

## Results

### Docking Performance

| Ligand State | Glide XP Score | Glide Emodel | Glide RMSD to Input (Å) |
|---|---:|---:|---:|
| Structure24 | -9.453 | -74.248 | 0.209 |
| Structure25 | -9.098 | -74.685 | 0.239 |
| Structure26 | -8.946 | -61.657 | 0.373 |
| Structure27 | -5.494 | -63.457 | 0.325 |

Structure24 exhibited the most favourable docking score and the lowest RMSD to input among the evaluated ligand states.

Structure25 exhibited the most negative Glide Emodel value.

### Docking Score Comparison

![Docking score comparison](figures/docking_score_comparison.png)

### RMSD Comparison

![RMSD comparison](figures/rmsd_comparison.png)

### Docking Score versus RMSD

![Docking score versus RMSD](figures/docking_score_vs_rmsd.png)

### Crystallographic Ligand

![Crystallographic ligand](figures/7u9a_crystal_ligand.png)

### Redocked Ligand

![Redocked Structure24](figures/7u9a_redocked_structure24.png)

### Structural Overlay

![Structural overlay](figures/7u9a_ligand_overlay.png)

Direct structural overlay of the crystallographic ligand and Glide XP-redocked Structure24 without independent ligand alignment.

## Independent Validation Results

| Parameter | Result |
|---|---|
| Selected ligand state | Structure24 |
| Heavy atoms compared | 23 |
| Canonical SMILES match | True |
| Reference M19 InChIKey match | True |
| Glide RMSD to input | 0.209 Å |
| RDKit crystallographic pose RMSD | 0.229 Å |
| Independent spatial alignment | Not performed |

## Scientific Interpretation

The independently calculated heavy-atom pose RMSD of 0.229 Å indicates close agreement between the exported experimental reference and predicted ligand binding poses.

Chemical identity verification confirmed that both exported ligand structures matched the reference InChIKey for M19.

Structure24 demonstrated the most favourable docking score and lowest RMSD to input, while Structure25 exhibited the most negative Glide Emodel value.

These findings support successful binding-pose recovery for the selected ligand under the tested docking conditions.

Glide RMSD to input and independently calculated crystallographic pose RMSD represent distinct measurements and should not be interpreted interchangeably.

## Repository Structure

```text
egfr-molecular-docking-validation/
├── README.md
├── requirements.txt
├── data/
├── structures/
├── figures/
└── notebooks/
    └── docking_results_analysis.ipynb
```

## Reproducing the Python Analysis

Python version used: 3.14.6

Download or clone this repository and install the required Python libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook from the repository root:

```bash
jupyter notebook
```

Open:

`notebooks/docking_results_analysis.ipynb`

Restart the kernel and execute all cells sequentially.

The notebook is designed to use relative project paths to access datasets, molecular structures and figures.

Reproducing the original molecular docking experiment requires licensed Schrödinger software and the corresponding protein preparation, receptor grid and docking configurations.

## Limitations

- Validation was performed using a single protein–ligand system.
- Independent crystallographic pose RMSD was calculated only for Structure24.
- The four ligand states are not independent experimental replicates.
- Successful pose recovery does not establish accurate binding affinity prediction.
- Virtual screening performance was not evaluated.
- Experimental biological activity was not investigated in this project.
- The repository primarily supports reproduction of the post-docking computational analysis.

## References and Resources

- [RCSB Protein Data Bank — 7U9A](https://www.rcsb.org/structure/7U9A)
- [RCSB Chemical Component — M19](https://www.rcsb.org/ligand/M19)
- [Original structural research publication](https://doi.org/10.1021/acs.jmedchem.2c01041)
- [RDKit Documentation](https://www.rdkit.org/docs/)
- [Schrödinger](https://www.schrodinger.com/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)

## Author

**Simbiat O. Fatai**

MSc Biochemistry

Research interests: Computational Drug Discovery, Molecular Modelling, Structural Bioinformatics and Molecular Mechanisms of Disease.

[GitHub Profile](https://github.com/SimbiatOFatai)
