# *In Silico* Analysis of Gain-of-Function vs. Loss-of-Function Missense Variants in Human *LHCGR* (`P22888`)

## Overview
A computational comparison of 20 disease-causing missense mutations in the human Lutropin-choriogonadotropic hormone receptor (**LHCGR**, UniProt: `P22888`):
* **10 Gain-of-Function variants** associated with **Familial Male Precocious Puberty (FMPP)**
* **10 Loss-of-Function variants** associated with **Luteinizing Hormone Resistance (LHR) / Leydig Cell Hypoplasia (LCH)**

## Tools Used
* **UniProt (`P22888`):** Variant curation and topological domain annotation (`Extracellular`, `Transmembrane`, `Cytoplasmic`)
* **AlphaFold DB (`AF-P22888-F1`):** Predicted 3D monomeric protein structure (`.pdb`, Chain `A`)
* **UCSF ChimeraX:** 3D structural mapping and visualization of mutated residues
* **DUET (`mCSM` + `SDM`):** Predicted thermodynamic stability changes (ΔΔG, kcal/mol)
* **PolyPhen-2 (v2.2.3):** Sequence and structure-based functional damage prediction (`pph2_prob`)
* **Python (Google Colab):** Data analysis, statistical testing (`scipy`), and visualization (`pandas`, `matplotlib`, `seaborn`)

## Key Findings

### 1. Structural Domain Clustering (Statistically Significant)
* **Gain-of-Function (FMPP):** 8 Transmembrane, 2 Cytoplasmic, 0 Extracellular
* **Loss-of-Function (LHR):** 5 Transmembrane, 0 Cytoplasmic, 5 Extracellular
* **Chi-Square Test:** χ² = 7.69, df = 2, p = 0.0214 (p < 0.05)
  

Activating (`Gain`) mutations cluster within the transmembrane helices and cytoplasmic loops (the receptor's conformational switch), whereas all 5 extracellular variants are inactivating (`Loss`), with the other 5 Loss variants in the transmembrane region.

### 2. Predicted Stability Change (DUET ΔΔG)
* **Gain:** Mean = `-0.6523 kcal/mol` (Median = `-0.7175`, SD = `0.59`)
* **Loss:** Mean = `-0.8202 kcal/mol` (Median = `-0.9125`, SD = `0.84`)
* **Mann-Whitney U Test:** `p = 0.6232` (not statistically significant)
### 3. Functional Damage Prediction (PolyPhen-2)
* **19/20 variants** (95%) predicted **Probably Damaging** (`pph2_prob`: 0.977–1.000)
* **1/20 variant** (`V144F`, Loss) predicted **Possibly Damaging** (`pph2_prob`: 0.656)
* **0 Benign** — confirming that both Gain (FMPP) and Loss (LHR) clinical variants are strongly deleterious at the sequence and structural level.

Both groups are predominantly destabilizing on average, with Loss variants showing a wider spread (down to `-2.054 kcal/mol`). Overall, **domain location** differentiates Gain from Loss mutations far more strongly than predicted folding stability alone.

## Visualizations
![3D Structure of LHCGR Mutations](lhcgr_structure.png)
*(Red: Gain-of-Function / FMPP mutations; Blue: Loss-of-Function / LHR mutations)*

![Domain Comparison](domain_comparison.png)
![Stability Comparison](stability_comparison.png)
