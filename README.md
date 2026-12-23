\# EGFR Molecular Docking Protocol Validation



Author: Simbiat O. Fatai

Research Area: Computational Drug Discovery | Structural Bioinformatics | Biochemistry



\## Project Overview



This project investigates the ability of a molecular docking protocol to reproduce an experimentally determined ligand binding pose within the epidermal growth factor receptor (EGFR).



The workflow integrates structure-based molecular docking, Python-based data analysis, chemical identity verification and independent structural validation using RDKit.



\## Research Objectives



\- Prepare an experimentally determined EGFR protein–ligand complex.

\- Evaluate four prepared ligand states using Glide XP.

\- Compare docking scores and RMSD values.

\- Independently calculate crystallographic pose RMSD.

\- Verify ligand identity using canonical SMILES and InChIKeys.

\- Develop a reproducible computational analysis workflow.



\## Structural Information



| Parameter | Description |

|---|---|

| Target | Epidermal Growth Factor Receptor (EGFR) |

| PDB ID | 7U9A |

| Ligand ID | M19 |

| Molecular formula | C15H11ClFN3O3 |

| Heavy atom count | 23 |

| InChIKey | FFOVHTBAXFHJMK-UHFFFAOYSA-N |



\## Computational Tools



| Tool | Application |

|---|---|

| Schrödinger Maestro 2024-1 | Molecular modelling |

| Protein Preparation Wizard | Protein preparation |

| Glide XP | Molecular docking |

| OPLS4 | Force field |

| Python 3.14.6 | Computational analysis |

| Pandas 3.0.3 | Data processing |

| NumPy 2.4.6 | Numerical analysis |

| Matplotlib 3.11.0 | Data visualization |

| RDKit 2026.09.3 | Cheminformatics and structural validation |

| Jupyter Notebook | Reproducible analysis |



\## Methodology



\### 1. Protein Preparation



The EGFR crystal structure was prepared using the Schrödinger Protein Preparation Wizard.



Preparation included:



\- Bond order assignment

\- Hydrogen atom addition

\- Missing side-chain and loop reconstruction using Prime

\- Protonation state assessment

\- Epik state generation at pH 7.4 ± 2.0

\- PROPKA assessment at pH 7.4

\- Hydrogen-bond network optimization

\- Restrained minimization using OPLS4

\- Maximum minimization RMSD of 0.30 Å

\- Removal of water molecules beyond 5 Å from ligands



\### 2. Molecular Docking



Four prepared ligand states were evaluated using Glide Extra Precision (XP) docking.



Docking results were exported from Maestro for subsequent computational analysis.



\### 3. Python-Based Data Analysis



The exported docking dataset was processed using Pandas.



The workflow included:



\- Data inspection

\- Relevant feature selection

\- Ligand state filtering

\- Missing value assessment

\- Docking score comparison

\- RMSD comparison

\- Scientific visualization



\### 4. Independent Structural Validation



The crystallographic ligand and the selected redocked ligand were exported in SDF format.



RDKit was used to:



\- Load molecular structures

\- Exclude hydrogen atoms

\- Compare canonical SMILES

\- Verify molecular identity using InChIKeys

\- Calculate heavy-atom pose RMSD using CalcRMS



RMSD was calculated without independent spatial alignment of the ligands.



\## Results



\### Docking Performance



| Ligand State | Docking Score | Glide RMSD to Input (Å) |

|---|---:|---:|

| Structure24 | -9.453 | 0.209 |

| Structure25 | -9.098 | 0.239 |

| Structure26 | -8.946 | 0.373 |

| Structure27 | -5.494 | 0.325 |



Structure24 exhibited the most favourable docking score and the lowest RMSD to input among the evaluated ligand states.



\### Docking Score Comparison



!\[Docking score comparison](figures/docking\_score\_comparison.png)



\### RMSD Comparison



!\[RMSD comparison](figures/rmsd\_comparison.png)



\### Docking Score versus RMSD



!\[Docking score versus RMSD](figures/docking\_score\_vs\_rmsd.png)



\### Crystallographic Ligand



!\[Crystallographic ligand](figures/7u9a\_crystal\_ligand.webp)



\### Redocked Ligand



!\[Redocked ligand](figures/7u9a\_redocked\_structure24.webp)



\### Structural Overlay



!\[Ligand overlay](figures/7u9a\_ligand\_overlay.webp)



\## Independent Validation Results



| Parameter | Result |

|---|---|

| Selected ligand state | Structure24 |

| Heavy atoms compared | 23 |

| Canonical SMILES match | True |

| Reference M19 InChIKey match | True |

| Glide RMSD to input | 0.209 Å |

| RDKit crystallographic pose RMSD | 0.229 Å |

| Independent spatial alignment | No |



\## Scientific Interpretation



The independently calculated heavy-atom pose RMSD of 0.229 Å indicates close agreement between the experimental and predicted ligand binding poses.



Chemical identity verification confirmed that both exported ligand structures matched the reference InChIKey for M19.



These findings support the ability of the selected docking protocol to reproduce the experimental ligand binding pose for this particular EGFR protein–ligand system.



Glide RMSD to input and independently calculated crystallographic pose RMSD represent distinct measurements and should not be interpreted interchangeably.



\## Repository Structure



```text

EGFR-Docking-Validation/

├── README.md

├── requirements.txt

├── data/

├── structures/

├── figures/

└── notebooks/

\\\&#x20;   └── docking\\\\\\\_results\\\\\\\_analysis.ipynb

```



\## Reproducing the Python Analysis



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



```text

notebooks/docking\\\\\\\_results\\\\\\\_analysis.ipynb

```



Restart the kernel and execute all cells sequentially.



The notebook uses portable file paths to access the datasets, molecular structures and figures.



Reproducing the original molecular docking experiment requires licensed Schrödinger software and the corresponding protein preparation, receptor grid and docking configurations.



\## Limitations



\- Validation was performed using a single protein–ligand system.

\- Independent crystallographic pose RMSD was calculated for the selected ligand state.

\- Successful pose recovery does not establish accurate binding affinity prediction.

\- Virtual screening performance was not evaluated.

\- Experimental biological activity was not investigated.

\- The repository primarily supports reproduction of the post-docking computational analysis.





\## References and Resources



\- RCSB Protein Data Bank: https://www.rcsb.org/structure/7U9A

\- M19 chemical component: https://www.rcsb.org/ligand/M19

\- RDKit documentation: https://www.rdkit.org/docs/

\- Schrödinger: https://www.schrodinger.com/

\- Pandas documentation: https://pandas.pydata.org/docs/



\## Author



Simbiat O. Fatai



MSc Biochemistry



Research interests: Computational Drug Discovery, Molecular Modelling, Structural Bioinformatics and Molecular Mechanisms of Disease.



GitHub: https://github.com/SimbiatOFatai

