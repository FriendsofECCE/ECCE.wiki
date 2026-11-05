# Work plan

*Last updated: 2026-11-05 21:05 CET.* What is being worked on now and the order of what comes next. Hand checks waiting to be done: [To test](To-test). The [issue tracker](https://github.com/FriendsofECCE/ECCE/issues) has the details of each item. There are no dates; the order is the order of work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14)) receives bug fixes only. **9.4.x** gets bug fixes until 16 November 2026. Everything else is 9.x work on `main`.

## In progress

| Item | Issues | Release |
|---|---|---|
| Packing in solids and the pw.x importer backported, with the viewer cell fix (#723); tests and teaching set pass; test package next | [#859](https://github.com/FriendsofECCE/ECCE/issues/859), [#447](https://github.com/FriendsofECCE/ECCE/issues/447) | 9.4.11 |
| `results.h5` written for every finished calculation and read by the orbital views | [#690](https://github.com/FriendsofECCE/ECCE/issues/690) | 9.6.0 |

## Ready, not released

| Item | Issues | Branch |
|---|---|---|
| Protonation Sites recipe; Nonet; side panel width; workflow auto-run and play buttons; Density Map layout; Packing in solids; pw.x import | [#851](https://github.com/FriendsofECCE/ECCE/issues/851), [#853](https://github.com/FriendsofECCE/ECCE/issues/853), [#843](https://github.com/FriendsofECCE/ECCE/issues/843), [#736](https://github.com/FriendsofECCE/ECCE/issues/736), [#852](https://github.com/FriendsofECCE/ECCE/issues/852), [#859](https://github.com/FriendsofECCE/ECCE/issues/859), [#447](https://github.com/FriendsofECCE/ECCE/issues/447) | release/9.5.2 (on hold) |
| ORCA RI choice; 1 M standard state and log K; `ecce-rerun --last-geometry`; QE crystals and import; ORCA g shells in the orbital views; CREST cluster growth in the Progress box | [#834](https://github.com/FriendsofECCE/ECCE/issues/834), [#835](https://github.com/FriendsofECCE/ECCE/issues/835), [#837](https://github.com/FriendsofECCE/ECCE/issues/837), [#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#861](https://github.com/FriendsofECCE/ECCE/issues/861), [#862](https://github.com/FriendsofECCE/ECCE/issues/862) | main (9.6.0) |

## Next, in order

| # | Item | Issues | Release |
|---|---|---|---|
| 1 | Automatic screenshots: Energy Calculator, Assign Charges, measurements, MO Diagram size, trajectory marker | [#860](https://github.com/FriendsofECCE/ECCE/issues/860) | 9.6.0 |
| 2 | Open bugs by severity: Terminate leaving a program running, Organizer freezes in Rank/Checks, crash after an ssh timeout | [#855](https://github.com/FriendsofECCE/ECCE/issues/855), [#793](https://github.com/FriendsofECCE/ECCE/issues/793), [#780](https://github.com/FriendsofECCE/ECCE/issues/780), [#712](https://github.com/FriendsofECCE/ECCE/issues/712) | 9.6.0 |
| 3 | Finished but never merged: Structure Library by chemistry, native G16 dialogs, Na+/water example | [#405](https://github.com/FriendsofECCE/ECCE/issues/405), [#411](https://github.com/FriendsofECCE/ECCE/issues/411), [#341](https://github.com/FriendsofECCE/ECCE/issues/341) | 9.6.0 |
| 4 | Workflow examples: CREST solvation shell and protonation sites (needs compute) | [#841](https://github.com/FriendsofECCE/ECCE/issues/841) | examples |
| 5 | Dipole Moment: optional bond dipoles | [#849](https://github.com/FriendsofECCE/ECCE/issues/849) | 9.6.0 |
| 6 | Builder: Add from SMILES; Replace group | [#833](https://github.com/FriendsofECCE/ECCE/issues/833) | 9.6.0 |
| 7 | Command line: ensemble picks, lowest-G minimum per species, benchmark tables | [#836](https://github.com/FriendsofECCE/ECCE/issues/836) | 9.6.0 |
| 8 | CREST ensemble table by coordination pattern | [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.6.0 |
| 9 | Deformation density and Fukui functions | [#801](https://github.com/FriendsofECCE/ECCE/issues/801), [#802](https://github.com/FriendsofECCE/ECCE/issues/802) | 9.6.0 |
| 10 | A Servers button on the toolbar | [#795](https://github.com/FriendsofECCE/ECCE/issues/795) | 9.6.0 |

## 9.6, by area (order within an area not settled)

| Area | Items | Issues |
|---|---|---|
| Periodic codes | DOS/PDOS with Fermi level and gap; CP2K cell optimisation, MD, k-points; CP2K HFX memory; QE bands and phonons | [#704](https://github.com/FriendsofECCE/ECCE/issues/704), [#412](https://github.com/FriendsofECCE/ECCE/issues/412), [#739](https://github.com/FriendsofECCE/ECCE/issues/739), [#153](https://github.com/FriendsofECCE/ECCE/issues/153) |
| Molecular dynamics | RDFs, RMSD/RMSF, hydrogen bonds; umbrella sampling with WHAM; MD chains through Slurm dependencies | [#483](https://github.com/FriendsofECCE/ECCE/issues/483), [#822](https://github.com/FriendsofECCE/ECCE/issues/822), [#762](https://github.com/FriendsofECCE/ECCE/issues/762), [#740](https://github.com/FriendsofECCE/ECCE/issues/740), [#737](https://github.com/FriendsofECCE/ECCE/issues/737) |
| Quantum chemistry | Rigid scans; ORCA relativistic Hamiltonians and EPR; MOPAC COSMO; IRC orbitals and playback | [#818](https://github.com/FriendsofECCE/ECCE/issues/818), [#820](https://github.com/FriendsofECCE/ECCE/issues/820), [#821](https://github.com/FriendsofECCE/ECCE/issues/821), [#751](https://github.com/FriendsofECCE/ECCE/issues/751), [#757](https://github.com/FriendsofECCE/ECCE/issues/757) |
| Structure search and ML | CREST QCG with a working xtb; ML potential: vibrations, MD, structure search; docking with AutoDock Vina | [#758](https://github.com/FriendsofECCE/ECCE/issues/758), [#728](https://github.com/FriendsofECCE/ECCE/issues/728), [#455](https://github.com/FriendsofECCE/ECCE/issues/455) |
| Analysis views | Density Profile in electrons per Å; intermolecular-interaction examples | [#749](https://github.com/FriendsofECCE/ECCE/issues/749), [#724](https://github.com/FriendsofECCE/ECCE/issues/724) |
| Documentation | Feature tour as PDF and wiki page at each release | [#760](https://github.com/FriendsofECCE/ECCE/issues/760) |
| Windows | Slow uninstall | [#815](https://github.com/FriendsofECCE/ECCE/issues/815) |

## Longer term

| Area | Items | Issues |
|---|---|---|
| Workflows | Templates per field (redox potentials, battery voltages), then an editor for the boxes; orbitals and Hessians carried between steps | [#341](https://github.com/FriendsofECCE/ECCE/issues/341), [#181](https://github.com/FriendsofECCE/ECCE/issues/181), [#763](https://github.com/FriendsofECCE/ECCE/issues/763), [#690](https://github.com/FriendsofECCE/ECCE/issues/690) |
| Results file | Converters for MOPAC, CP2K, QE, GROMACS, NWChem; ECCE-QM writes it itself | [#690](https://github.com/FriendsofECCE/ECCE/issues/690) |
| Periodic | QE NEB; layer builder; CIF, structures from databases, powder XRD | [#182](https://github.com/FriendsofECCE/ECCE/issues/182), [#357](https://github.com/FriendsofECCE/ECCE/issues/357), [#358](https://github.com/FriendsofECCE/ECCE/issues/358), [#586](https://github.com/FriendsofECCE/ECCE/issues/586), [#587](https://github.com/FriendsofECCE/ECCE/issues/587) |
| Bonding analysis | Fragment calculations in the parent basis, overlap populations, OPDOS | [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171) |
| ECCE-QM | D3(BJ), range-separated hybrids, CIS/TD-DFT; analytic Hessian for DFT, open shell, solvent | [#453](https://github.com/FriendsofECCE/ECCE/issues/453), [#563](https://github.com/FriendsofECCE/ECCE/issues/563), [#454](https://github.com/FriendsofECCE/ECCE/issues/454), [#394](https://github.com/FriendsofECCE/ECCE/issues/394) |
| Jobs | Duplicate with Final Orbitals for more codes; one job monitor per machine; ssh keys in Register Machines | [#407](https://github.com/FriendsofECCE/ECCE/issues/407), [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#245](https://github.com/FriendsofECCE/ECCE/issues/245) |
| Deployment | Windows/macOS clients against a central server on two machines; site configuration from the server; local broker with a remote data server | [#761](https://github.com/FriendsofECCE/ECCE/issues/761), [#192](https://github.com/FriendsofECCE/ECCE/issues/192), [#246](https://github.com/FriendsofECCE/ECCE/issues/246) |
| Look and help | Look; help screenshots; bond visibility; reference manual PDF | [#210](https://github.com/FriendsofECCE/ECCE/issues/210), [#219](https://github.com/FriendsofECCE/ECCE/issues/219), [#12](https://github.com/FriendsofECCE/ECCE/issues/12), [#227](https://github.com/FriendsofECCE/ECCE/issues/227) |
| Maintenance | TLS follow-ups; ssh transport checklist; NWChem basis names; basis library in server mode; removing the vendored SGI Open Inventor | [#236](https://github.com/FriendsofECCE/ECCE/issues/236), [#204](https://github.com/FriendsofECCE/ECCE/issues/204), [#118](https://github.com/FriendsofECCE/ECCE/issues/118), [#119](https://github.com/FriendsofECCE/ECCE/issues/119), [#166](https://github.com/FriendsofECCE/ECCE/issues/166) |

## Under consideration

| Item | Issues |
|---|---|
| Results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) | [#249](https://github.com/FriendsofECCE/ECCE/issues/249) |
| Jobs submitted and followed by the ECCE server, including centres with two-factor authentication | [#208](https://github.com/FriendsofECCE/ECCE/issues/208) |
| A standalone MO diagram tool | |

Please claim an issue before starting; see [Working alongside others](https://github.com/FriendsofECCE/ECCE/blob/main/CONTRIBUTING.md#working-alongside-others).
