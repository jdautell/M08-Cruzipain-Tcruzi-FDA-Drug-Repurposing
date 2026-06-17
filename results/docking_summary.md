# Docking summary — Selleck L1300 vs. Cruzipain

This file summarizes the AutoDock Vina batch screening of the
**Selleck L1300 FDA-approved drug library** against the AlphaFold 3 model of
*Trypanosoma cruzi* Cruzipain, in **DoGSiteScorer pocket P_0**
(druggability score 0.808, volume 1,117.6 Å³).

## Headline numbers

| Metric                                            | Value         |
|---------------------------------------------------|---------------|
| Compounds successfully docked                     | **1,691**     |
| Best Vina affinity observed                       | **−10.0 kcal/mol** |
| Hits with affinity ≤ −9.5 kcal/mol                | 4             |
| Hits with affinity ≤ −9.0 kcal/mol                | 11            |
| Hits with affinity ≤ −8.0 kcal/mol                | 117           |
| Hits with affinity ≤ −7.0 kcal/mol                | 512           |

## Top 10 repurposing candidates

Each compound was docked with `exhaustiveness = 8`, `num_modes = 10`,
`energy_range = 3`. Compound IDs follow the per-ligand numbering of the L1300 SDF
processing pipeline; mapping back to vendor names requires the Selleck L1300 catalog.

| Rank | Compound ID  | Best-mode Vina affinity (kcal/mol) |
|-----:|--------------|------------------------------------|
| 1    | L1300-2236   | **−10.0**                          |
| 2    | L1300-1571   | −9.5                               |
| 3    | L1300-2285   | −9.5                               |
| 4    | L1300-2288   | −9.5                               |
| 5    | L1300-1562   | −9.4                               |
| 6    | L1300-128    | −9.3                               |
| 7    | L1300-1709   | −9.3                               |
| 8    | L1300-198    | −9.2                               |
| 9    | L1300-1589   | −9.1                               |
| 10   | L1300-2447   | −9.0                               |

## Selected candidate for MD validation

**L1300-2236** was carried forward to a GROMACS molecular dynamics simulation
(see `scripts/04_md_validation.md`) as the single best-scoring repurposing candidate
against Cruzipain pocket P_0. Its full Vina pose set has 10 docked modes
spanning −10.0 to ~−7 kcal/mol, with the top mode clearly separated from the
rest of the ensemble.

## Notes on reproducibility

- The full 1,691-row results table (compound ID, best-mode affinity) was generated
  by the post-processing shell script described in `scripts/03_virtual_screen_L1300.md`
  (one Vina log file per ligand → `awk` extract of mode 1 affinity → CSV).
- The Selleck L1300 SDF and the per-ligand PDBQT files are licensed material and are
  **not** redistributed here; the screening can be reproduced from the published
  L1300 catalog and the receptor checked in under `data/models/`.
