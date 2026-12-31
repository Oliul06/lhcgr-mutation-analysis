# In Silico Analysis of Gain-of-Function vs. Loss-of-Function Missense Variants in Human LHCGR (`P22888`)

## About this project
LHCGR is the receptor for luteinizing hormone (LH) and hCG. Some mutations in it over-activate the receptor, and others break it. I wanted to see whether these two kinds of mutations sit in different parts of the protein, and whether they differ in how much they destabilize its structure.

I compared 20 disease-causing missense mutations in the human Lutropin-choriogonadotropic hormone receptor (**LHCGR**, UniProt: `P22888`):
* **10 Gain-of-Function variants**, associated with **Familial Male Precocious Puberty (FMPP)**
* **10 Loss-of-Function variants**, associated with **Luteinizing Hormone Resistance (LHR) / Leydig Cell Hypoplasia (LCH)**

A follow-up project is here: [`lhcgr-org43553-docking`](https://github.com/Oliul06/lhcgr-org43553-docking).

## What I used
* **UniProt (`P22888`):** Variant curation and domain annotation (`Extracellular`, `Transmembrane`, `Cytoplasmic`)
* **AlphaFold DB (`AF-P22888-F1`):** Predicted 3D protein structure (`.pdb`, Chain `A`)
* **UCSF ChimeraX:** 3D mapping and visualization of the mutated residues
* **DUET (`mCSM` + `SDM`):** Predicted change in folding stability (ΔΔG, kcal/mol). Negative values mean destabilizing and positive values mean stabilizing.
* **PolyPhen-2 (v2.2.3):** Prediction of how damaging each mutation is (`pph2_prob`)
* **Python (Google Colab):** Statistical tests (`scipy`) and plots (`pandas`, `matplotlib`, `seaborn`)

## What I did and found

1. **Domain location:**
   I curated the 20 variants from UniProt and recorded which domain each one falls in.
   * **Gain-of-Function:** 8 Transmembrane, 2 Cytoplasmic, 0 Extracellular
   * **Loss-of-Function:** 5 Transmembrane, 0 Cytoplasmic, 5 Extracellular

   A chi-square test gave **χ² = 7.69, df = 2, p = 0.0214**, so domain and mutation type appear to be linked. Gain mutations clustered in the transmembrane helices and cytoplasmic loops (the receptor's conformational switch). All 5 extracellular variants were Loss-of-Function, and the other 5 Loss variants were in the transmembrane region.

2. **Predicted stability change (DUET ΔΔG):**
   I ran DUET on the AlphaFold model to estimate how much each substitution changes folding stability.
   * **Gain:** mean `-0.6523 kcal/mol` (median `-0.7175`, SD `0.59`)
   * **Loss:** mean `-0.8202 kcal/mol` (median `-0.9125`, SD `0.84`)

   Most variants in both groups were predicted to be destabilizing (16 of 20). Loss variants showed a wider spread, down to `-2.054 kcal/mol`. A Mann-Whitney U test gave **p = 0.6232**, so I found no significant difference in stability between the groups.

3. **Predicted functional damage (PolyPhen-2):**
   * **19/20 variants** (95%) were predicted **Probably Damaging** (`pph2_prob`: 0.977–1.000)
   * **1/20 variant** (`V144F`, Loss) was predicted **Possibly Damaging** (`pph2_prob`: 0.656)
   * **0 variants** were predicted Benign

   This is consistent with all 20 being disease-causing, though PolyPhen-2 predicts damage and does not confirm it.

## Summary
In this set of 20 variants, **domain location** separated Gain from Loss mutations, while predicted folding stability did not.

## Limitations
* The 20 variants were hand-picked (10 and 10), so the results cannot show how common each type is among patients.
* The sample is small, and some expected counts in the chi-square table are below 5, so the p-value is approximate.
* DUET and PolyPhen-2 are computational predictions. DUET was built mostly on soluble proteins, so it may be less reliable for a membrane receptor like LHCGR.
* The structure is an AlphaFold prediction, not an experimentally solved one.
* With 10 variants per group, the stability comparison has low power, so "no significant difference" does not prove the groups are the same.
* No experimental validation was done.

## Visualizations
![3D Structure of LHCGR Mutations](lhcgr_structure.png)
*(Red: Gain-of-Function / FMPP mutations; Blue: Loss-of-Function / LHR mutations)*

![Domain Comparison](domain_comparison.png)
![Stability Comparison](stability_comparison.png)

## Files
- `lhcgr_analysis.ipynb` : Python notebook with the statistics and plots
- `lhcgr_mutations0.csv.xlsx`: curated variant table with DUET and PolyPhen-2 results
- `lhcgr_structure.png`, `domain_comparison.png`, `stability_comparison.png`: figures shown above
