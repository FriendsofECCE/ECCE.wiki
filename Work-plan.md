# Work plan

*Last updated: 2026-10-30 16:20 CET.* This page lists what is being worked on now and
the order of what comes next. Hand checks waiting to be done: [To test](To-test). It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Done on main since 9.4.5

C++ symmetry helpers and periodic group tables, opt-in with ECCE_CXX_SYMMETRY=1 ([#673](https://github.com/FriendsofECCE/ECCE/pull/673)).

The HDF5 results file: `ecce-results` and `results.h5`, built on every platform ([Results file format](Results-file-format)).

`ecce-launch`: launch Ready calculations from the command line ([#687](https://github.com/FriendsofECCE/ECCE/issues/687)). `ecce-terminate`: terminate running calculations from the command line, with a reason ([#695](https://github.com/FriendsofECCE/ECCE/issues/695)). After a network drop, at most one password window per cluster ([#684](https://github.com/FriendsofECCE/ECCE/issues/684); also in 9.4.5). New README screenshots. Workflow joins and links from a scan point, with the SN2 example ([#674](https://github.com/FriendsofECCE/ECCE/issues/674)); Gaussian 16 IRC settings ([#688](https://github.com/FriendsofECCE/ECCE/issues/688)). Right-click Reconnect Selected works for an incomplete job ([#689](https://github.com/FriendsofECCE/ECCE/issues/689); also for 9.4.6). A CP2K run is judged by its final SCF, so early SCF failures in an optimisation no longer mark it Incomplete ([#691](https://github.com/FriendsofECCE/ECCE/issues/691); also for 9.4.6). Launch Info shows the wall time left for a running job ([#711](https://github.com/FriendsofECCE/ECCE/issues/711); also for 9.4.6). A calculation with a running job cannot be renamed or moved ([#700](https://github.com/FriendsofECCE/ECCE/issues/700); also for 9.4.6). Progress box plots label the last cycle or step ([#713](https://github.com/FriendsofECCE/ECCE/issues/713)).

## In progress now (updated 2026-10-30 09:00 CET)

On main since 9.4.5, for 9.5.0:
1. xtb (GFN2-xTB) as a code ([#362](https://github.com/FriendsofECCE/ECCE/issues/362)), including import of xtb runs made outside ECCE and a Getting Started example.
2. The HDF5 results file (`ecce-results`, `results.h5`) with converters for Molden, Gaussian `.fchk` and ORCA `.hess`; format: [Results file format](Results-file-format). Converters for the other codes: [#690](https://github.com/FriendsofECCE/ECCE/issues/690).
3. Workflows ([#341](https://github.com/FriendsofECCE/ECCE/issues/341)): File > New Workflow, branches, the new-step dialog, Launch Ready Steps, joins into QST2/QST3 or NEB-TS, links from a scan point, and an Examples/Workflows set (hydrated Na⁺ in three arrangements; SN2 Cl⁻ + CH₃Br). Open: findings from the first hand test ([#674](https://github.com/FriendsofECCE/ECCE/issues/674)).

**9.5.0 waits until all of these are in; it has no date** (2026-10-29). One item at a time, in this order:
1. HiDPI screens on Windows ([#670](https://github.com/FriendsofECCE/ECCE/issues/670)), also for 9.4.x (as 9.4.6) (in progress)
2. Na⁺ in water as a workflow: xtb, gas-phase Opt+Freq, then in water with the gas-phase Hessian (partly done)
3. CREST as a code: set-up in the Calculation Editor and in Register Machines ([#682](https://github.com/FriendsofECCE/ECCE/issues/682))
4. Rate constants: transition-state theory with Wigner and Eckart tunnelling from the reactant, TS and product calculations ([#330](https://github.com/FriendsofECCE/ECCE/issues/330))


**9.4.x** gets bug fixes until 16 November 2026.

Smaller items around them: noble gases as solvents in Prepare ([#663](https://github.com/FriendsofECCE/ECCE/issues/663)), decane diffusion example re-run ([#665](https://github.com/FriendsofECCE/ECCE/issues/665)), select atoms within a distance ([#662](https://github.com/FriendsofECCE/ECCE/issues/662)), viewer text scaling on Linux and Windows HiDPI screens ([#670](https://github.com/FriendsofECCE/ECCE/issues/670)), the water ice-to-steam example ([#626](https://github.com/FriendsofECCE/ECCE/issues/626)).

**Agreed order (2026-10-25).** Sizes: S small, M medium, L large. Each phase keeps one large item moving while small ones are done around it; new bugs from testing go into the next bug-swat.

*For 9.5.0 and after, in order (2026-10-26), one item at a time:*
1. Left from the 9.4.2 list (#611 and #612 shipped in 9.4.2; the rest is still open), in this order (Andy 2026-10-27): the rest of the 9.4.1 hand-check findings: boxes around selection descriptions, XC in the summary, ECCE-QM Hessian progress, real/imaginary count for every code ([#611](https://github.com/FriendsofECCE/ECCE/issues/611)) — S–M; Compare Energies with sums of calculations, E/E+ZPE/H/G, solvation energy and rounding ([#612](https://github.com/FriendsofECCE/ECCE/issues/612)) — M; ECCE-QM range-separated hybrid functionals ([#563](https://github.com/FriendsofECCE/ECCE/issues/563)) — M; Opt+Freq results during the frequency stage ([#602](https://github.com/FriendsofECCE/ECCE/issues/602)); CP2K/ORCA requests from the wishlist ([#589](https://github.com/FriendsofECCE/ECCE/issues/589)–[#595](https://github.com/FriendsofECCE/ECCE/issues/595)); label font setting, System by default, DejaVu Sans and others; software renderers keep the fixed 9×15 labels ([#566](https://github.com/FriendsofECCE/ECCE/issues/566) step 3); ORCA and Gaussian 16 orbitals per scan/IRC point ([#549](https://github.com/FriendsofECCE/ECCE/issues/549)); MD playback speed ([#570](https://github.com/FriendsofECCE/ECCE/issues/570)); test fixes ([#603](https://github.com/FriendsofECCE/ECCE/issues/603), [#610](https://github.com/FriendsofECCE/ECCE/issues/610), [#474](https://github.com/FriendsofECCE/ECCE/issues/474)); bug fixes: General Chemistry MD examples ([#560](https://github.com/FriendsofECCE/ECCE/issues/560)), NaCl dissolving ([#561](https://github.com/FriendsofECCE/ECCE/issues/561)), slow import of long MD logs ([#545](https://github.com/FriendsofECCE/ECCE/issues/545)), Compare spectra ([#562](https://github.com/FriendsofECCE/ECCE/issues/562)), MO Diagram label overprint ([#542](https://github.com/FriendsofECCE/ECCE/issues/542)), NWChem import with a library basis ([#567](https://github.com/FriendsofECCE/ECCE/issues/567)), ECCE-QM LiF gradient ([#568](https://github.com/FriendsofECCE/ECCE/issues/568)) — S each; spring QM lab run through in ECCE with Gaussian 16 and ORCA ([#564](https://github.com/FriendsofECCE/ECCE/issues/564)) — M
2. One job monitor per compute machine: fewer scheduler queries and ssh sessions ([#632](https://github.com/FriendsofECCE/ECCE/issues/632)) — M
3. xtb (GFN2-xTB) as a code: full registration like ORCA and MOPAC, orbitals from its Molden file so its results get MO diagrams ([#362](https://github.com/FriendsofECCE/ECCE/issues/362)) — L
4. General Chemistry: Resonance structures topic ([#577](https://github.com/FriendsofECCE/ECCE/issues/577)), bond orders ([#576](https://github.com/FriendsofECCE/ECCE/issues/576)), open-shell localised orbitals ([#575](https://github.com/FriendsofECCE/ECCE/issues/575)) — S–M each
5. MD: radial distribution functions and coordination numbers ([#483](https://github.com/FriendsofECCE/ECCE/issues/483)), then topologies for small molecules ([#540](https://github.com/FriendsofECCE/ECCE/issues/540)), boxes of molecules and ice ([#543](https://github.com/FriendsofECCE/ECCE/issues/543)), GROMACS on GPUs ([#526](https://github.com/FriendsofECCE/ECCE/issues/526)), umbrella sampling — M each
6. Organic set in ECCE-QM: benzene, Diels–Alder, SN2, SN1, E1, E2 ([#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#449](https://github.com/FriendsofECCE/ECCE/issues/449)) — L, mostly computing
7. Example sets as a separate package; the client ships only Getting Started ([#569](https://github.com/FriendsofECCE/ECCE/issues/569)) — M

*Structures and diffraction (after 9.4.1, in this order):* open and save CIF files ([#358](https://github.com/FriendsofECCE/ECCE/issues/358)), get a structure from COD, AMCSD, RCSB PDB or PubChem ([#586](https://github.com/FriendsofECCE/ECCE/issues/586)), calculated powder XRD pattern compared with a measured one ([#587](https://github.com/FriendsofECCE/ECCE/issues/587)).

*Later:* natural transition orbitals, CIS/TD-DFT in ECCE-QM ([#454](https://github.com/FriendsofECCE/ECCE/issues/454)), full CI and MP2 for small molecules, Slater-type orbitals for atoms, D3(BJ) ([#453](https://github.com/FriendsofECCE/ECCE/issues/453)), Computational showcase set, rate constants ([#330](https://github.com/FriendsofECCE/ECCE/issues/330)), Windows: one connection per compute machine ([#546](https://github.com/FriendsofECCE/ECCE/issues/546)), GROMACS rerun viewer ([#528](https://github.com/FriendsofECCE/ECCE/issues/528)), electric fields ([#484](https://github.com/FriendsofECCE/ECCE/issues/484)), docking ([#455](https://github.com/FriendsofECCE/ECCE/issues/455)), code packs ([#475](https://github.com/FriendsofECCE/ECCE/issues/475)), Structure Library ([#405](https://github.com/FriendsofECCE/ECCE/issues/405)), vibrational PED ([#486](https://github.com/FriendsofECCE/ECCE/issues/486)), smooth rotation for large systems ([#420](https://github.com/FriendsofECCE/ECCE/issues/420)).

**Middle term:** code packs, so that a code can be added or removed by installing a folder of files, from GitHub or a zip, from inside ECCE, with Gaussian 16 and the older Gaussian versions provided that way; after docking and the guided tours ([#475](https://github.com/FriendsofECCE/ECCE/issues/475)); Geometry Constraints as a Builder tool panel ([#381](https://github.com/FriendsofECCE/ECCE/issues/381)); the Builder's new periodic table, opt-in until it works with the keyboard ([#222](https://github.com/FriendsofECCE/ECCE/issues/222)).

**Claimed, issues filed when started:** GROMACS umbrella sampling (windows from the pull trajectory, WHAM); then CP2K — installed basis sets and potentials, CELL_OPT and MD, a first-calculation walk-through, a cluster run.

Please claim an issue before starting; see
[Working alongside others](https://github.com/FriendsofECCE/ECCE/blob/main/CONTRIBUTING.md#working-alongside-others).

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

## Next, in order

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

- **CREST** ([#682](https://github.com/FriendsofECCE/ECCE/issues/682)), for 9.5.0. GROMACS, Quantum ESPRESSO and CP2K are registered and experimental ([#130](https://github.com/FriendsofECCE/ECCE/issues/130)).

## Under consideration

- **Web** ([#249](https://github.com/FriendsofECCE/ECCE/issues/249)): results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) so small calculations need no installation.
- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A standalone MO diagram tool.
