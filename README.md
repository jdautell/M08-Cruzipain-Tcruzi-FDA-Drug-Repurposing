# FDA-Approved Drug Repurposing Against *T. cruzi* Cruzipain (Chagas Disease)

> AlphaFold 3 structure prediction + DoGSiteScorer pocket detection + AutoDock Vina
> virtual screening of the **Selleck L1300 FDA-approved drug library (~1,300 compounds)**
> against **Cruzipain**, the main cysteine protease of *Trypanosoma cruzi*, followed by
> GROMACS molecular dynamics validation of the top repurposing candidate.

**Course:** Conociverso Certificate in Computational Biology & Molecular Modeling — Module 8 (Computational Drug Discovery)
**Author:** Jordan Dautelle
**Repository content:** real outputs from the project (AlphaFold 3 confidence files,
predicted PDB, DoGSiteScorer pocket report, ranked Vina docking summary, MD validation
notes).

---

## TL;DR results

| Metric                                                  | Value                         |
|---------------------------------------------------------|-------------------------------|
| Target                                                  | Cruzipain (*T. cruzi* cysteine protease) |
| Screening library                                       | Selleck **L1300** FDA-approved drugs (~1,300 compounds) |
| Compounds successfully docked                           | **1,691**                     |
| AlphaFold 3 mean pLDDT (predicted model)                | **83.8**                      |
| AlphaFold 3 best-model pTM / ipTM / ranking             | **0.64 / 0.63 / 0.66**        |
| DoGSiteScorer top pocket druggability score             | **0.808** (volume 1,117.6 Å³) |
| Best Vina docking affinity (top repurposed hit)         | **−10.0 kcal/mol**            |
| Hits with affinity ≤ −9.0 kcal/mol                      | **11**                        |
| Hits with affinity ≤ −8.0 kcal/mol                      | **117**                       |

The full ranked list of the 1,691 docked compounds and the top-10 repurposing candidates
are reported in [`results/docking_summary.md`](results/docking_summary.md). The top hit
(compound **L1300-2236**, −10.0 kcal/mol) was then advanced to a GROMACS molecular
dynamics simulation as a stability check on the predicted binding mode.

---

## Why Chagas?

Chagas disease, caused by the protozoan parasite *Trypanosoma cruzi*, affects an
estimated **6 to 7 million people worldwide** according to the WHO — overwhelmingly in
Latin America — and continues to spread along migration routes. The only two licensed
treatments, **benznidazole** and **nifurtimox**, were developed more than fifty years
ago and have serious limitations: poor efficacy in the chronic phase, long treatment
courses, and severe adverse effects (dermatitis, neuropathy, gastrointestinal toxicity)
that cause many patients to discontinue therapy.

**Cruzipain** (also called cruzain) is the dominant cysteine protease of *T. cruzi* and
is essential across the parasite's life cycle (host-cell invasion, nutrient acquisition,
immune evasion). It is one of the most thoroughly validated drug targets in trypanosomatid
biology, and inhibitors such as K11777 have shown curative activity in animal models.

Rather than designing molecules from scratch, this project asks a more pragmatic
question: **can any already-approved drug be repurposed against Cruzipain?** A positive
hit comes pre-loaded with decades of pharmacology, safety and manufacturing data,
collapsing the timeline to a clinical readout.

---

## Pipeline

```
   UniProt sequence (Cruzipain, T. cruzi)
        │
        ▼  AlphaFold 3 (public alpha-fold-server)
   5 ranked models (best: ranking 0.66, mean pLDDT 83.8)
        │
        ▼  Reference X-ray structures (PDB 1F2A, 3I06, 4DMY)
   model sanity check vs experimental cruzain crystals
        │
        ▼  ProteinsPlus / DoGSiteScorer
   binding pocket detection (druggability 0.808, volume 1,118 Å³)
        │
        ▼  UCSF ChimeraX DockPrep + OpenBabel
   receptor and ligand preparation (pdbqt)
        │
        ▼  AutoDock Vina  (Selleck L1300 FDA library)
   batch virtual screening of 1,691 compounds
        │
        ▼  rank by best-mode affinity
   top hit: L1300-2236 at −10.0 kcal/mol
        │
        ▼  GROMACS molecular dynamics (CHARMM36, TIP3P, NaCl)
   stability validation of top hit complex
        │
        ▼  TTClust 4.10.1 trajectory clustering (3 clusters / 2,227 frames)
   representative bound poses + RMSD / RMSF / Rg analysis
```

