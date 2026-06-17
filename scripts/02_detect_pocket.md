# 02 — Binding pocket detection (DoGSiteScorer)

The AlphaFold 3 model of Cruzipain was submitted to **DoGSiteScorer** on the
ProteinsPlus web server (<https://proteins.plus>) with the following settings:

```
Selected chain                       : all
Binding site prediction granularity  : Properties and druggability
Analysis detail                      : Pocket(s)
```

DoGSiteScorer returned **10 candidate pockets** (P_0 … P_9). The full descriptor table
is checked in at:

```
data/pocket/DoGSiteScorer_pocket_report.txt
```

A rendering of the top pocket on the AF3 model is in:

```
figures/pocket_detection.png
```

## Top pockets

| Pocket | Volume (Å³) | Surface (Å²) | Depth (Å) | Donors | Acceptors | Hphob. cont. | **Druggability** |
|--------|-------------|--------------|-----------|--------|-----------|--------------|-------------------|
| P_0    | 1,117.6     | 1,478.7      | 30.1      | 31     | 76        | 64           | **0.808**         |
| P_1    | 1,037.5     | 1,515.1      | 19.0      | 25     | 84        | 65           | 0.792             |
| P_2    | 314.5       | 410.9        | 18.3      | 12     | 32        | 9            | 0.733             |
| P_3    | 300.4       | 513.7        | 13.0      | 11     | 22        | 13           | 0.487             |
| P_4    | 289.9       | 415.1        | 13.9      | 9      | 15        | 18           | 0.584             |

`P_0` and `P_1` both clear the conventional **0.7** druggability threshold. `P_0` was
selected as the screening site because it is the larger, deeper and more enclosed of
the two, and its residue composition matches the cruzain catalytic cleft.

## Vina search box

The center and edge length of the AutoDock Vina search box were taken from the
DoGSiteScorer P_0 envelope on the AF3 model. The exact box used at screening time is
embedded in the configuration referenced in `03_virtual_screen_L1300.md`.
