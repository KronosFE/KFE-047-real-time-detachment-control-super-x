# KFE-047: Real-Time Detachment Control for a Super-X Divertor in a Compact Spherical-Tokamak Breeder: Radiated-Power-Fraction Regulation with a Radiative-Collapse Guard

- **Paper:** [10.5281/zenodo.24546856](https://doi.org/10.5281/zenodo.24546856)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> Real-time detachment control for the Super-X divertor of Hyperion, a compact negative-triangularity spherical-tokamak breeder. A compact, high-power-density breeder concentrates its entire exhaust behind a small first wall, so detachment is not an operating option but a design requirement, and holding it at full power against disturbances is a real-time control problem. From a converged edge-plasma solve (UEDGE) a three-point upstream-density scan drives the target electron temperature from 14.4 eV (attached), through 5.28 eV (marginal), to 1.05 eV (detachment onset), with the divertor-to-upstream density ratio rising to 31.0, within 15 percent of an independent one-dimensional arbiter near 27. Scaling the two-point-model onset to the design parallel heat flux near 12 GW/m2 places the deuterium-only detachment density at one to two times the Greenwald value, physically inaccessible, so impurity seeding is mandatory; coronal cooling curves make argon radiate about 13 times harder at the 100 eV edge than in the core, while core tungsten must stay below a tolerance of 0.19 MW per part-per-million, capped at 3 ppm, to protect the 4.670 MW core radiation balance. Super-X geometry cuts the attached target from 1370 to 171 MW/m2 (eight-fold) and a double null a further 1.8-fold (8.0 to 4.4 MW/m2), walking the required core argon seed fraction from 6.4 percent down a ladder to a core-tolerable 0.5 percent or less. On this demonstrated window three coupled real-time controllers hold the state: a detachment-front regulator with two-point-model feedforward, a radiated-power-fraction controller, and a radiative-collapse guard cast as a control-barrier quadratic program that renders the core-radiation safe set forward-invariant and vetoes any seeding command that would tip the plasma into a radiative collapse. Reduced-order closed-loop simulations calibrated to the frozen anchors show the front regulator holding the target at 3 eV through a plus 35 percent exhaust-power transient that reattaches the open loop, and the guard capping an over-seed command exactly at the collapse boundary. The one open item is the fully two-dimensional SOLPS-ITER confirmation, which the present UEDGE solve and the one-dimensional arbiter bracket. Design point I_p 9.66 MA, B_0 8.0 T, centrepost 16.84 T, Q 3.076, P_fus 85.04 MW. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`real-time-detachment-control-for-a-super-x-divertor-in-a-compact.pdf`](real-time-detachment-control-for-a-super-x-divertor-in-a-compact.pdf) | The paper, print-clean PDF |
| [`real-time-detachment-control-for-a-super-x-divertor-in-a-compact.html`](real-time-detachment-control-for-a-super-x-divertor-in-a-compact.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-047%20%E2%80%94%20real-time-detachment-control-for-a-super-x-divertor-in-/real-time-detachment-control-for-a-super-x-divertor-in-a-compact.html)) |
| [`KFE-047_package/`](KFE-047_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-047_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-047_LICENSE-DATA`](KFE-047_package/KFE-047_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-047_package
sh KFE-047_verify.sh       # check every file against its SHA-256 checksum
sh KFE-047_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-047_REPRODUCE.md`](KFE-047_package/KFE-047_REPRODUCE.md).
Provenance and validation: [`KFE-047_PROVENANCE.md`](KFE-047_package/KFE-047_PROVENANCE.md).
Field definitions: [`KFE-047_DATA_DICTIONARY.md`](KFE-047_package/KFE-047_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Real-Time Detachment Control for a Super-X Divertor in a Compact Spherical-Tokamak Breeder: Radiated-Power-Fraction Regulation with a Radiative-Collapse Guard*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546856

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