---

## Repository layout

```
M08-Cruzipain-Tcruzi-FDA-Drug-Repurposing/
├── README.md                                  this file
├── LICENSE
├── .gitignore
├── figures/
│   └── pocket_detection.png                   DoGSiteScorer top pocket on Cruzipain
├── data/
│   ├── reference/
│   │   ├── 1F2A_cruzipain.pdb                 cruzain X-ray with inhibitor (reference)
│   │   ├── 3I06_cruzipain.pdb                 cruzain X-ray (reference)
│   │   └── 4DMY_cruzipain.pdb                 cruzain X-ray (reference)
│   ├── models/
│   │   ├── Cruzipain_AlphaFold3.pdb           best AF3 model (mean pLDDT 83.8)
│   │   └── alphafold_confidence_summary.json  AF3 model_0 confidence metrics
│   └── pocket/
│       └── DoGSiteScorer_pocket_report.txt    DoGSiteScorer descriptors (10 pockets)
├── results/
│   └── docking_summary.md                     top-10 repurposed hits + stats
└── scripts/
    ├── 01_predict_structure.md                AF3 prediction workflow
    ├── 02_detect_pocket.md                    DoGSiteScorer / ProteinsPlus workflow
    ├── 03_virtual_screen_L1300.md             AutoDock Vina batch screening
    └── 04_md_validation.md                    GROMACS MD on top hit complex
```

---

## Why drug repurposing?

For neglected tropical diseases such as Chagas, repurposing is currently the dominant
strategy used by non-profit initiatives (DNDi, MMV, GHIT) for three reasons:

- **Speed.** A compound already on the market has cleared toxicology, GMP manufacturing
  and clinical-pharmacology hurdles. A new lead from de-novo discovery typically needs
  10–15 years to reach the same checkpoint.
- **Cost.** A repurposed candidate can move into a Phase II proof-of-concept study for
  one to two orders of magnitude less capital than a de-novo program.
- **Safety.** Decades of post-marketing surveillance give a much richer adverse-event
  picture than any Phase I cohort can produce.

Virtual screening of a curated FDA-approved library (Selleck L1300) against a validated
parasite target is therefore one of the cheapest, fastest ways to generate
clinical-stage candidates for a disease whose treatment options have not changed since
the 1970s.

---

## Tools used

| Stage                     | Tool                                  |
|---------------------------|---------------------------------------|
| Structure prediction      | AlphaFold 3 (Google DeepMind server)  |
| Reference structure sanity| PDB 1F2A / 3I06 / 4DMY (cruzain X-rays)|
| Pocket detection          | ProteinsPlus · DoGSiteScorer          |
| Receptor / ligand prep    | UCSF ChimeraX (DockPrep) · OpenBabel  |
| Virtual screening         | AutoDock Vina (batch over L1300)      |
| Molecular dynamics        | GROMACS (CHARMM36, TIP3P, NaCl)       |
| Trajectory clustering     | TTClust 4.10.1 (Ward linkage, backbone RMSD) |
| Visualization & analysis  | UCSF ChimeraX · PyMOL · BIOVIA Discovery Studio Visualizer |
| Cheminformatics utilities | RDKit · Open Babel · ProDy · BioPython · PLIP |

---

## References

- World Health Organization. **Chagas disease (American trypanosomiasis) — Fact sheet.**
  WHO Newsroom (updated 2024).
- Sajid, M. & McKerrow, J. H. **Cysteine proteases of parasitic organisms.**
  *Molecular and Biochemical Parasitology* **120**, 1–21 (2002).
- Selleck Chemicals. **L1300 — FDA-Approved Drug Library** (catalog L1300, ~1,300 compounds).
  Publicly listed; library was not redistributed with this repository.
- Trott, O. & Olson, A. J. **AutoDock Vina: improving the speed and accuracy of docking
  with a new scoring function, efficient optimization, and multithreading.**
  *Journal of Computational Chemistry* **31**, 455–461 (2010).
- Abramson, J. *et al.* **Accurate structure prediction of biomolecular interactions
  with AlphaFold 3.** *Nature* **630**, 493–500 (2024).

---

## License

MIT — see `LICENSE`.
