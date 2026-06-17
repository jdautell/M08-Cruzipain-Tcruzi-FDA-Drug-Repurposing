# 03 — Batch virtual screening (AutoDock Vina × Selleck L1300)

## Library

The screening set is the **Selleck Chemicals L1300 — FDA-Approved Drug Library**
(approximately 1,300 unique compounds, distributed as a single SDF). The library is
licensed by Selleck and is **not redistributed** with this repository; researchers can
request access from the vendor.

After preparing the SDF (3D embedding, protonation at pH 7.4, partial-charge assignment)
the screening pipeline successfully produced AutoDock Vina output for **1,691 ligand
records** (the SDF contains stereoisomers and salt forms that expand the unique
compound count).

## Receptor preparation

```bash
# UCSF ChimeraX
open data/models/Cruzipain_AlphaFold3.pdb
dockprep
save Cruzipain_receptor.pdb format pdb

# AutoDockTools / Open Babel
obabel Cruzipain_receptor.pdb -O Cruzipain_receptor.pdbqt -xr
```

## Ligand preparation

The L1300 SDF was split into per-ligand 3D mol files, protonated and converted to PDBQT
with Open Babel:

```bash
# split → per-ligand files (one mol per file)
obabel L1300.sdf -O ligand.sdf --split

# 3D embed + protonate + charge each ligand
for f in ligand*.sdf; do
    obabel "$f" -O "${f%.sdf}.pdbqt" --gen3d -p 7.4 --partialcharge gasteiger
done
```

The conda environment used at screening time bundles the standard cheminformatics /
docking stack (channels: `conda-forge`, `bioconda`; key packages: `autodock-vina`,
`rdkit`, `openbabel`, `pymol-open-source`, `nglview`, `prody`, `biopython`, `plip`).

## Vina configuration

The Vina box was centered on DoGSiteScorer pocket **P_0** (volume 1,117.6 Å³). A
representative `vina.conf` looked like:

```
receptor      = Cruzipain_receptor.pdbqt
ligand        = ligandN.pdbqt
out           = ligandN_out.pdbqt
log           = logN.txt

# box covering pocket P_0
exhaustiveness = 8
num_modes      = 10
energy_range   = 3
```

## Batch run

Each ligand was docked independently into pocket P_0 and the best-mode affinity
extracted with a small shell script:

```bash
output="vina_results.csv"
echo "Compound,Vina_Affinity_kcal_per_mol" > "$output"

for file in log*.txt; do
    [ -e "$file" ] || continue
    cpd=$(echo "$file" | grep -o -E '[0-9]+' | head -1)
    best=$(awk '$1=="1" {print $2; exit}' "$file")
    [ -z "$best" ] && best="NA"
    echo "$cpd,$best" >> "$output"
done
```

Total compounds successfully docked: **1,691**.

## Headline numbers

| Affinity threshold (kcal/mol) | Count of compounds |
|-------------------------------|--------------------|
| ≤ −10.0                       | 1                  |
| ≤ −9.0                        | 11                 |
| ≤ −8.0                        | 117                |
| ≤ −7.0                        | 512                |

The full ranked list (top 10) and the curated best repurposing candidate are in
[`results/docking_summary.md`](../results/docking_summary.md).
