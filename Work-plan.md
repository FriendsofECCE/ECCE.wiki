# Work plan

*Last updated: 2026-11-01 17:58 CET.* This page lists what is being worked on now and
the order of what comes next. Hand checks waiting to be done: [To test](To-test). It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Done since 9.4.6 (not yet released)

| Item | Issues | Release |
|---|---|---|
| Input generators replace the template reliably (Windows clients: NWChem, Gaussian) | — | 9.4.7 and 9.5.0 |
| An ORCA error box is named by its sentence (e.g. optimisation out of cycles) | [#755](https://github.com/FriendsofECCE/ECCE/issues/755) | 9.4.7 and 9.5.0 |
| 'Optimisation converged in N steps' also when the code's own line is missing | [#722](https://github.com/FriendsofECCE/ECCE/issues/722) | 9.4.7 and 9.5.0 |
| GROMACS study chain: a task starts from its provider's final .gro and waits while the provider is not complete | [#735](https://github.com/FriendsofECCE/ECCE/issues/735) | 9.4.7 and 9.5.0 |
| Terminate in the right-click menu of a running MD study task | [#731](https://github.com/FriendsofECCE/ECCE/issues/731) | 9.4.7 and 9.5.0 |
| GROMACS density plotted against time; each density point once | [#738](https://github.com/FriendsofECCE/ECCE/issues/738), [#756](https://github.com/FriendsofECCE/ECCE/issues/756) | 9.4.7 and 9.5.0 |
| A job ended by the scheduler waits for its output to settle before it is stored (cause not yet confirmed) | [#732](https://github.com/FriendsofECCE/ECCE/issues/732) | 9.4.7 and 9.5.0 |
| Density Map: Å unit, zero-density text, no spurious node ring; spherical average from r = 0 | [#744](https://github.com/FriendsofECCE/ECCE/issues/744) | 9.4.7 and 9.5.0 |
| A running GROMACS job's trajectory can be played | [#752](https://github.com/FriendsofECCE/ECCE/issues/752) | 9.4.7 and 9.5.0 |
| xtb (GFN2-xTB) as a code, with import of runs made outside ECCE; xtb Molecular Dynamics | [#362](https://github.com/FriendsofECCE/ECCE/issues/362), [#682](https://github.com/FriendsofECCE/ECCE/issues/682) | 9.5.0 |
| CREST as a code: conformer search, protonation sites, tautomers, solvation shell (QCG not yet run: #758) | [#682](https://github.com/FriendsofECCE/ECCE/issues/682), [#758](https://github.com/FriendsofECCE/ECCE/issues/758) | 9.5.0 |
| ML potential code (ASE runner, MACE first): energies and geometries, with cell relaxation, for screening | [#728](https://github.com/FriendsofECCE/ECCE/issues/728) | 9.5.0 |
| `ecce-contacts`: first coordination shells, H-bonds and pattern keys; ensembles grouped by pattern | [#693](https://github.com/FriendsofECCE/ECCE/issues/693), [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.5.0 |
| Workflows: joins (QST2/QST3, NEB-TS), links from a scan point, SN2 example; tree run-state icons, carry-over dialog for every step, Launch Ready Steps under the diagram | [#341](https://github.com/FriendsofECCE/ECCE/issues/341), [#674](https://github.com/FriendsofECCE/ECCE/issues/674) | 9.5.0 |
| HDF5 results file (`ecce-results`, `results.h5`) | [Results file format](Results-file-format) | 9.5.0 |
| `ecce-launch`, `ecce-terminate`, `ecce-reconnect`, `ecce-fetch`; queue= and wall=, notes when a queue is filled in or a wall time dropped; a study copied in after the tree was read is found | [#687](https://github.com/FriendsofECCE/ECCE/issues/687), [#695](https://github.com/FriendsofECCE/ECCE/issues/695), [#720](https://github.com/FriendsofECCE/ECCE/issues/720), [#721](https://github.com/FriendsofECCE/ECCE/issues/721), [#741](https://github.com/FriendsofECCE/ECCE/issues/741) | 9.5.0 |
| ORCA IRC: the MOs ORCA prints are offered as the TS point's orbitals | [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | 9.5.0 |
| Gaussian 16 IRC settings | [#688](https://github.com/FriendsofECCE/ECCE/issues/688) | 9.5.0 |
| AGENTS.md: a guide for scripts and AI assistants to use ECCE from the command line, installed with ECCE | [#759](https://github.com/FriendsofECCE/ECCE/issues/759) | 9.5.0 |
| `ecce-check-props` finds stored properties with the wrong value count; such a table warns once instead of asserting at start | [#719](https://github.com/FriendsofECCE/ECCE/issues/719), [#722](https://github.com/FriendsofECCE/ECCE/issues/722) | 9.5.0 |
| Large ORCA MO tables no longer come out a few values short (coefficients of 100 or more that run together); Re-Parse Outputs repairs stored ones | [#719](https://github.com/FriendsofECCE/ECCE/issues/719) | 9.4.7 and 9.5.0 |
| Recipes, stage 1: Apply Recipe with a live preview, TS search with IRC and Conformers recipes, the method (Gaussian 16, ORCA, ECCE-QM) and basis set of each role, Apply Recipe from here in a box's menu, rules applied again when a structure is stored, a key-data box at the end, Save Workflow as Recipe | [#710](https://github.com/FriendsofECCE/ECCE/issues/710) | 9.5.0 |
| Organic reaction examples: the SN2 and Diels–Alder IRCs show the TS orbitals | [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | 9.5.0 |
| MO diagram: correlation lines reach the level past a long label; a status line says the diagram shows canonical MOs while the MOs panel lists localised ones | [#745](https://github.com/FriendsofECCE/ECCE/issues/745) | 9.4.7 and 9.5.0 |
| An ion's dipole moment (ECCE-QM) is given about the centre of mass; the origin is shown next to the value (ECCE-QM, ORCA) | [#746](https://github.com/FriendsofECCE/ECCE/issues/746) | 9.4.7 and 9.5.0 |
| Electron-affinity example at PBE0/aug-cc-pVDZ: Be⁻ and N⁻ come out unbound, as observed | [#747](https://github.com/FriendsofECCE/ECCE/issues/747) | 9.4.7 and 9.5.0 |
| Builder: clicking a measured value opens the prompt to type a new value | [#716](https://github.com/FriendsofECCE/ECCE/issues/716) | 9.4.7 and 9.5.0 |
| Organizer: a calculation renamed or removed elsewhere says so instead of 'password protected' | [#683](https://github.com/FriendsofECCE/ECCE/issues/683) | 9.4.7 and 9.5.0 |
| Calculation summary: Remaining on submission removed; Progress box blocks in a fixed order per code; Launcher button aligned with the Machine row | [#737](https://github.com/FriendsofECCE/ECCE/issues/737), [#753](https://github.com/FriendsofECCE/ECCE/issues/753) | 9.4.7 and 9.5.0 |
| ECCE-QM: the Basis Set Tool and every library basis set, as for the other codes | [#765](https://github.com/FriendsofECCE/ECCE/issues/765) | 9.5.0 |
| Density Profile: square-root y axis; zooming keeps the bottom of the axis | [#715](https://github.com/FriendsofECCE/ECCE/issues/715) | 9.5.0 |
| `ecce-annotate` and annotation= on create/setup/mdsetup: annotations from the command line | [#742](https://github.com/FriendsofECCE/ECCE/issues/742) | 9.5.0 |
| Launcher: threads per MPI rank (Slurm cpus-per-task, OMP_NUM_THREADS, CP2K psmp); memory shown per node | [#739](https://github.com/FriendsofECCE/ECCE/issues/739) | 9.5.0 |
| Local by default (no question at first start); Preferences > Data with the local folder and a list of servers; Add Server (SSH folder or ECCE server) | [#767](https://github.com/FriendsofECCE/ECCE/issues/767) | 9.5.0 |

## In progress

| Item | Issues | Release |
|---|---|---|
| 9.4.7: bug-fix release of the 9.4 line (fixes above marked 9.4.7); tagged, packages building | — | 9.4.7 |
| CP2K: copy-back of cubes and PDOS from the deck, a per-pattern copy log; diagonalisation settings and the band gap | [#720](https://github.com/FriendsofECCE/ECCE/issues/720), [#698](https://github.com/FriendsofECCE/ECCE/issues/698) | 9.5.0 |
| MD: copy back xtc/edr/tpr with a size limit; a chained task continues the clock | [#743](https://github.com/FriendsofECCE/ECCE/issues/743) | 9.5.0 |
| Density difference | [#726](https://github.com/FriendsofECCE/ECCE/issues/726) | 9.5.0 |
| ECCE-QM IRC: the two directions end in different minima; then the SN2 IRC example in ECCE-QM | [#764](https://github.com/FriendsofECCE/ECCE/issues/764), [#449](https://github.com/FriendsofECCE/ECCE/issues/449) | 9.5.0 |
| Servers in the Organizer as their own trees, with a login per server; then SSH folders (SFTP) | [#767](https://github.com/FriendsofECCE/ECCE/issues/767) | 9.5.0 |
| Water ice-to-steam MD example, new run | [#626](https://github.com/FriendsofECCE/ECCE/issues/626) | examples |

## Planned, in order

| Item | Issues | Release |
|---|---|---|
| Open tickets: bug fixes, in order of severity | [#712](https://github.com/FriendsofECCE/ECCE/issues/712) | 9.4.x / 9.5.0 |
| CP2K hybrids: HFX MAX_MEMORY from memory and ranks per node; an OOM kill reported with HFX_MEM_INFO | [#739](https://github.com/FriendsofECCE/ECCE/issues/739) | 9.5.x |
| Ensemble table for CREST: grouped by coordination pattern, growing while CREST runs, superpose, new calculation from selected | [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.5.0 |
| ORCA IRC end-point orbitals; Gaussian 16 IRC orbitals | [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | 9.5.x |
| IRC playback with the selected MO following the path (opt-in) | [#757](https://github.com/FriendsofECCE/ECCE/issues/757) | 9.5.x |
| Feature tour: all capabilities with examples, generated as a PDF and a wiki page at every release | [#760](https://github.com/FriendsofECCE/ECCE/issues/760) | 9.5.x |
| CREST QCG with a working xtb; ML potential: vibrations, MD, structure search, step into CP2K/QE | [#758](https://github.com/FriendsofECCE/ECCE/issues/758), [#728](https://github.com/FriendsofECCE/ECCE/issues/728) | 9.5.x |
| Chains that run on their own; GROMACS calculations outside studies; remaining allocation on submission (design first) | [#736](https://github.com/FriendsofECCE/ECCE/issues/736), [#740](https://github.com/FriendsofECCE/ECCE/issues/740), [#737](https://github.com/FriendsofECCE/ECCE/issues/737) | 9.5.x |
| Density Profile along a line as electrons per Å; intermolecular-interaction examples | [#749](https://github.com/FriendsofECCE/ECCE/issues/749), [#724](https://github.com/FriendsofECCE/ECCE/issues/724) | 9.5.x |
| ECCE-QM: D3(BJ), range-separated hybrids, CIS/TD-DFT | [#453](https://github.com/FriendsofECCE/ECCE/issues/453), [#563](https://github.com/FriendsofECCE/ECCE/issues/563), [#454](https://github.com/FriendsofECCE/ECCE/issues/454) | later |
| Remaining from the earlier agreed order: hand-check findings, Opt+Freq results during frequencies, CP2K requests, per-point orbitals for ORCA/G16 scans, MD playback speed, test fixes, example fixes, Compare spectra, MO Diagram labels, NWChem import, ECCE-QM LiF gradient, spring lab run-through, one job monitor per machine, bond orders, MD analysis and Prepare sources, GROMACS on GPUs, example sets as a package | [#611](https://github.com/FriendsofECCE/ECCE/issues/611), [#602](https://github.com/FriendsofECCE/ECCE/issues/602), [#589](https://github.com/FriendsofECCE/ECCE/issues/589), [#590](https://github.com/FriendsofECCE/ECCE/issues/590), [#591](https://github.com/FriendsofECCE/ECCE/issues/591), [#592](https://github.com/FriendsofECCE/ECCE/issues/592), [#595](https://github.com/FriendsofECCE/ECCE/issues/595), [#549](https://github.com/FriendsofECCE/ECCE/issues/549), [#570](https://github.com/FriendsofECCE/ECCE/issues/570), [#603](https://github.com/FriendsofECCE/ECCE/issues/603), [#610](https://github.com/FriendsofECCE/ECCE/issues/610), [#474](https://github.com/FriendsofECCE/ECCE/issues/474), [#560](https://github.com/FriendsofECCE/ECCE/issues/560), [#561](https://github.com/FriendsofECCE/ECCE/issues/561), [#545](https://github.com/FriendsofECCE/ECCE/issues/545), [#562](https://github.com/FriendsofECCE/ECCE/issues/562), [#542](https://github.com/FriendsofECCE/ECCE/issues/542), [#567](https://github.com/FriendsofECCE/ECCE/issues/567), [#568](https://github.com/FriendsofECCE/ECCE/issues/568), [#564](https://github.com/FriendsofECCE/ECCE/issues/564), [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#577](https://github.com/FriendsofECCE/ECCE/issues/577), [#576](https://github.com/FriendsofECCE/ECCE/issues/576), [#575](https://github.com/FriendsofECCE/ECCE/issues/575), [#483](https://github.com/FriendsofECCE/ECCE/issues/483), [#540](https://github.com/FriendsofECCE/ECCE/issues/540), [#543](https://github.com/FriendsofECCE/ECCE/issues/543), [#526](https://github.com/FriendsofECCE/ECCE/issues/526), [#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#569](https://github.com/FriendsofECCE/ECCE/issues/569) | later |
| Structures: CIF open/save, structures from databases, powder XRD | [#358](https://github.com/FriendsofECCE/ECCE/issues/358), [#586](https://github.com/FriendsofECCE/ECCE/issues/586), [#587](https://github.com/FriendsofECCE/ECCE/issues/587) | later |
| Quantum ESPRESSO NEB, bands and phonons; layer builder; fragment analysis and OPDOS; Duplicate with Final Orbitals for more codes; HDF5 converters for the other codes | [#182](https://github.com/FriendsofECCE/ECCE/issues/182), [#153](https://github.com/FriendsofECCE/ECCE/issues/153), [#357](https://github.com/FriendsofECCE/ECCE/issues/357), [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171), [#407](https://github.com/FriendsofECCE/ECCE/issues/407), [#690](https://github.com/FriendsofECCE/ECCE/issues/690) | later |

**9.4.x** gets bug fixes until 16 November 2026. 9.5.0 has no date.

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
