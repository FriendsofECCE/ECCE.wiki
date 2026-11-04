# Work plan

*Last updated: 2026-11-04 12:15 CET.* This page lists what is being worked on now and
the order of what comes next. Hand checks waiting to be done: [To test](To-test). It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Done on main since 9.5.0 (not yet released)

[9.5.0](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.5.0) was released on 2026-11-04.

| Item | Issues | Release |
|---|---|---|
| `ecce-rerun --last-geometry [cores=N] [wall=...]`: terminate a running calculation, continue it from its last geometry with new launch settings | [#837](https://github.com/FriendsofECCE/ECCE/issues/837) | 9.6.0 |
| Energy Calculator: "1 M standard state (solution)" adds Δn·RT ln 24.46 to ΔG; a log K line under the table | [#835](https://github.com/FriendsofECCE/ECCE/issues/835) | 9.6.0 |
| CREST starts from an xTB optimisation: recipes, New step, pre-launch warning | [#840](https://github.com/FriendsofECCE/ECCE/issues/840) | 9.5.1 |
| Recipe workflow: the next step gets its structure before its editor opens; next-step guidance, help walk-through | [#847](https://github.com/FriendsofECCE/ECCE/issues/847) | 9.5.1 |
| Surfaces: one entry under Orbitals with a drop-down, no orbital table; MOs drop-down lists orbitals only | [#842](https://github.com/FriendsofECCE/ECCE/issues/842) | 9.5.1 |
| Density Map and Profile: density difference, complex minus fragments (done 11-01, merged 11-04) | [#726](https://github.com/FriendsofECCE/ECCE/issues/726) | 9.5.1 |
| Thermochemistry panel: row labels in full, the grid scrolls instead of cutting them | [#844](https://github.com/FriendsofECCE/ECCE/issues/844) | 9.5.1 |
| Spectrum window: the selected mode in full again; settings, Compare, Remove comparison, Match bands, Export .csv, Difference, Experimental in the window | [#846](https://github.com/FriendsofECCE/ECCE/issues/846) | 9.5.1 |
| ORCA theory: RI approximation None, RIJCOSX or RIJONX (RI-J with exact exchange, to check COSX grid effects on small frequencies); older calculations keep their RIJCOSX setting | [#834](https://github.com/FriendsofECCE/ECCE/issues/834) | 9.6.0 |

## In progress

| Item | Issues | Release |
|---|---|---|
| [Claude agent] QE pw.x import and QE crystal examples (never merged, being brought onto main) | [#447](https://github.com/FriendsofECCE/ECCE/issues/447) | 9.5.1 |
| Organizer crash after an ssh login timed out: no second login through the built-in client; logins and launches leave the password cache to the GUI thread; crash not reproduced yet | [#780](https://github.com/FriendsofECCE/ECCE/issues/780) | 9.6.0 |
| Water ice-to-steam MD example, new run | [#626](https://github.com/FriendsofECCE/ECCE/issues/626) | examples |

## Planned, in order

Found in the 9.5.0 hand test (2026-11-04), for **9.5.1** (fixes cherry-picked onto release/9.5.1 from main), in this order:

| Item | Issues | Release |
|---|---|---|
| [Codex, in progress] Side panel width changes between panels | [#843](https://github.com/FriendsofECCE/ECCE/issues/843) | 9.5.1 |
| Vibrational Frequencies panel redesign (mock-ups first) | [#845](https://github.com/FriendsofECCE/ECCE/issues/845) | 9.5.1 |
| Workflow examples: CREST solvation shell and protonation sites instead of Na_hydration (needs compute) | [#841](https://github.com/FriendsofECCE/ECCE/issues/841) | examples |
| Work that was done but never merged, to rebase and merge: QE pw.x import and crystal examples ([#447](https://github.com/FriendsofECCE/ECCE/issues/447)), Structure Library by chemistry ([#405](https://github.com/FriendsofECCE/ECCE/issues/405)), native G16 dialogs ([#411](https://github.com/FriendsofECCE/ECCE/issues/411)), Na+/water example ([#341](https://github.com/FriendsofECCE/ECCE/issues/341)) | | 9.5.1 |


| Item | Issues | Release |
|---|---|---|
| Before 9.5.0 (feature freeze since 2 November): help and release-notes sweep; upgrade check from 9.4; release once the automated tests pass | [#805](https://github.com/FriendsofECCE/ECCE/issues/805), [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.5.0 |
| DOS and PDOS by element and site label, Fermi level and gap (CP2K, Quantum ESPRESSO) | [#704](https://github.com/FriendsofECCE/ECCE/issues/704) | 9.6 |
| CP2K: cell optimisation, molecular dynamics, k-points | [#412](https://github.com/FriendsofECCE/ECCE/issues/412) | 9.6 |
| MD analysis: radial distribution functions; RMSD/RMSF and hydrogen bonds | [#483](https://github.com/FriendsofECCE/ECCE/issues/483), [#822](https://github.com/FriendsofECCE/ECCE/issues/822) | 9.6 |
| Umbrella sampling with WHAM (GROMACS) | [#762](https://github.com/FriendsofECCE/ECCE/issues/762) | 9.6 |
| Docking with AutoDock Vina | [#455](https://github.com/FriendsofECCE/ECCE/issues/455) | 9.6 |
| Rigid (unrelaxed) potential-energy scans | [#818](https://github.com/FriendsofECCE/ECCE/issues/818) | 9.6 |
| Quantum ESPRESSO: bands and phonons | [#153](https://github.com/FriendsofECCE/ECCE/issues/153) | 9.6 |
| ORCA: relativistic Hamiltonians and EPR properties | [#820](https://github.com/FriendsofECCE/ECCE/issues/820) | 9.6 |
| MOPAC: COSMO solvent | [#821](https://github.com/FriendsofECCE/ECCE/issues/821) | 9.6 |
| ORCA Theory: RI choice RIJCOSX / RIJONX / none | [#834](https://github.com/FriendsofECCE/ECCE/issues/834) | 9.6 |
| Compare Energies: 1 M standard-state term and a log K column | [#835](https://github.com/FriendsofECCE/ECCE/issues/835) | 9.6 |
| ecce-rerun from the last geometry with new cores and wall time | [#837](https://github.com/FriendsofECCE/ECCE/issues/837) | 9.6 |
| Builder: Add from SMILES; Replace group by a fragment | [#833](https://github.com/FriendsofECCE/ECCE/issues/833) | 9.6 |
| Command line: ensemble picks with chemistry checks, lowest-G minimum per species, benchmark tables | [#836](https://github.com/FriendsofECCE/ECCE/issues/836) | 9.6 |
| Density difference | [#726](https://github.com/FriendsofECCE/ECCE/issues/726) | 9.6 |
| Deformation density and Fukui functions (more later: [#798](https://github.com/FriendsofECCE/ECCE/issues/798)) | [#801](https://github.com/FriendsofECCE/ECCE/issues/801), [#802](https://github.com/FriendsofECCE/ECCE/issues/802) | 9.6 |
| Windows: uninstalling takes very long | [#815](https://github.com/FriendsofECCE/ECCE/issues/815) | 9.4.x / 9.6 |
| A Servers button on the toolbar | [#795](https://github.com/FriendsofECCE/ECCE/issues/795) | 9.6 |
| Open tickets: bug fixes, in order of severity | [#712](https://github.com/FriendsofECCE/ECCE/issues/712) | 9.4.x / 9.6 |
| CP2K hybrids: HFX MAX_MEMORY from memory and ranks per node; an OOM kill reported with HFX_MEM_INFO | [#739](https://github.com/FriendsofECCE/ECCE/issues/739) | 9.6 |
| Ensemble table for CREST: grouped by coordination pattern, growing while CREST runs, superpose, new calculation from selected | [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.6 |
| ORCA IRC end-point orbitals; Gaussian 16 IRC orbitals | [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | 9.6 |
| IRC playback with the selected MO following the path (opt-in) | [#757](https://github.com/FriendsofECCE/ECCE/issues/757) | 9.6 |
| Feature tour: all capabilities with examples, generated as a PDF and a wiki page at every release | [#760](https://github.com/FriendsofECCE/ECCE/issues/760) | 9.6 |
| CREST QCG with a working xtb; ML potential: vibrations, MD, structure search, step into CP2K/QE | [#758](https://github.com/FriendsofECCE/ECCE/issues/758), [#728](https://github.com/FriendsofECCE/ECCE/issues/728) | 9.6 |
| Chains that run on their own; GROMACS calculations outside studies; remaining allocation on submission (design first) | [#736](https://github.com/FriendsofECCE/ECCE/issues/736), [#740](https://github.com/FriendsofECCE/ECCE/issues/740), [#737](https://github.com/FriendsofECCE/ECCE/issues/737) | 9.6 |
| Density Profile along a line as electrons per Å; intermolecular-interaction examples | [#749](https://github.com/FriendsofECCE/ECCE/issues/749), [#724](https://github.com/FriendsofECCE/ECCE/issues/724) | 9.6 |
| ECCE-QM: D3(BJ), range-separated hybrids, CIS/TD-DFT | [#453](https://github.com/FriendsofECCE/ECCE/issues/453), [#563](https://github.com/FriendsofECCE/ECCE/issues/563), [#454](https://github.com/FriendsofECCE/ECCE/issues/454) | later |
| Remaining from the earlier agreed order: hand-check findings, Opt+Freq results during frequencies, CP2K requests, per-point orbitals for ORCA/G16 scans, MD playback speed, test fixes, example fixes, Compare spectra, MO Diagram labels, NWChem import, ECCE-QM LiF gradient, spring lab run-through, one job monitor per machine, bond orders, MD analysis and Prepare sources, GROMACS on GPUs, example sets as a package | [#611](https://github.com/FriendsofECCE/ECCE/issues/611), [#602](https://github.com/FriendsofECCE/ECCE/issues/602), [#589](https://github.com/FriendsofECCE/ECCE/issues/589), [#590](https://github.com/FriendsofECCE/ECCE/issues/590), [#591](https://github.com/FriendsofECCE/ECCE/issues/591), [#592](https://github.com/FriendsofECCE/ECCE/issues/592), [#595](https://github.com/FriendsofECCE/ECCE/issues/595), [#549](https://github.com/FriendsofECCE/ECCE/issues/549), [#570](https://github.com/FriendsofECCE/ECCE/issues/570), [#603](https://github.com/FriendsofECCE/ECCE/issues/603), [#610](https://github.com/FriendsofECCE/ECCE/issues/610), [#474](https://github.com/FriendsofECCE/ECCE/issues/474), [#560](https://github.com/FriendsofECCE/ECCE/issues/560), [#561](https://github.com/FriendsofECCE/ECCE/issues/561), [#545](https://github.com/FriendsofECCE/ECCE/issues/545), [#562](https://github.com/FriendsofECCE/ECCE/issues/562), [#542](https://github.com/FriendsofECCE/ECCE/issues/542), [#567](https://github.com/FriendsofECCE/ECCE/issues/567), [#568](https://github.com/FriendsofECCE/ECCE/issues/568), [#564](https://github.com/FriendsofECCE/ECCE/issues/564), [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#577](https://github.com/FriendsofECCE/ECCE/issues/577), [#576](https://github.com/FriendsofECCE/ECCE/issues/576), [#575](https://github.com/FriendsofECCE/ECCE/issues/575), [#483](https://github.com/FriendsofECCE/ECCE/issues/483), [#540](https://github.com/FriendsofECCE/ECCE/issues/540), [#543](https://github.com/FriendsofECCE/ECCE/issues/543), [#526](https://github.com/FriendsofECCE/ECCE/issues/526), [#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#569](https://github.com/FriendsofECCE/ECCE/issues/569) | later |
| Structures: CIF open/save, structures from databases, powder XRD | [#358](https://github.com/FriendsofECCE/ECCE/issues/358), [#586](https://github.com/FriendsofECCE/ECCE/issues/586), [#587](https://github.com/FriendsofECCE/ECCE/issues/587) | later |
| Quantum ESPRESSO NEB, bands and phonons; layer builder; fragment analysis and OPDOS; Duplicate with Final Orbitals for more codes; HDF5 converters for the other codes | [#182](https://github.com/FriendsofECCE/ECCE/issues/182), [#153](https://github.com/FriendsofECCE/ECCE/issues/153), [#357](https://github.com/FriendsofECCE/ECCE/issues/357), [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171), [#407](https://github.com/FriendsofECCE/ECCE/issues/407), [#690](https://github.com/FriendsofECCE/ECCE/issues/690) | later |

**9.4.x** gets bug fixes until 16 November 2026. **9.5.0** is due as soon as the list above is done (feature freeze since 2 November); everything else goes to 9.6.

Please claim an issue before starting; see
[Working alongside others](https://github.com/FriendsofECCE/ECCE/blob/main/CONTRIBUTING.md#working-alongside-others).

## Longer term

**After 9.5.0** (larger items, order not yet settled):
1. Workflow templates per field, first redox potentials and battery voltages ([#341](https://github.com/FriendsofECCE/ECCE/issues/341), [#181](https://github.com/FriendsofECCE/ECCE/issues/181)); later an editor for the boxes ([#763](https://github.com/FriendsofECCE/ECCE/issues/763)).
2. HDF5 converters for MOPAC, CP2K, Quantum ESPRESSO, GROMACS, NWChem and ECCE-QM; orbitals and Hessians carried between workflow steps ([#690](https://github.com/FriendsofECCE/ECCE/issues/690)).
3. Quantum ESPRESSO for battery work: NEB barriers ([#182](https://github.com/FriendsofECCE/ECCE/issues/182)), bands, MD and phonons ([#153](https://github.com/FriendsofECCE/ECCE/issues/153)).
4. Periodic Builder: the layer builder ([#357](https://github.com/FriendsofECCE/ECCE/issues/357)).
5. Teaching-lab set-ups: Gaussian 16 scan, QST3, IRC, thermochemistry and Raman; GROMACS umbrella sampling with WHAM; QSAR ([#762](https://github.com/FriendsofECCE/ECCE/issues/762)).
6. Quantitative fragment analysis: fragment calculations in the parent basis, overlap populations and OPDOS ([#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171)).
7. Duplicate with Final Orbitals for more codes ([#407](https://github.com/FriendsofECCE/ECCE/issues/407)); copying numbers to the clipboard ([#408](https://github.com/FriendsofECCE/ECCE/issues/408)); one job monitor per compute machine ([#632](https://github.com/FriendsofECCE/ECCE/issues/632)).

**Later**
- ssh keys in Register Machines ([#245](https://github.com/FriendsofECCE/ECCE/issues/245)).
- ECCE-QM: analytic Hessian for DFT, open-shell and solvent; closed-shell HF is done ([#394](https://github.com/FriendsofECCE/ECCE/issues/394)).
- Windows and macOS clients against a central server: a test on two physical machines ([#761](https://github.com/FriendsofECCE/ECCE/issues/761)).
- Site configuration from the server ([#192](https://github.com/FriendsofECCE/ECCE/issues/192)); local broker with a remote data server ([#246](https://github.com/FriendsofECCE/ECCE/issues/246)).
- Look ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)); help screenshots ([#219](https://github.com/FriendsofECCE/ECCE/issues/219), [#12](https://github.com/FriendsofECCE/ECCE/issues/12)); a reference manual as a PDF with each release.
- Vibrational spectra ([#173](https://github.com/FriendsofECCE/ECCE/issues/173)), contour maps ([#215](https://github.com/FriendsofECCE/ECCE/issues/215)).
- TLS follow-ups ([#236](https://github.com/FriendsofECCE/ECCE/issues/236)), the ssh transport checklist ([#204](https://github.com/FriendsofECCE/ECCE/issues/204)), NWChem basis names ([#118](https://github.com/FriendsofECCE/ECCE/issues/118)), the basis library in server mode ([#119](https://github.com/FriendsofECCE/ECCE/issues/119)), removing the vendored SGI Open Inventor ([#166](https://github.com/FriendsofECCE/ECCE/issues/166)).

## Alongside, when there is room

- **Quantum ESPRESSO**: valence electron count in the Calculation Editor, bond lengths of added hydrogens ([#395](https://github.com/FriendsofECCE/ECCE/issues/395)).
- **Bond visibility** ([#227](https://github.com/FriendsofECCE/ECCE/issues/227)), together with the look of the
  program ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)).

## Codes planned

- CREST, xtb and an ML potential (MACE) are on main for 9.5.0. GROMACS, Quantum ESPRESSO and CP2K are registered and experimental ([#130](https://github.com/FriendsofECCE/ECCE/issues/130)).

## Under consideration

- **Web** ([#249](https://github.com/FriendsofECCE/ECCE/issues/249)): results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) so small calculations need no installation.
- Jobs submitted and followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E); after [#767](https://github.com/FriendsofECCE/ECCE/issues/767).
- A standalone MO diagram tool.
