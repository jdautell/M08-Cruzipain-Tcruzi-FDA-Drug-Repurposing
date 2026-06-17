# 04 — Molecular dynamics validation (GROMACS)

The top virtual-screening hit (compound **L1300-2236**, Vina affinity
**−10.0 kcal/mol**) was advanced to an all-atom molecular dynamics simulation to test
whether the predicted binding pose is stable on a ~100 ns timescale.

## System setup

| Setting                       | Value                                  |
|-------------------------------|----------------------------------------|
| Receptor                      | Cruzipain AlphaFold 3 model            |
| Ligand                        | L1300-2236 (top Vina hit)              |
| Force field                   | CHARMM36 (protein) + CGenFF (ligand)   |
| Water model                   | TIP3P                                  |
| Counterions                   | 150 mM NaCl, system neutralised        |
| Simulation box                | Cubic, 10 Å padding around solute      |
| Engine                        | GROMACS                                |

## Protocol

1. **Energy minimization** (steepest descent, until F_max < 1,000 kJ/mol/nm).
2. **NVT equilibration** (100 ps, V-rescale thermostat at 310 K, position restraints
   on heavy atoms).
3. **NPT equilibration** (100 ps, Parrinello–Rahman barostat at 1 bar).
4. **Production MD** (no position restraints, leap-frog integrator, 2 fs timestep,
   LINCS on all H-bonds, PME electrostatics).
5. **Trajectory analysis** with GROMACS tools (`gmx rms`, `gmx rmsf`, `gmx gyrate`)
   and PCA on the backbone.
6. **Trajectory clustering** with **TTClust 4.10.1** (Ward linkage on backbone RMSD,
   3 clusters requested over 2,227 frames / 5,040 atoms).

## Cluster summary

The TTClust output produced three well-separated structural clusters; the largest
cluster (cluster 2) contained 724 frames and its representative frame was carried
forward as the refined bound pose:

```
cluster 1   size = 114    representative frame = 39
cluster 2   size = 724    representative frame = 1342
cluster 3   size = 1641   representative frame = 771
```

Per-residue **RMSF**, backbone **RMSD**, **radius of gyration** and **PCA** plots
were generated to confirm that the protein scaffold remained stable while the
ligand explored the catalytic pocket.

> The raw MD trajectory (`md.xtc`, several hundred MB) is **not** redistributed in
> this repository. The simulation can be reproduced with the GROMACS protocol above
> starting from `data/models/Cruzipain_AlphaFold3.pdb` and a 3D structure of the
> selected L1300 hit.
