# Work plan

*Last updated: 2026-11-01 10:30 CET.* This page lists what is being worked on now and
the order of what comes next. Hand checks waiting to be done: [To test](To-test). It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Done since 9.4.5

| Item | Issues | Release |
|---|---|---|
| Organizer crash for an xTB calculation re-set up for ORCA | [#718](https://github.com/FriendsofECCE/ECCE/issues/718) | 9.4.6 (released) |
| HiDPI screens on Windows: toolbars, icons, Viewer corner buttons, dialogs | [#670](https://github.com/FriendsofECCE/ECCE/issues/670) | 9.4.6 (released) |
| Density Map zoom-out to four times the plane; Density Profile zoom keeps the y axis bottom | [#714](https://github.com/FriendsofECCE/ECCE/issues/714), [#715](https://github.com/FriendsofECCE/ECCE/issues/715) | 9.4.6 (released) |
| Progress box plots label the last step; Launch Info wall time left; no rename/move with a running job | [#713](https://github.com/FriendsofECCE/ECCE/issues/713), [#711](https://github.com/FriendsofECCE/ECCE/issues/711), [#700](https://github.com/FriendsofECCE/ECCE/issues/700) | 9.4.6 (released) |
| Reconnect Selected for an incomplete job; CP2K judged by its final SCF | [#689](https://github.com/FriendsofECCE/ECCE/issues/689), [#691](https://github.com/FriendsofECCE/ECCE/issues/691) | 9.4.6 (released) |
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
| At most one password window per cluster after a network drop | [#684](https://github.com/FriendsofECCE/ECCE/issues/684) | 9.4.5 and 9.5.0 |

## In progress

| Item | Issues | Release |
|---|---|---|
| Recipes: Apply Recipe with a live preview, TS search with IRC and Conformers recipes, a key-data box at the end, Save Workflow as Recipe | [#710](https://github.com/FriendsofECCE/ECCE/issues/710) | 9.5.0 |
| AGENTS.md: a guide for scripts and AI assistants to use ECCE from the command line | [#759](https://github.com/FriendsofECCE/ECCE/issues/759), [#696](https://github.com/FriendsofECCE/ECCE/issues/696) | 9.5.0 |
| Organic reaction examples (SN2, Diels–Alder) rerun with orbitals; timing of the same IRCs in ECCE-QM | [#449](https://github.com/FriendsofECCE/ECCE/issues/449), [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | examples |
| Water ice-to-steam MD example, new run | [#626](https://github.com/FriendsofECCE/ECCE/issues/626) | examples |

## Planned, in order

| Item | Issues | Release |
|---|---|---|
| Open tickets: bug fixes, both agents, in order of severity | [#753](https://github.com/FriendsofECCE/ECCE/issues/753), [#719](https://github.com/FriendsofECCE/ECCE/issues/719), [#745](https://github.com/FriendsofECCE/ECCE/issues/745), [#746](https://github.com/FriendsofECCE/ECCE/issues/746), [#747](https://github.com/FriendsofECCE/ECCE/issues/747), [#712](https://github.com/FriendsofECCE/ECCE/issues/712), [#722](https://github.com/FriendsofECCE/ECCE/issues/722), [#737](https://github.com/FriendsofECCE/ECCE/issues/737) | 9.4.7 / 9.5.0 |
| 9.4.7: bug-fix release of the 9.4 line (fixes above marked 9.4.7) | — | 9.4.7 |
| Ensemble table for CREST: grouped by coordination pattern, growing while CREST runs, superpose, new calculation from selected | [#708](https://github.com/FriendsofECCE/ECCE/issues/708) | 9.5.0 |
| ORCA IRC end-point orbitals; Gaussian 16 IRC orbitals | [#751](https://github.com/FriendsofECCE/ECCE/issues/751) | 9.5.x |
| IRC playback with the selected MO following the path (opt-in) | [#757](https://github.com/FriendsofECCE/ECCE/issues/757) | 9.5.x |
| Feature tour: all capabilities with examples, generated as a PDF and a wiki page at every release | [#760](https://github.com/FriendsofECCE/ECCE/issues/760) | 9.5.x |
| CREST QCG with a working xtb; ML potential: vibrations, MD, structure search, step into CP2K/QE | [#758](https://github.com/FriendsofECCE/ECCE/issues/758), [#728](https://github.com/FriendsofECCE/ECCE/issues/728) | 9.5.x |
| Chains that run on their own; GROMACS calculations outside studies; remaining allocation on submission (design first) | [#736](https://github.com/FriendsofECCE/ECCE/issues/736), [#740](https://github.com/FriendsofECCE/ECCE/issues/740), [#737](https://github.com/FriendsofECCE/ECCE/issues/737) | 9.5.x |
| MD: copy back xtc/edr/tpr; annotations from the command line; ranks × threads and memory per rank | [#743](https://github.com/FriendsofECCE/ECCE/issues/743), [#742](https://github.com/FriendsofECCE/ECCE/issues/742), [#739](https://github.com/FriendsofECCE/ECCE/issues/739) | 9.5.x |
| Density difference; Density Profile along a line as electrons per Å; intermolecular-interaction examples | [#726](https://github.com/FriendsofECCE/ECCE/issues/726), [#749](https://github.com/FriendsofECCE/ECCE/issues/749), [#724](https://github.com/FriendsofECCE/ECCE/issues/724) | 9.5.x |
| ECCE-QM: D3(BJ), range-separated hybrids, CIS/TD-DFT | [#453](https://github.com/FriendsofECCE/ECCE/issues/453), [#563](https://github.com/FriendsofECCE/ECCE/issues/563), [#454](https://github.com/FriendsofECCE/ECCE/issues/454) | later |
| Remaining from the earlier agreed order: hand-check findings, Opt+Freq results during frequencies, CP2K requests, per-point orbitals for ORCA/G16 scans, MD playback speed, test fixes, example fixes, Compare spectra, MO Diagram labels, NWChem import, ECCE-QM LiF gradient, spring lab run-through, one job monitor per machine, bond orders, MD analysis and Prepare sources, GROMACS on GPUs, example sets as a package | [#611](https://github.com/FriendsofECCE/ECCE/issues/611), [#602](https://github.com/FriendsofECCE/ECCE/issues/602), [#589](https://github.com/FriendsofECCE/ECCE/issues/589), [#590](https://github.com/FriendsofECCE/ECCE/issues/590), [#591](https://github.com/FriendsofECCE/ECCE/issues/591), [#592](https://github.com/FriendsofECCE/ECCE/issues/592), [#595](https://github.com/FriendsofECCE/ECCE/issues/595), [#549](https://github.com/FriendsofECCE/ECCE/issues/549), [#570](https://github.com/FriendsofECCE/ECCE/issues/570), [#603](https://github.com/FriendsofECCE/ECCE/issues/603), [#610](https://github.com/FriendsofECCE/ECCE/issues/610), [#474](https://github.com/FriendsofECCE/ECCE/issues/474), [#560](https://github.com/FriendsofECCE/ECCE/issues/560), [#561](https://github.com/FriendsofECCE/ECCE/issues/561), [#545](https://github.com/FriendsofECCE/ECCE/issues/545), [#562](https://github.com/FriendsofECCE/ECCE/issues/562), [#542](https://github.com/FriendsofECCE/ECCE/issues/542), [#567](https://github.com/FriendsofECCE/ECCE/issues/567), [#568](https://github.com/FriendsofECCE/ECCE/issues/568), [#564](https://github.com/FriendsofECCE/ECCE/issues/564), [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#577](https://github.com/FriendsofECCE/ECCE/issues/577), [#576](https://github.com/FriendsofECCE/ECCE/issues/576), [#575](https://github.com/FriendsofECCE/ECCE/issues/575), [#483](https://github.com/FriendsofECCE/ECCE/issues/483), [#540](https://github.com/FriendsofECCE/ECCE/issues/540), [#543](https://github.com/FriendsofECCE/ECCE/issues/543), [#526](https://github.com/FriendsofECCE/ECCE/issues/526), [#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#569](https://github.com/FriendsofECCE/ECCE/issues/569) | later |
| Structures: CIF open/save, structures from databases, powder XRD | [#358](https://github.com/FriendsofECCE/ECCE/issues/358), [#586](https://github.com/FriendsofECCE/ECCE/issues/586), [#587](https://github.com/FriendsofECCE/ECCE/issues/587) | later |
| Quantum ESPRESSO NEB, bands and phonons; layer builder; fragment analysis and OPDOS; Duplicate with Final Orbitals for more codes; HDF5 converters for the other codes | [#182](https://github.com/FriendsofECCE/ECCE/issues/182), [#153](https://github.com/FriendsofECCE/ECCE/issues/153), [#357](https://github.com/FriendsofECCE/ECCE/issues/357), [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171), [#407](https://github.com/FriendsofECCE/ECCE/issues/407), [#690](https://github.com/FriendsofECCE/ECCE/issues/690) | later |

**9.4.x** gets bug fixes until 16 November 2026. 9.5.0 has no date.

Please claim an issue before starting; see
[Working alongside others](https://github.com/FriendsofECCE/ECCE/blob/main/CONTRIBUTING.md#working-alongside-others).

## Released: [9.4.6](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.6)

HiDPI screens on Windows (toolbars, icons, Viewer corner buttons, dialogs); Organizer crash for an xTB calculation re-set up for ORCA; Density Map and Profile zoom; Progress box plots label the last step; Launch Info wall time left; no rename or move of a calculation with a running job; Reconnect Selected for an incomplete job; CP2K judged by its final SCF.

## Released: [9.4.5](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.5)

After a network drop with jobs on a password-login cluster, at most one password window per cluster; Cancel leaves the jobs waiting for login; Reconnect never starts a second monitor ([#684](https://github.com/FriendsofECCE/ECCE/issues/684)).

## Released: [9.4.4](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.4)

Windows uses the data folder chosen in Preferences and offers to move the calculations; Windows atom labels; CP2K converged optimisations say so; Viewer Launch Info in one column; long corner text and spin density table layout.

## Released: [9.4.3](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.3)

A compute machine that does not answer no longer blocks ECCE; jobs ended by the queue system are Incomplete with the cause; Tools > Allocations and Remaining on submission; Launch Info Job ID, Cost and Queue state; Re-Parse Outputs and Terminate Selected; Density Profile in the background; Density Map panning and atoms selected beforehand; Dipole Moment from pole to pole; mode composition as a table; argon at four temperatures; ORCA grid and custom solvent; CP2K outer SCF loop.

## Released: [9.4.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.2)

Runs that stop without converging end Unsuccessful; Return in message boxes presses the default button on Linux; Compare Energies with sums of calculations; allocation profiles; request lines per queue; remote Browse in Register Machines; Launch Selected on another machine; Progress box for queued jobs, mode counts and CP2K 2023 optimisations; Density Profile around an atom with progress and Cancel.

## Released: [9.4.1](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.1)

The Viewer no longer hangs on opening on macOS; vibrational spectra no longer keep a Freq. factor from an earlier calculation; Tools > Compare Energies with the ionisation-energy and electron-affinity examples rebuilt around it; ECCE-QM orbitals of every scan and IRC point and CPCM solvent for every run type but Raman; ORCA dispersion setting; frequency stage in the Progress box; spin density as tables; software OpenGL detected and handled; MD example fixes; dates from the data server read in any language setting.

## Released: [9.4.0](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.0)

Orbitals: Density Map and Density Profile, the MO Diagram docked beside them, localised orbitals and the spin density; ECCE-QM transition-state search, IRC, relaxed scans, CPCM solvent for energies and improved virtual orbitals; transition states from two calculations, the IRC Path panel, playback Delay and Loop, initial Hessian options for Gaussian 16 and ORCA; TD-DFT options; vibrational mode composition; example sets by topic, with General Chemistry (94 ECCE-QM calculations and MD of gases, liquids and solids); a notes panel in the Calculation Editor; Launch Selected; one login per compute machine on Linux and macOS; faster first start on Windows.

## Released: [9.3.3](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.3.3) and [8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14)

Bug fixes: GROMACS dodecahedral boxes shown wrapped into the compact cell ([#476](https://github.com/FriendsofECCE/ECCE/issues/476)), Progress plots for minimisation and dynamics ([#477](https://github.com/FriendsofECCE/ECCE/issues/477)); job start date kept on a monitor restart ([#463](https://github.com/FriendsofECCE/ECCE/issues/463)); Builder selections and styles ([#479](https://github.com/FriendsofECCE/ECCE/issues/479)); Gaussian 16 with PCM/CPCM keeps its properties for larger molecules ([#491](https://github.com/FriendsofECCE/ECCE/issues/491)); XML parse errors show line and column again. 8.18.14: a failed job keeps its output and status.

## Released: [9.3.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.3.2)

Bonds are built from atom geometries without bond orders, and Clean reports the orders it assumed; a shorter Build panel with a new periodic-table icon; example calculations in sets, five imported at first start with progress shown; vibration animation without Start and Stop; the Progress box follows relaxed scans point by point; Windows fixes for the spectrum plot, the slider, the Geometry list and the installer pages; Relaxed Scan and IRC playback when the Viewer was open during the run.

## Released: [9.3.1](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.3.1)

Fixes from testing 9.3.0 — Windows jobs on this computer failed and the client was slow on domain-joined computers; Builder clicks stopped selecting after Save; 74 space groups could not be built — and the features finished since: UV-vis spectra from TD-DFT, IRC paths, ORCA relaxed scans with per-point structures and New calculation from this point, Compare spectra, GROMACS per-chain restraints, box centre and centre-of-mass pulling, and the new Manipulator and Measure icons.

## Released: [9.3.0](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.3.0)

GROMACS from preparation to dynamics (proteins, MINFF and ClayFF minerals, the run importer, MD Summary, trajectories, boxes drawn as simulated), CP2K as a new code, the Gaussian 16 relaxed scan, ORCA calculations started from a previous job's orbitals, copying values from property panels, the Classic ECCE toolbar icons as scalable images, every plot on one canvas, and fixes from the 9.3 test round. Gaussian 09 is no longer offered for new calculations.

## Released: [9.2.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.2.2)

Under XWayland with NVIDIA, the molecule no longer jumps to an offset position when the MO panel takes focus ([#360](https://github.com/FriendsofECCE/ECCE/issues/360)); property commands no longer re-centre the view; the Builder column keeps its width and the Log pane stays folded.

## Released: [9.2.1](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.2.1) and [8.18.12](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.12)

The Viewer no longer crashes opening the MOs of larger calculations (ECCE-QM above about 120 basis functions, ORCA above about 245 orbitals): parsed results longer than 2048 bytes per line were cut when stored. def2 basis sets are named correctly for ECCE-QM (9.2.1 only).

## Released: [9.2.0](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.2.0)

Quantum ESPRESSO molecular dynamics, DFT+U and dispersion, and a help page on choosing its settings ([#329](https://github.com/FriendsofECCE/ECCE/issues/329)); GROMACS `.gro` files with their box as the cell, and periodic molecules ([#262](https://github.com/FriendsofECCE/ECCE/issues/262)); metal–π bonds ([#325](https://github.com/FriendsofECCE/ECCE/issues/325)); Builder icons and a periodic-table button ([#323](https://github.com/FriendsofECCE/ECCE/issues/323)); Register Machines checks that a program is the code ([#318](https://github.com/FriendsofECCE/ECCE/issues/318)); the final energy in the Progress box ([#352](https://github.com/FriendsofECCE/ECCE/issues/352)); Builder panes ([#328](https://github.com/FriendsofECCE/ECCE/issues/328)); Wayland fixes ([#311](https://github.com/FriendsofECCE/ECCE/issues/311), [#339](https://github.com/FriendsofECCE/ECCE/issues/339)); on macOS each tool is its own application with the ECCE icon, thumbnails save, and Downloads can be opened ([#344](https://github.com/FriendsofECCE/ECCE/issues/344), [#354](https://github.com/FriendsofECCE/ECCE/issues/354)).

## Released: [9.1.0](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.1.0)

ECCE-QM static polarisabilities and Raman activities with depolarisation ratios, five more basis sets and frequency points computed side by side ([#248](https://github.com/FriendsofECCE/ECCE/issues/248)); the Builder opens Quantum ESPRESSO calculations with the Periodic Builder ([#300](https://github.com/FriendsofECCE/ECCE/issues/300)); resizable Builder tool panes ([#293](https://github.com/FriendsofECCE/ECCE/issues/293)); a start-up splash, message boxes in the desktop's style and Help › Report a Problem; example thumbnails; fixes from the 9.0.1 test round, among them vibration arrows ([#312](https://github.com/FriendsofECCE/ECCE/issues/312)), typing on Wayland ([#311](https://github.com/FriendsofECCE/ECCE/issues/311)) and the macOS icon ([#316](https://github.com/FriendsofECCE/ECCE/issues/316)).

## Released: [9.0.1](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.1)

NWChem MP2 and coupled-cluster again, open-shell CC through TCE ([#297](https://github.com/FriendsofECCE/ECCE/issues/297)); geometry constraints defined in the Builder with an atom-order check, dummy atoms attached at an open site or placed from a selection ([#306](https://github.com/FriendsofECCE/ECCE/issues/306)); ECCE-QM optimises with dummy atoms and constraints ([#309](https://github.com/FriendsofECCE/ECCE/issues/309)); password reset on the user's own data server ([#203](https://github.com/FriendsofECCE/ECCE/issues/203)); example calculations from the first start ([#302](https://github.com/FriendsofECCE/ECCE/issues/302)); MOPAC progress ([#303](https://github.com/FriendsofECCE/ECCE/issues/303)); the element selector ([#304](https://github.com/FriendsofECCE/ECCE/issues/304)); fixes [#296](https://github.com/FriendsofECCE/ECCE/issues/296), [#308](https://github.com/FriendsofECCE/ECCE/issues/308).

## Released: [9.0.0](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.0)

The first release of the 9 series. Partial charges from every scheme the codes provide, for ORCA, Gaussian 16 (with AIM and NBO 6/7), ECCE-QM (Löwdin, CHELPG, Merz–Kollman), NWChem and MOPAC ([#272](https://github.com/FriendsofECCE/ECCE/issues/272)); ECCE-QM 2–3.4 times faster for DFT; example calculations (File › Open Example Calculations); a Ligands folder in the Structure Library; dummy atoms ([#298](https://github.com/FriendsofECCE/ECCE/issues/298)); Progress plots kept after a job and built for older calculations ([#284](https://github.com/FriendsofECCE/ECCE/issues/284)); Preferences › Advanced ([#307](https://github.com/FriendsofECCE/ECCE/issues/307)); account creation on the user's own data server ([#203](https://github.com/FriendsofECCE/ECCE/issues/203)); many fixes from the release test on Linux and Windows.

## Released: [9.0.0-beta.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.0-beta.2)

ECCE-QM geometry optimisation, frequencies, IR intensities and thermochemistry ([#248](https://github.com/FriendsofECCE/ECCE/issues/248)); job progress in the Organizer for ECCE-QM, ORCA, Gaussian, NWChem, MOPAC, Quantum ESPRESSO and GROMACS, including jobs out of contact ([#284](https://github.com/FriendsofECCE/ECCE/issues/284)); thermochemistry and solvation terms for Gaussian and NWChem ([#176](https://github.com/FriendsofECCE/ECCE/issues/176)); grouped Energies panel ([#283](https://github.com/FriendsofECCE/ECCE/issues/283)); Jmol element colours, smoother atoms and new icons ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)); MO diagram fixes and more character tables ([#132](https://github.com/FriendsofECCE/ECCE/issues/132)); Windows fixes for the Builder, focus, redrawing and the installer ([#254](https://github.com/FriendsofECCE/ECCE/issues/254)–[#257](https://github.com/FriendsofECCE/ECCE/issues/257)).

## Released: [8.18.9](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.9), [8.18.10](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.10) and [8.18.11](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.11)

Security fix backported from 9.0: with password login to a compute machine,
the job monitor could send that password to the data server, and such jobs
were not monitored ([#204](https://github.com/FriendsofECCE/ECCE/issues/204), [#138](https://github.com/FriendsofECCE/ECCE/issues/138)).
8.18.10: after Symmetry > Find, the Calculation Editor no longer shows too many atoms and electrons.

8.18.11: NWChem MP2 and coupled-cluster inputs, which 8.x had not generated since 8.12.0; constraints with a fixed atom; vibrations on NWChem's geometry; ORCA and NWChem imports; an Organizer crash on a second close; green-tinted atoms.

## Released: [9.0.0-alpha.9](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.0-alpha.9)

Bug fixes for alpha.8: Windows user names with a space ([#247](https://github.com/FriendsofECCE/ECCE/issues/247)); saving input from Windows to a data server; TLS server chosen at first start; Symmetry > Find showed extra atoms in the Calculation Editor (also in 8.x); the first-start question on Linux; "Use this computer instead…" in the login window; the MO diagram is built only when it is opened.

## Released: [9.0.0-alpha.8](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.0-alpha.8)

The latest preview, released to collect bug reports from the new clients.
The release notes have the details; the previous preview was
[9.0.0-alpha.7](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.0-alpha.7).

- **Windows client** ([#133](https://github.com/FriendsofECCE/ECCE/issues/133)): a per-user MSI installer and a zip, with Perl,
  Python and wxPython included; MOPAC, ORCA and ECCE-QM jobs checked end to
  end on a Windows 10 PC.
- **ECCE-QM**: a built-in Hartree–Fock/DFT engine (RHF/UHF/ROHF; SVWN, PBE,
  B3LYP, PBE0; five basis sets), energies within 2e-6 Eh of ORCA; input
  checks in Verify and a help page for its files.
- **First start** asks "Store data on this computer" or "Connect to a server"
  on every platform ([#240](https://github.com/FriendsofECCE/ECCE/issues/240)).
- **macOS**: Python and wxPython inside ECCE.app; Retina viewer, Terminal and
  relocation fixes; jobs checked end to end on macOS 10.15.
- **Builder**: property displays follow the open panel, with a "Show in
  viewer" switch; Teaching > Diatomics structures; calmer element buttons;
  new tool icons drawn as push buttons.
- **GROMACS** MD studies, experimental ([#106](https://github.com/FriendsofECCE/ECCE/issues/106)).
- **Fixes**: Quantum ESPRESSO periodic builder and job status; ORCA MOs with
  a spherical basis; vibration panel crash ([#244](https://github.com/FriendsofECCE/ECCE/issues/244)); clipped controls on small
  screens; Ball and Stick default and 3 px wireframe ([#227](https://github.com/FriendsofECCE/ECCE/issues/227)).

## Longer term

**After 9.5.0** (larger items, order not yet settled):
1. Workflow templates per field, first redox potentials and battery voltages ([#341](https://github.com/FriendsofECCE/ECCE/issues/341), [#181](https://github.com/FriendsofECCE/ECCE/issues/181)); later an editor for the boxes.
2. HDF5 converters for MOPAC, CP2K, Quantum ESPRESSO, GROMACS, NWChem and ECCE-QM; orbitals and Hessians carried between workflow steps ([#690](https://github.com/FriendsofECCE/ECCE/issues/690)).
3. Quantum ESPRESSO for battery work: NEB barriers ([#182](https://github.com/FriendsofECCE/ECCE/issues/182)), bands, MD and phonons ([#153](https://github.com/FriendsofECCE/ECCE/issues/153)).
4. Periodic Builder: the layer builder ([#357](https://github.com/FriendsofECCE/ECCE/issues/357)).
5. Teaching-lab set-ups: Gaussian 16 scan, QST3, IRC, thermochemistry and Raman; GROMACS umbrella sampling with WHAM; QSAR.
6. Quantitative fragment analysis: fragment calculations in the parent basis, overlap populations and OPDOS ([#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171)).
7. Duplicate with Final Orbitals for more codes ([#407](https://github.com/FriendsofECCE/ECCE/issues/407)); copying numbers to the clipboard ([#408](https://github.com/FriendsofECCE/ECCE/issues/408)); one job monitor per compute machine ([#632](https://github.com/FriendsofECCE/ECCE/issues/632)).

**Later**
- ssh keys in Register Machines ([#245](https://github.com/FriendsofECCE/ECCE/issues/245)).
- ECCE-QM: an analytic Hessian ([#394](https://github.com/FriendsofECCE/ECCE/issues/394)).
- Windows and macOS clients against a central server: a real two-machine test.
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
- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A standalone MO diagram tool.
