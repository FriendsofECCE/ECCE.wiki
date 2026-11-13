# Work plan

*Last updated: 2026-11-13 20:31 CET.* What is being worked on now and the order of what comes next. Hand checks waiting to be done: [To test](To-test). The [issue tracker](https://github.com/FriendsofECCE/ECCE/issues) has the details of each item. There are no dates; the order is the order of work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14)) receives bug fixes only. **9.4.x** (latest [v9.4.15](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.15), 2026-11-13; 9.5.x latest [v9.5.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.5.2), 2026-11-13) is the long-term-support line for teaching: it gets bug fixes until summer 2027. Everything else goes to **9.5.x**, released from `main`.

## In progress

| Item | Issues | Release |
|---|---|---|
| ECCE as one program, stage 1: in-process message bus, Organizer, Builder and Calculation Editor in one process (behind a switch at first) | [#983](https://github.com/FriendsofECCE/ECCE/issues/983) | 9.5.x |
| Geometry Step Plots only without a Geometry Trace; Make Workflow selects the moved calculation | [#1008](https://github.com/FriendsofECCE/ECCE/issues/1008), [#1010](https://github.com/FriendsofECCE/ECCE/issues/1010) | 9.5.3 |
| Builder: loading a PDB flashes the window black. Found: the first frame after the import is drawn black, and every frame had a transparent background; the transparency fix and a test are on a branch, the black frame's source is still to be found | [#999](https://github.com/FriendsofECCE/ECCE/issues/999) | 9.5.3 |
| MACE stage 2 done on branches (2A Set up, Vibration; 2B ECCE's own optimiser, cell relaxation and MD in place of ASE; 2C site screening with a Sites table), not merged | [#728](https://github.com/FriendsofECCE/ECCE/issues/728) | 9.5.x |
| Teaching-lab run-through in ECCE (Gaussian 16 scan, QST3, IRC, thermochemistry, Raman); umbrella sampling itself is in 9.5.2 | [#762](https://github.com/FriendsofECCE/ECCE/issues/762), [#564](https://github.com/FriendsofECCE/ECCE/issues/564) | 9.5.x (course mid-February 2027) |
| ECCE-QM analytic Hessian: closed-shell DFT with IR intensities, open shell (UHF, UKS), DFT transition-state searches, CPCM solvent and D3 done on branches | [#394](https://github.com/FriendsofECCE/ECCE/issues/394) | 9.5.x |
| Orbitals of the selected scan step for Gaussian 16: done on its branch (per-point orbitals for scans; IRC still to do) | [#549](https://github.com/FriendsofECCE/ECCE/issues/549) | 9.5.x |
| MO diagram of a complex from its fragment calculations (research-style look, separate from the Builder's teaching diagram) | [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#162](https://github.com/FriendsofECCE/ECCE/issues/162) | 9.5.x |
| H₂ potential curve and chirality examples: H₂ part done; chirality waits for the chiroptical spectra | [#858](https://github.com/FriendsofECCE/ECCE/issues/858) | 9.5.x |
| QSAR next stage: PCA and PLS compared with scikit-learn in the tests | [#961](https://github.com/FriendsofECCE/ECCE/issues/961) | 9.5.x |
| Diffraction research parts (patterns that look like measurements, publication output) | [#985](https://github.com/FriendsofECCE/ECCE/issues/985) | 9.5.x |

## Ready, not released

| Item | Issues | Release |
|---|---|---|
| Windows: local sessions use the broker built into ECCE (as in 9.4.15) | [#990](https://github.com/FriendsofECCE/ECCE/issues/990) | 9.5.3 |
| Bug-fix backports for 9.4: Gaussian 16 orbitals for cc-pVXZ, Gaussian 16 IRC and traces, hydrogen bonds, Builder selection and zoom, table clicks, MO panel, Terminate, job folders, units, Nonet, the Tail freeze on Windows | [#921](https://github.com/FriendsofECCE/ECCE/issues/921), [#946](https://github.com/FriendsofECCE/ECCE/issues/946), [#947](https://github.com/FriendsofECCE/ECCE/issues/947), [#978](https://github.com/FriendsofECCE/ECCE/issues/978), [#982](https://github.com/FriendsofECCE/ECCE/issues/982), [#975](https://github.com/FriendsofECCE/ECCE/issues/975), [#977](https://github.com/FriendsofECCE/ECCE/issues/977), [#925](https://github.com/FriendsofECCE/ECCE/issues/925), [#882](https://github.com/FriendsofECCE/ECCE/issues/882), [#843](https://github.com/FriendsofECCE/ECCE/issues/843), [#855](https://github.com/FriendsofECCE/ECCE/issues/855), [#924](https://github.com/FriendsofECCE/ECCE/issues/924), [#998](https://github.com/FriendsofECCE/ECCE/issues/998), [#853](https://github.com/FriendsofECCE/ECCE/issues/853), [#1006](https://github.com/FriendsofECCE/ECCE/issues/1006) | 9.4.16 (CI running) |

## Next, in order

| # | Item | Issues | Release |
|---|---|---|---|
| 1 | ECCE as one program on Linux, macOS and Windows: Organizer, Builder and Calculation Editor in one process first, then tabs (the default, separate windows as a choice), the other tools, one menu bar and taskbar icon; local sessions on every system use the built-in broker, Mosquitto only for servers | [#983](https://github.com/FriendsofECCE/ECCE/issues/983), [#1007](https://github.com/FriendsofECCE/ECCE/issues/1007) | 9.5.x (after 9.5.2 and 9.4.16) |
| 2 | Properties list: Geometry Step Plots only when there is no Geometry Trace | [#1008](https://github.com/FriendsofECCE/ECCE/issues/1008) | 9.5.3 |
| 3 | Diffraction: Debye scattering pattern of a molecule or non-periodic structure (ordered vs disordered matter) | [#1009](https://github.com/FriendsofECCE/ECCE/issues/1009) | 9.5.3 |
| 4 | Fragment-orbital diagram window: mock-ups from a real calculation in the agreed style, then the window; Reaction overview text (design question) | [#930](https://github.com/FriendsofECCE/ECCE/issues/930), [#899](https://github.com/FriendsofECCE/ECCE/issues/899) | 9.5.3 |
| 5 | Viewer: a better-looking Wireframe (mock-ups first) | [#1005](https://github.com/FriendsofECCE/ECCE/issues/1005) | 9.5.3 |
| 6 | Command line: put a file on a registered machine and run a command there | [#1002](https://github.com/FriendsofECCE/ECCE/issues/1002) | 9.5.x |
| 7 | Teaching profiles: a course code that hides menu items, panels and codes (design on the issue; stage 1 next after the solvent Hessian) | [#953](https://github.com/FriendsofECCE/ECCE/issues/953) | 9.5.x |
| 8 | ECCE-QM after the closed-shell DFT Hessian: open-shell and solvent Hessian, then CIS/TD-DFT, then range-separated hybrids | [#394](https://github.com/FriendsofECCE/ECCE/issues/394), [#454](https://github.com/FriendsofECCE/ECCE/issues/454), [#563](https://github.com/FriendsofECCE/ECCE/issues/563) | 9.5.x |
| 9 | Chiroptical spectra (ECD, VCD, optical rotation), then the chirality examples | [#878](https://github.com/FriendsofECCE/ECCE/issues/878), [#858](https://github.com/FriendsofECCE/ECCE/issues/858) | 9.5.x |
| 10 | One job monitor per compute machine; ssh key setup in Register Machines | [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#245](https://github.com/FriendsofECCE/ECCE/issues/245) | 9.5.x |
| 11 | Workflow canvas editor; battery electrodes with Quantum ESPRESSO (DFT+U, moments, voltages) | [#763](https://github.com/FriendsofECCE/ECCE/issues/763), [#181](https://github.com/FriendsofECCE/ECCE/issues/181) | 9.5.x |
| 12 | Open bugs: crash after an ssh timeout (waits for a hand test with the VPN down) | [#780](https://github.com/FriendsofECCE/ECCE/issues/780) | 9.5.x |
| 13 | Deformation density and Fukui functions | [#801](https://github.com/FriendsofECCE/ECCE/issues/801), [#802](https://github.com/FriendsofECCE/ECCE/issues/802) | 9.5.x |
| 14 | Perl job monitor to Python; MD plots in ECCE's plot panel; `ecce-mkdir` | [#868](https://github.com/FriendsofECCE/ECCE/issues/868), [#869](https://github.com/FriendsofECCE/ECCE/issues/869), [#870](https://github.com/FriendsofECCE/ECCE/issues/870) | 9.5.x |

## Later in 9.5.x, by area (order within an area not settled)

| Area | Items | Issues |
|---|---|---|
| Structures | Find and download structures (PDB, COD, ICSD and CSD with the user's own login) from the Organizer and Builder, and as a command | [#959](https://github.com/FriendsofECCE/ECCE/issues/959) |
| Periodic codes | DOS/PDOS with Fermi level and gap; CP2K cell optimisation, MD, k-points; CP2K HFX memory; QE bands and phonons | [#704](https://github.com/FriendsofECCE/ECCE/issues/704), [#412](https://github.com/FriendsofECCE/ECCE/issues/412), [#739](https://github.com/FriendsofECCE/ECCE/issues/739), [#153](https://github.com/FriendsofECCE/ECCE/issues/153) |
| Molecular dynamics | RDFs, RMSD/RMSF, hydrogen bonds; umbrella sampling with WHAM; MD chains through Slurm dependencies | [#483](https://github.com/FriendsofECCE/ECCE/issues/483), [#822](https://github.com/FriendsofECCE/ECCE/issues/822), [#762](https://github.com/FriendsofECCE/ECCE/issues/762), [#740](https://github.com/FriendsofECCE/ECCE/issues/740), [#737](https://github.com/FriendsofECCE/ECCE/issues/737) |
| Quantum chemistry | Rigid scans; ORCA relativistic Hamiltonians and EPR; IRC orbitals and playback | [#818](https://github.com/FriendsofECCE/ECCE/issues/818), [#820](https://github.com/FriendsofECCE/ECCE/issues/820), [#751](https://github.com/FriendsofECCE/ECCE/issues/751), [#757](https://github.com/FriendsofECCE/ECCE/issues/757) |
| Structure search and ML | CREST QCG with a working xtb; ML potential: vibrations, MD, structure search; docking with AutoDock Vina | [#758](https://github.com/FriendsofECCE/ECCE/issues/758), [#728](https://github.com/FriendsofECCE/ECCE/issues/728), [#455](https://github.com/FriendsofECCE/ECCE/issues/455) |
| Documentation | Feature tour as PDF and wiki page at each release | [#760](https://github.com/FriendsofECCE/ECCE/issues/760) |
| Windows | Slow uninstall | [#815](https://github.com/FriendsofECCE/ECCE/issues/815) |

## Longer term

| Area | Items | Issues |
|---|---|---|
| ML potentials | MACE evaluated by ECCE's own C++, so MACE needs no PyTorch | [#955](https://github.com/FriendsofECCE/ECCE/issues/955) |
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
