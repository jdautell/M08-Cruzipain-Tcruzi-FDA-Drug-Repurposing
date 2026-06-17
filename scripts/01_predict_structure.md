# 01 — Cruzipain structure prediction (AlphaFold 3)

The Cruzipain mature-enzyme sequence (catalytic domain of *T. cruzi* cruzain, UniProt
**P25779**) was submitted to the public **AlphaFold 3** web server
(<https://alphafoldserver.com>). AF3 returned the standard set of five ranked models
plus per-model confidence files.

## Inputs

- FASTA sequence of mature Cruzipain (catalytic + C-terminal extension).
- Cofactors: none requested (the active-site cysteine is left unprotonated and
  unmodified for downstream DockPrep).

## Outputs delivered by AlphaFold 3

- `fold_cruzipain1_model_{0..4}.cif` — five ranked AF3 models in mmCIF.
- `fold_cruzipain1_summary_confidences_{0..4}.json` — per-model summary metrics
  (`ptm`, `iptm`, `ranking_score`, `fraction_disordered`).
- `fold_cruzipain1_full_data_{0..4}.json` — per-residue pLDDT and full PAE matrices.
- `msas/`, `templates/` — MSA and template inputs used by the server.

The best-ranked model (`model_0`, `ranking_score = 0.66`) was converted to PDB and is
checked in at:

```
data/models/Cruzipain_AlphaFold3.pdb
```

Its confidence summary is at:

```
data/models/alphafold_confidence_summary.json
```

## Confidence metrics on the chosen model

| Metric                         | Value |
|--------------------------------|-------|
| `ranking_score`                | 0.66  |
| `ptm`                          | 0.64  |
| `iptm`                         | 0.63  |
| `fraction_disordered`          | 0.06  |
| `has_clash`                    | 0.00  |
| `num_recycles`                 | 10    |
| Mean per-residue pLDDT (Cα)    | 83.8  |

The pLDDT is high through the catalytic core and dips only at the flexible C-terminal
extension, which is consistent with the experimental cruzain crystal structures used
as a sanity check (PDB **1F2A**, **3I06**, **4DMY**, all in `data/reference/`).

## Sanity-check vs. experimental references

The AF3 model was superposed in UCSF ChimeraX (`matchmaker` command) against the three
reference cruzain X-ray structures to verify that the predicted catalytic fold matches
the expected papain-like cysteine-protease topology before moving to pocket detection
and docking:

```
open data/models/Cruzipain_AlphaFold3.pdb
open data/reference/1F2A_cruzipain.pdb
open data/reference/3I06_cruzipain.pdb
open data/reference/4DMY_cruzipain.pdb
matchmaker #1 to #2-4
```
