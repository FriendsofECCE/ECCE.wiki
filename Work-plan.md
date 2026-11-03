# Work plan

*Last updated: 2026-11-03 21:55 CET.* This page lists what is being worked on now and
the order of what comes next. Hand checks waiting to be done: [To test](To-test). It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Done on main for 9.5.0 (not yet released)

Rows marked "also in 9.4.x" were released as fixes in that 9.4 patch release (latest [9.4.10](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.10)).

| Item | Issues | Release |
|---|---|---|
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
| Recipes, stage 1: Apply Recipe with a live preview, TS search with IRC and Conformers recipes, the method (Gaussian 16, ORCA, ECCE-QM) and basis set of each role, Apply Recipe from here in a box's menu, rules applied again when a structure is stored, a key-data box at the end, Save Workflow as Recipe | [#710](https://github.com/FriendsofECCE/ECCE/issues/710) | 9.5.0 |
| Organic reaction examples: the SN2 and Diels–Alder IRCs show the TS orbitals | [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | 9.5.0 |
| ECCE-QM: the Basis Set Tool and every library basis set, as for the other codes | [#765](https://github.com/FriendsofECCE/ECCE/issues/765) | 9.5.0 |
| Density Profile: square-root y axis; zooming keeps the bottom of the axis | [#715](https://github.com/FriendsofECCE/ECCE/issues/715) | 9.5.0 |
| `ecce-annotate` and annotation= on create/setup/mdsetup: annotations from the command line | [#742](https://github.com/FriendsofECCE/ECCE/issues/742) | 9.5.0 |
| Launcher: threads per MPI rank (Slurm cpus-per-task, OMP_NUM_THREADS, CP2K psmp); memory shown per node | [#739](https://github.com/FriendsofECCE/ECCE/issues/739) | 9.5.0 |
| Local by default (no question at first start); Preferences > Data with the local folder and a list of servers; Add Server (SSH folder or ECCE server) | [#767](https://github.com/FriendsofECCE/ECCE/issues/767) | 9.5.0 |
| Organizer: added ECCE servers as their own trees, each with its own login; calculations in them are launched and stored there | [#767](https://github.com/FriendsofECCE/ECCE/issues/767) | 9.5.0 |
| CP2K: *.pdos copied back when the deck has &PDOS; the copy log lists each pattern's files | [#720](https://github.com/FriendsofECCE/ECCE/issues/720) | 9.5.0 |
| SSH folders: the storage backend (SFTP over ECCE's ssh login, with a lock on the server) | [#767](https://github.com/FriendsofECCE/ECCE/issues/767) | 9.5.0 |
| CP2K: an out-of-memory kill quotes CP2K's HFX memory estimate | [#739](https://github.com/FriendsofECCE/ECCE/issues/739) | 9.5.0 |
| CP2K: mixing alpha, Broyden history, Added MOs; Print HOMO-LUMO gap stores the gap (CP2K 2023.1 output still to check) | [#698](https://github.com/FriendsofECCE/ECCE/issues/698) | 9.5.0 |
| Analysis of a folder: Checks table (state, convergence, imaginary modes, ⟨S²⟩, E, ZPE, G), Rank (ΔE/ΔG per cell, formula unit or site), export for Supporting Information, Exclude with a reason, core-hours booked and used | [#615](https://github.com/FriendsofECCE/ECCE/issues/615), [#703](https://github.com/FriendsofECCE/ECCE/issues/703), [#625](https://github.com/FriendsofECCE/ECCE/issues/625), [#617](https://github.com/FriendsofECCE/ECCE/issues/617), [#627](https://github.com/FriendsofECCE/ECCE/issues/627) | 9.5.0 |
| Create a series: one setup applied to a list of structures | [#621](https://github.com/FriendsofECCE/ECCE/issues/621) | 9.5.0 |
| Vibrations: matched bands and shifts between two calculations, difference spectrum, experimental overlay; new calculation displaced along an imaginary mode | [#707](https://github.com/FriendsofECCE/ECCE/issues/707), [#618](https://github.com/FriendsofECCE/ECCE/issues/618) | 9.5.0 |
| Thermochemistry: G with a chosen low-frequency treatment (RRHO, quasi-RRHO), with the spread | [#692](https://github.com/FriendsofECCE/ECCE/issues/692) | 9.5.0 |
| Viewer: displacement per element and aligned RMSD between calculations; spin per atom (largest, by element, on the structure) | [#701](https://github.com/FriendsofECCE/ECCE/issues/701), [#616](https://github.com/FriendsofECCE/ECCE/issues/616) | 9.5.0 |
| Builder: stretch or shrink the bonds of one atom; combine structures from two calculations; Select Within Distance (atoms or whole molecules, periodic images) | [#619](https://github.com/FriendsofECCE/ECCE/issues/619), [#620](https://github.com/FriendsofECCE/ECCE/issues/620), [#662](https://github.com/FriendsofECCE/ECCE/issues/662) | 9.5.0 |
| Density Map: best-fit and principal planes for non-planar molecules | [#659](https://github.com/FriendsofECCE/ECCE/issues/659) | 9.5.0 |
| Compare Forces: per-element max/rms \|ΔF\| between two calculations, ΔE per atom for the same method; `ecce-si-export --compare-forces` | [#776](https://github.com/FriendsofECCE/ECCE/issues/776) | 9.5.0 |
| SSH: reconnect after a dropped connection with the password ECCE already has; optional Remember on this computer | [#777](https://github.com/FriendsofECCE/ECCE/issues/777) | 9.5.0 (fix part also in 9.4.8) |
| Job monitor: a running job whose output stopped growing is flagged Stalled | [#769](https://github.com/FriendsofECCE/ECCE/issues/769) | 9.5.0 |
| MD tasks: traj.xtc, ener.edr and topol.tpr copied back (size limit); time continues along a study chain | [#743](https://github.com/FriendsofECCE/ECCE/issues/743) | 9.5.0 |
| ORCA: r2SCAN-3c offered; Na⁺ workflow example with MOs in every step | [#772](https://github.com/FriendsofECCE/ECCE/issues/772), [#712](https://github.com/FriendsofECCE/ECCE/issues/712) | 9.5.0 |
| Fixes: run dates of short jobs, launch settings that did not apply, xtb import on Windows, Incomplete reason wraps, Details button state, help pages for GROMACS and QE, scans reopen with their symmetry setting, example copies with the newer fields | [#768](https://github.com/FriendsofECCE/ECCE/issues/768), [#741](https://github.com/FriendsofECCE/ECCE/issues/741), [#686](https://github.com/FriendsofECCE/ECCE/issues/686), [#677](https://github.com/FriendsofECCE/ECCE/issues/677), [#676](https://github.com/FriendsofECCE/ECCE/issues/676), [#403](https://github.com/FriendsofECCE/ECCE/issues/403), [#774](https://github.com/FriendsofECCE/ECCE/issues/774), [#773](https://github.com/FriendsofECCE/ECCE/issues/773) | 9.5.0 |
| Test fixes: Register Machines GUI timeout, ECCE-QM dialog layout check, workflow run-state icon check | [#771](https://github.com/FriendsofECCE/ECCE/issues/771), [#770](https://github.com/FriendsofECCE/ECCE/issues/770), [#775](https://github.com/FriendsofECCE/ECCE/issues/775) | 9.5.0 |
| `ecce-launch` no longer moves the Organizer's selection; a launch with nothing loaded yet no longer crashes | [#781](https://github.com/FriendsofECCE/ECCE/issues/781) | 9.5.0 |
| Workflow view: adjustable height between canvas and table; horizontal or vertical flow | [#782](https://github.com/FriendsofECCE/ECCE/issues/782) | 9.5.0 |
| MD Compare: up to eight calculations of a folder in one plot (Speed Distribution, MSD) | [#678](https://github.com/FriendsofECCE/ECCE/issues/678) | 9.5.0 |
| Calculation Editor: no crash when the code is switched on the code bar (xTB) | [#785](https://github.com/FriendsofECCE/ECCE/issues/785) | 9.5.0 |
| Add Server: a Port field for SSH folders; the ECCE-server address takes host:port | [#789](https://github.com/FriendsofECCE/ECCE/issues/789) | 9.5.0 |
| A cached ssh password is offered only to its own host, port and user | [#791](https://github.com/FriendsofECCE/ECCE/issues/791) | 9.5.0, also in 9.4.8 |
| Code icons for xTB, CREST and the ML potential | [#717](https://github.com/FriendsofECCE/ECCE/issues/717) | 9.5.0 |
| MO Diagram for a single atom: subshell boxes with electrons, or orbital energies to scale | [#813](https://github.com/FriendsofECCE/ECCE/issues/813) | 9.5.0, also in 9.4.8 |
| ECCE-QM restricted open-shell converges for O, F, S, Cl, Ti; General Chemistry open-shell atoms as restricted open-shell | [#790](https://github.com/FriendsofECCE/ECCE/issues/790), [#788](https://github.com/FriendsofECCE/ECCE/issues/788) | 9.5.0, also in 9.4.8 |
| Viewer: trackpad zoom stops with the fingers; pinch and keyboard zoom | [#811](https://github.com/FriendsofECCE/ECCE/issues/811) | 9.5.0, also in 9.4.8 |
| Properties list: a category keeps its heading with one entry | [#804](https://github.com/FriendsofECCE/ECCE/issues/804) | 9.5.0, also in 9.4.8 |
| SN2 workflow example: the Gaussian 16 IRC imports as an IRC; an IRC box and Progress box show the TS energy | [#784](https://github.com/FriendsofECCE/ECCE/issues/784) | 9.5.0 (import also in 9.4.8) |
| Surfaces category in the Properties panel: Density, Spin Density, ESP on Density, ELF, LOL, NCI, with descriptions | [#787](https://github.com/FriendsofECCE/ECCE/issues/787), [#799](https://github.com/FriendsofECCE/ECCE/issues/799), [#800](https://github.com/FriendsofECCE/ECCE/issues/800) | 9.5.0 |
| Reaction overview: ΔE/ΔG chart for a set of reactions with the spread over low-frequency treatments | [#709](https://github.com/FriendsofECCE/ECCE/issues/709) | 9.5.0 |
| Every command-line tool on PATH (`ecce-workflow`, `ecce-density-field` added) | [#794](https://github.com/FriendsofECCE/ECCE/issues/794) | 9.5.0 |
| One imaginary-mode rule (below 1 cm⁻¹ counts as zero) in Checks, Progress, export and thermochemistry | [#792](https://github.com/FriendsofECCE/ECCE/issues/792) | 9.5.0 |
| Workflow boxes: one result line per box; CREST Progress box (stage, MTD count, structures, lowest energy); a link from a CREST ensemble carries the lowest conformer | [#810](https://github.com/FriendsofECCE/ECCE/issues/810), [#812](https://github.com/FriendsofECCE/ECCE/issues/812) | 9.5.0 |
| Recipes for CREST protonation sites, tautomers and solvation shell; make a workflow from a calculation | [#808](https://github.com/FriendsofECCE/ECCE/issues/808), [#807](https://github.com/FriendsofECCE/ECCE/issues/807) | 9.5.0 |
| Reconnect: one rule for every menu and `ecce-reconnect`; greyed out for Completed and Killed | [#689](https://github.com/FriendsofECCE/ECCE/issues/689) | 9.5.0 |
| `ecce-reconnect` and `ecce-fetch` with a path outside the data no longer crash the Organizer | [#814](https://github.com/FriendsofECCE/ECCE/issues/814) | 9.5.0 |
| CP2K: a basis file and a potential file per element row (six rows) | [#697](https://github.com/FriendsofECCE/ECCE/issues/697) | 9.5.0 |
| ECCE-QM IRC: the start is relaxed to the saddle and both branches leave from it, so they end in different minima | [#764](https://github.com/FriendsofECCE/ECCE/issues/764) | 9.5.0 |
| Rank and Checks: a calculation's MO table is no longer loaded for every property read (60 large calculations: 17 s to 0.6 s); Rank with no energies stored | [#793](https://github.com/FriendsofECCE/ECCE/issues/793) | 9.5.0 |
| Organizer menus: calculation menu with New from This and Run; Checks, SI export, New Series, Compare Forces and the excluded mark command line only; Rank becomes Compare Energies (reference choice, progress); Energy Calculator in Tools; project table: Type with icon, Total energy column | [#805](https://github.com/FriendsofECCE/ECCE/issues/805) | 9.5.0 |
| CREST ensemble: New Calculation from Selected (multi-select, code asked once, geometry optimisation; workflow steps when the CREST run is a step) | [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.5.0 |
| Aufbau view as a textbook staircase, energies to scale, d-block atoms and g-function basis sets | [#817](https://github.com/FriendsofECCE/ECCE/issues/817) | 9.5.0, also in 9.4.9 |
| General Chemistry atoms Ca, Cr, Cu (Ti waits for #797) | [#788](https://github.com/FriendsofECCE/ECCE/issues/788) | 9.5.0, also in 9.4.9 |
| 9.4 to 9.5 upgrade test (local, per-user server, own server) | | 9.5.0 |
| No-access panel: names the missing path and where a folder of that name is now; only a path that is really gone counts as missing | [#823](https://github.com/FriendsofECCE/ECCE/issues/823) | 9.5.0 |
| Finished jobs no longer stored with an empty output when the login is gone at the end; outputs checked against the host's size; Complete needs the code's normal end | [#732](https://github.com/FriendsofECCE/ECCE/issues/732) | 9.5.0, also in 9.4.10 |
| ecce-move and ecce-rename through the running Organizer | [#824](https://github.com/FriendsofECCE/ECCE/issues/824) | 9.5.0 |
| Organizer menus review fixes: Total energy after a rerun, reference chooser, numeric sort | [#819](https://github.com/FriendsofECCE/ECCE/issues/819) | 9.5.0 |
| Progress box: Eh with 6 decimals, a summary line per stage, what the final energy contains | [#826](https://github.com/FriendsofECCE/ECCE/issues/826) | 9.5.0 |
| MO Diagram: principal quantum number in orbital names (F 1s, H(1) 1s); Show core orbitals, on for molecules of up to 5 atoms | [#827](https://github.com/FriendsofECCE/ECCE/issues/827) | 9.5.0, also in 9.4.10 |
| Viewer: a scan or trace step that puts atoms outside the view re-fits the camera (H2 dissociation scans opened with one atom on each side) | [#832](https://github.com/FriendsofECCE/ECCE/issues/832) | 9.5.0 |
| ecce-rerun: a copy of a finished, killed or failed calculation, ready to launch | [#825](https://github.com/FriendsofECCE/ECCE/issues/825) | 9.5.0 |

## In progress

| Item | Issues | Release |
|---|---|---|
| Organizer crash after an ssh login timed out: no second login through the built-in client; logins and launches leave the password cache to the GUI thread; crash not reproduced yet | [#780](https://github.com/FriendsofECCE/ECCE/issues/780) | 9.5.0 |
| Water ice-to-steam MD example, new run | [#626](https://github.com/FriendsofECCE/ECCE/issues/626) | examples |

## Planned, in order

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
