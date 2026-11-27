# Carbon-Monoxide-Mediated Cascading Surface Atom Ejection from the Au(111)-Herringbone Reconstruction

Machine-learned interatomic potential (MLIP) training data and potential file in support of "Carbon-Monoxide-Mediated Cascading Surface Atom Ejection from the Au(111)-Herringbone Reconstruction", L.Kavalsky and M. Mavrikakis, *ACS Catal.* (2026) (in press)

The repository is organized as follows:

1. `training.xyz`: `xyz` file containing 5,288 structures and labels used for MLIP training

| System | # of configurations | System | # of configurations | System | # of configurations |
|---|---|---|---|---|---|
| Bulk Au | 24 | Au Pyramid | 69 | trimer + 3 vacancies | 33 |
| Au(111) | 53 | Au13/Au16 | 32 | tetramer + 4 vacancies | 28 |
| Au(211) | 37 | Au16/Au13 | 40 | Au(100) hexagonal overlayer | 25 |
| Au(874) | 71 | Au13/Au9 | 47 | Au(100) adsorbate row | 31 |
| Au(511) | 47 | Au9/Au13 | 40 | Au(111)+CO* | 644 |
| Au(332) | 47 | Au9/Au7 | 55 | Au(111)+CO* + CO(g) | 1372 |
| Au(311) | 54 | Au7/Au9 | 45 | Au(211)+CO* | 1852 |
| Au(310) | 58 | monomer + 1 vacancy | 46 | CO(g) | 413 |
| Au(331) | 61 | dimer + 2 vacancies | 64 | | |

2. `allegro_au_co.pth`: `Allegro` (v0.2.0) MLIP `pth` potential file
