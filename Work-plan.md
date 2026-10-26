# Work plan

*Last updated: 2026-10-26 01:40 (9.4.0 in preparation).* This page lists what is being worked on now and
the order of what comes next. Hand checks waiting to be done: [To test](To-test). It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Done on main since 9.3.3 (for 9.4.0)

ECCE-QM relaxed scans ([#450](https://github.com/FriendsofECCE/ECCE/issues/450)), transition-state search from one structure with frequencies after ([#452](https://github.com/FriendsofECCE/ECCE/issues/452), first stage) and the analytic closed-shell RHF Hessian ([#394](https://github.com/FriendsofECCE/ECCE/issues/394), first stage); TD-DFT options in the ORCA and Gaussian 16 editors, with UV-vis transitions labelled HOMO/LUMO and weighted ([#383](https://github.com/FriendsofECCE/ECCE/issues/383)); transition states from two calculations offered without a switch ([#419](https://github.com/FriendsofECCE/ECCE/issues/419)); MO diagram levels classified by their own overlap population ([#458](https://github.com/FriendsofECCE/ECCE/issues/458)); electron density and orbital contour maps on a plane ([#215](https://github.com/FriendsofECCE/ECCE/issues/215)); the Calculation Editor reports constraints and scans for every run type ([#456](https://github.com/FriendsofECCE/ECCE/issues/456), [#461](https://github.com/FriendsofECCE/ECCE/issues/461)); the transition-state atom mapping no longer needs a Save ([#464](https://github.com/FriendsofECCE/ECCE/issues/464)), and TS Search warns about end points at another level or a straight path that cannot bend ([#468](https://github.com/FriendsofECCE/ECCE/issues/468)); GROMACS: ensemble choice, time axis and running average on MD plots ([#478](https://github.com/FriendsofECCE/ECCE/issues/478), [#480](https://github.com/FriendsofECCE/ECCE/issues/480)); density map fixes and Help pages ([#472](https://github.com/FriendsofECCE/ECCE/issues/472)); Bond button ([#462](https://github.com/FriendsofECCE/ECCE/issues/462)).

## In progress now (updated 2026-10-25)

| What | Who | Branch | Issue |
|---|---|---|---|
| ORCA: initial Hessian from a previous calculation, Find Minimum / Transition state; narrower Gaussian 16 Runtype Details | Claude | `wip/557-orca` | [#557](https://github.com/FriendsofECCE/ECCE/issues/557) |
| General Chemistry ECCE-QM examples: atoms, ionisation energies and electron affinities, Koopmans' theorem, diatomics, polar bonds, VSEPR, resonance | Claude | `wip/559-genchem-qm` | [#559](https://github.com/FriendsofECCE/ECCE/issues/559) |

Already on main since 9.3.3: example sets Organic Chemistry and Spectroscopy, shipped already read in ([#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#485](https://github.com/FriendsofECCE/ECCE/issues/485), [#448](https://github.com/FriendsofECCE/ECCE/issues/448)); vibration mode composition ([#486](https://github.com/FriendsofECCE/ECCE/issues/486), first stage); localised orbitals stay selected in the MOs panel ([#533](https://github.com/FriendsofECCE/ECCE/issues/533)); Relaxed Scan no longer listed for Gaussian 16 optimisations; fixed-size 3D viewer labels; ECCE-QM IRC run type, IRC Path row selection and Graph/Table choice ([#452](https://github.com/FriendsofECCE/ECCE/issues/452)); Å, Löwdin and Hückel written properly, units on viewer labels ([#539](https://github.com/FriendsofECCE/ECCE/issues/539)); Structure Library Polyoxometalates folder ([#405](https://github.com/FriendsofECCE/ECCE/issues/405)); larger 3D viewer labels ([#538](https://github.com/FriendsofECCE/ECCE/issues/538)); Density Profile; the constraints/scan line only for run types that use it ([#502](https://github.com/FriendsofECCE/ECCE/issues/502)), one short line per straight-path problem in TS from two calculations ([#503](https://github.com/FriendsofECCE/ECCE/issues/503)), grompp messages naming the editor's tab and field ([#527](https://github.com/FriendsofECCE/ECCE/issues/527)). Also: IRC structures for the ORCA examples and the TD-DFT trace ([#535](https://github.com/FriendsofECCE/ECCE/issues/535), [#521](https://github.com/FriendsofECCE/ECCE/issues/521)); ECCE-QM constraints test and TS search ([#500](https://github.com/FriendsofECCE/ECCE/issues/500), [#509](https://github.com/FriendsofECCE/ECCE/issues/509)); docked panels on small screens, Density Map levels and MO Diagram text ([#510](https://github.com/FriendsofECCE/ECCE/issues/510), [#532](https://github.com/FriendsofECCE/ECCE/issues/532), [#536](https://github.com/FriendsofECCE/ECCE/issues/536)); example tests, MOPAC import and backfill ([#534](https://github.com/FriendsofECCE/ECCE/issues/534), [#531](https://github.com/FriendsofECCE/ECCE/issues/531), [#525](https://github.com/FriendsofECCE/ECCE/issues/525)). Also: initial Hessian options for Gaussian 16 and ORCA ([#537](https://github.com/FriendsofECCE/ECCE/issues/537)); a notes panel above the Calculation Editor's log ([#461](https://github.com/FriendsofECCE/ECCE/issues/461)); force convergence plot in the Progress box ([#530](https://github.com/FriendsofECCE/ECCE/issues/530)); Measure toolbar shown by default and measurement labels on top; Density Map levels continuous, nodes drawn, folding controls. Also: Spectroscopy set adds cis-[Co(en)₂Cl(OSO₃)] ([#485](https://github.com/FriendsofECCE/ECCE/issues/485)); ECCE-QM improved virtual orbitals (IVO); open-shell localised orbitals and the Localised orbitals box ([#533](https://github.com/FriendsofECCE/ECCE/issues/533)); Density Profile axes, zoom and layout; MO Diagram stays docked beside Density Map and Density Profile. Also: playback Delay (ms) and Loop in IRC Path, Relaxed Scan and Geometry Trace, IRC energies in kJ/mol ([#547](https://github.com/FriendsofECCE/ECCE/issues/547), [#548](https://github.com/FriendsofECCE/ECCE/issues/548)); Density Map contours shaded by |ψ|, a default plane for atoms and diatomics, visible node lines, Shift+wheel zooms the y axis of every plot ([#550](https://github.com/FriendsofECCE/ECCE/issues/550), [#551](https://github.com/FriendsofECCE/ECCE/issues/551)); localised orbitals in energy order and sortable, under Runtype Details; the spin density's singly occupied orbitals and spin populations; a warning for ECCE-QM solvent with geometry or frequency runs ([#554](https://github.com/FriendsofECCE/ECCE/issues/554), [#555](https://github.com/FriendsofECCE/ECCE/issues/555), [#556](https://github.com/FriendsofECCE/ECCE/issues/556)); NaCl dissolving redone ([#561](https://github.com/FriendsofECCE/ECCE/issues/561)). Also: ECCE-QM CPCM solvation for single points; IRC stop rule and playback ([#452](https://github.com/FriendsofECCE/ECCE/issues/452)); ECCE-QM spin density and atom levels named 1s, 2s, 2p; example tree with topics; torsion scans in the Organic set; General Chemistry MD set with speed distributions and displacement plots; faster first start on Windows ([#522](https://github.com/FriendsofECCE/ECCE/issues/522), [#444](https://github.com/FriendsofECCE/ECCE/issues/444)); NaCl example's displacement plot ([#544](https://github.com/FriendsofECCE/ECCE/issues/544)).

**Agreed order (2026-10-25).** Sizes: S small, M medium, L large. Each phase keeps one large item moving while small ones are done around it; new bugs from testing go into the next bug-swat.

*For 9.4.0 (order of 2026-10-25 23:50; finished items are listed under Done on main):*
1. Fixes from the second test round (in progress above); then ORCA Hessian from a checkpoint and Find Minimum/TS, narrower G16 Runtype Details ([#557](https://github.com/FriendsofECCE/ECCE/issues/557)), NWChem methane progress ([#558](https://github.com/FriendsofECCE/ECCE/issues/558)) — S each
2. General Chemistry ECCE-QM examples: atoms, ionisation energies and electron affinities, Koopmans' theorem, diatomics, polar bonds, VSEPR, resonance ([#559](https://github.com/FriendsofECCE/ECCE/issues/559)) — S
3. Release 9.4.0, with a screenshot of each new feature in the notes

*After 9.4.0, in order (2026-10-25), one item at a time:*
1. ECCE-QM solvation for optimisations and frequencies: analytic CPCM gradients ([#317](https://github.com/FriendsofECCE/ECCE/issues/317)) — M
2. Bug fixes: General Chemistry MD examples ([#560](https://github.com/FriendsofECCE/ECCE/issues/560)), NaCl dissolving redone ([#561](https://github.com/FriendsofECCE/ECCE/issues/561)), slow import of long MD logs ([#545](https://github.com/FriendsofECCE/ECCE/issues/545)), Compare spectra ([#562](https://github.com/FriendsofECCE/ECCE/issues/562)), MO Diagram label overprint ([#542](https://github.com/FriendsofECCE/ECCE/issues/542)), NWChem import with a library basis ([#567](https://github.com/FriendsofECCE/ECCE/issues/567)) — S each; spring QM lab run through in ECCE with Gaussian 16 and ORCA ([#564](https://github.com/FriendsofECCE/ECCE/issues/564)) — M
3. Renderer-aware viewer: software OpenGL detected and drawn safely, smooth fixed-size labels on hardware renderers ([#566](https://github.com/FriendsofECCE/ECCE/issues/566)) — M
4. Several allocations on one compute machine ([#541](https://github.com/FriendsofECCE/ECCE/issues/541)) — M
5. ECCE-QM: range-separated hybrid functionals ([#563](https://github.com/FriendsofECCE/ECCE/issues/563)); hybrids — pick an atom, see its localised orbitals ([#533](https://github.com/FriendsofECCE/ECCE/issues/533)) — M each
6. MD: radial distribution functions and coordination numbers ([#483](https://github.com/FriendsofECCE/ECCE/issues/483)), then topologies for small molecules ([#540](https://github.com/FriendsofECCE/ECCE/issues/540)), boxes of molecules and ice ([#543](https://github.com/FriendsofECCE/ECCE/issues/543)), GROMACS on GPUs ([#526](https://github.com/FriendsofECCE/ECCE/issues/526)), umbrella sampling — M each
7. Organic set in ECCE-QM: benzene, Diels–Alder, SN2, SN1, E1, E2 ([#447](https://github.com/FriendsofECCE/ECCE/issues/447), [#449](https://github.com/FriendsofECCE/ECCE/issues/449)) — L, mostly computing

*Later:* natural transition orbitals, CIS/TD-DFT in ECCE-QM ([#454](https://github.com/FriendsofECCE/ECCE/issues/454)), full CI and MP2 for small molecules, Slater-type orbitals for atoms, D3(BJ) ([#453](https://github.com/FriendsofECCE/ECCE/issues/453)), Computational showcase set, rate constants ([#330](https://github.com/FriendsofECCE/ECCE/issues/330)), Windows: one connection per compute machine ([#546](https://github.com/FriendsofECCE/ECCE/issues/546)), GROMACS rerun viewer ([#528](https://github.com/FriendsofECCE/ECCE/issues/528)), electric fields ([#484](https://github.com/FriendsofECCE/ECCE/issues/484)), docking ([#455](https://github.com/FriendsofECCE/ECCE/issues/455)), code packs ([#475](https://github.com/FriendsofECCE/ECCE/issues/475)), Structure Library ([#405](https://github.com/FriendsofECCE/ECCE/issues/405)), vibrational PED ([#486](https://github.com/FriendsofECCE/ECCE/issues/486)), smooth rotation for large systems ([#420](https://github.com/FriendsofECCE/ECCE/issues/420)).

**Middle term:** code packs, so that a code can be added or removed by installing a folder of files, from GitHub or a zip, from inside ECCE, with Gaussian 16 and the older Gaussian versions provided that way; after docking and the guided tours ([#475](https://github.com/FriendsofECCE/ECCE/issues/475)); Geometry Constraints as a Builder tool panel ([#381](https://github.com/FriendsofECCE/ECCE/issues/381)); the Builder's new periodic table, opt-in until it works with the keyboard ([#222](https://github.com/FriendsofECCE/ECCE/issues/222)).

**Claimed, issues filed when started:** GROMACS umbrella sampling (windows from the pull trajectory, WHAM); then CP2K — installed basis sets and potentials, CELL_OPT and MD, a first-calculation walk-through, a cluster run.

Please claim an issue before starting; see
[Working alongside others](https://github.com/FriendsofECCE/ECCE/blob/main/CONTRIBUTING.md#working-alongside-others).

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

**Order of work:** support for the codes first, then the MO diagram work, then new functionality.

**9.4.0**, in order
1. Gaps for a quantum-chemistry teaching lab: transition states with QST3, IRC checks; the relaxed scan for ORCA.
2. Geometry Constraints as a docked Builder panel ([#406](https://github.com/FriendsofECCE/ECCE/issues/406)); starting from a previous job's orbitals for Gaussian 16, NWChem and ECCE-QM, then MOPAC and CP2K ([#407](https://github.com/FriendsofECCE/ECCE/issues/407)); copying from tables ([#408](https://github.com/FriendsofECCE/ECCE/issues/408)); a pass over all help pages ([#403](https://github.com/FriendsofECCE/ECCE/issues/403)).
3. Quantum ESPRESSO for battery work: magnetic moments and Löwdin charges, NEB barriers ([#182](https://github.com/FriendsofECCE/ECCE/issues/182)), DOS/PDOS and band structures, then phonons ([#153](https://github.com/FriendsofECCE/ECCE/issues/153)); the multi-step jobs these need.
4. CP2K ([#329](https://github.com/FriendsofECCE/ECCE/issues/329)).

**After that**
1. Quantitative fragment analysis: fragment calculations in the parent basis, overlap populations and OPDOS ([#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171)).
2. New plots throughout ([#335](https://github.com/FriendsofECCE/ECCE/issues/335)).
3. Workflows: linked computations per field, first redox potentials and battery voltages ([#341](https://github.com/FriendsofECCE/ECCE/issues/341), [#181](https://github.com/FriendsofECCE/ECCE/issues/181)).
4. ECCE-QM implicit solvation ([#317](https://github.com/FriendsofECCE/ECCE/issues/317)); Details dialogs in C++.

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

- **GROMACS** and **Quantum ESPRESSO/CP2K**: see 9.3.0 and 9.4.0 above ([#130](https://github.com/FriendsofECCE/ECCE/issues/130)).

## Under consideration

- **Web** ([#249](https://github.com/FriendsofECCE/ECCE/issues/249)): results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) so small calculations need no installation.
- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A standalone MO diagram tool.
