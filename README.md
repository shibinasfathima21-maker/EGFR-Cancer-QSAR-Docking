# EGFR Cancer QSAR and Molecular Docking Study

In silico screening of EGFR inhibitors for anticancer drug discovery using QSAR, molecular docking, ADMET and HOMO-LUMO analysis.

## Methods
- Dataset: 757 EGFR inhibitors from ChEMBL (CHEMBL203), IC50 values converted to pIC50
- Descriptors: RDKit - MW, LogP, HBD, HBA, Rotatable Bonds, TPSA, Lipinski filter
- QSAR: Morgan Fingerprints (1024 bits) + descriptors, Random Forest Regressor
- Docking: AutoDock Vina, EGFR protein PDB 1M17, pocket center from co-crystallized ligand AQ4
- ADMET: QED drug-likeness score
- Electronic properties: GFN2-xTB HOMO-LUMO analysis

## Key Results
- Active inhibitors showed lower TPSA (79.02) than inactive (99.82)
- 520 of 757 compounds passed Lipinski's rule
- QSAR model: R2 = 0.709, RMSE = 0.712
- Best docking: CHEMBL134371, -9.221 kcal/mol, pIC50 9.43
- Balanced lead: CHEMBL420624, pIC50 10.00, docking -8.347 kcal/mol, QED 0.708
- HOMO-LUMO gap: CHEMBL420624 = 2.076 eV, CHEMBL134371 = 1.274 eV

## Figures

### TPSA: Active vs Inactive
![TPSA](TPSA_active_vs_inactive.png)

### QSAR Model Performance
![QSAR](QSAR_predicted_vs_actual.png)

### Top 10 EGFR Inhibitors
![Top10](Top10_EGFR_inhibitors%20%281%29.png)

## Tools
Python, RDKit, scikit-learn, AutoDock Vina, Open Babel, GFN2-xTB, Google Colab

## Author
Fathima shibinas 
MSc Chemistry - Computational and Analytical Chemistry
Gaussian & ADF | NBO, NPA & EDA-NOCV | CADD, Docking, RDKit, Python
