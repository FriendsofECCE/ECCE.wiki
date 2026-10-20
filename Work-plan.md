# Work plan

*Last updated: 2026-10-19 (9.2.2).* This page lists what is being worked on now and
the order of what comes next. It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.12](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.12))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## In progress now (updated 2026-10-20)

| What | Who | Branch | Issue |
|---|---|---|---|
| GROMACS trajectory in the Builder (frames capped) — done, on main | Andy / Claude | main | [#373](https://github.com/FriendsofECCE/ECCE/issues/373) |
| GROMACS: Dynamics continues from Equilibrate by default — done, on main | Andy / Claude | main | [#374](https://github.com/FriendsofECCE/ECCE/issues/374) |
| NWChem MD walk-through as a regression test — done, on main | Andy / Claude | main | [#380](https://github.com/FriendsofECCE/ECCE/issues/380) |
| GROMACS run importer (File > Import GROMACS Run...) and the protein example from a real run — done, on main; Windows check open | Andy / Claude | main | [#375](https://github.com/FriendsofECCE/ECCE/issues/375) |
| 9.3 release | Andy | main | — |
| Builder plots open on energy — done, on main | Andy / Claude | main | [#376](https://github.com/FriendsofECCE/ECCE/issues/376) |
| First start registers every code on the PATH — done, on main | Andy / Claude | main | [#377](https://github.com/FriendsofECCE/ECCE/issues/377) |
| QE walk-through Theory window — investigated, parked | Andy / Claude | wip/378-qe-theory | [#378](https://github.com/FriendsofECCE/ECCE/issues/378) |
| Accessibility-bus wait; apps-suite own D-Bus | Andy / Claude | — | [#372](https://github.com/FriendsofECCE/ECCE/issues/372) |
| Broker file lost during parallel launch tests — done, on main | Andy / Claude | main | [#382](https://github.com/FriendsofECCE/ECCE/issues/382) |
| MOs panel compact on laptops — done, on main | Andy / Claude | main | [#379](https://github.com/FriendsofECCE/ECCE/issues/379) |

| Windows test findings: example import hang, slow launch, swallowed clicks, dotted arrow, 150 % scale | Andy / Claude | — | [#386](https://github.com/FriendsofECCE/ECCE/issues/386) [#387](https://github.com/FriendsofECCE/ECCE/issues/387) [#388](https://github.com/FriendsofECCE/ECCE/issues/388) [#389](https://github.com/FriendsofECCE/ECCE/issues/389) [#391](https://github.com/FriendsofECCE/ECCE/issues/391) |
| UV-vis from TD-DFT: editor options, parsing, broadened plot | Andy / Claude | — | [#383](https://github.com/FriendsofECCE/ECCE/issues/383) |

**Middle term:** Geometry Constraints as a Builder tool panel ([#381](https://github.com/FriendsofECCE/ECCE/issues/381)).

**Next, in this order** (claimed; issues filed when started): teaching features — spectrum export (.csv), relaxed scans (G16, ORCA) with plot, QST2/QST3 input, IRC path plot, GROMACS umbrella sampling (pull, windows, WHAM); then CP2K — installed basis sets and potentials, CELL_OPT and MD, a first-calculation walk-through, a cluster run.

Please claim an issue before starting; see
[Working alongside others](https://github.com/FriendsofECCE/ECCE/blob/main/CONTRIBUTING.md#working-alongside-others).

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

**9.3.0**: GROMACS from start to finish
1. Preparing a system inside ECCE: proteins with GROMACS's own force fields (`pdb2gmx`), then minerals with MINFF ([#241](https://github.com/FriendsofECCE/ECCE/issues/241)), then small molecules with AmberTools. Topologies made elsewhere remain supported.
2. What a minimisation and a dynamics run show: plots and the trajectory ([#334](https://github.com/FriendsofECCE/ECCE/issues/334), [#336](https://github.com/FriendsofECCE/ECCE/issues/336)).
3. Initial guess from a completed job ([#75](https://github.com/FriendsofECCE/ECCE/issues/75)).
4. Quantum ESPRESSO: a full Verify and automatic k-points and cutoff ([#349](https://github.com/FriendsofECCE/ECCE/issues/349)).
5. A contour map of the electron density in a plane ([#215](https://github.com/FriendsofECCE/ECCE/issues/215)); ECCE-QM basis menu grouped (STO-3G, Pople, Dunning, Karlsruhe) with def2-TZVP.
6. Windows that fit small screens ([#337](https://github.com/FriendsofECCE/ECCE/issues/337), [#351](https://github.com/FriendsofECCE/ECCE/issues/351)); no Basis Set box for MOPAC and Quantum ESPRESSO ([#348](https://github.com/FriendsofECCE/ECCE/issues/348)).
7. Periodic Builder: a layer builder for stacked layers with interlayer ions and water ([#357](https://github.com/FriendsofECCE/ECCE/issues/357)); GROMACS run settings (index groups, position restraints, pressure coupling, extra .mdp lines); fixes from testing, among them a crash when a GROMACS Equilibrate task is selected.
8. The MO diagram as an explanation of the calculation: an extended Hückel fragment diagram (the textbook model) with the calculation's own orbitals beside it, a line saying how well the two agree, and a ligand-field view for complexes ([#301](https://github.com/FriendsofECCE/ECCE/issues/301)). It stays marked experimental.

**9.4.0**, in order
1. Gaps for a quantum-chemistry teaching lab: relaxed scans with an energy plot, transition states with QST3, IRC checks.
2. Quantum ESPRESSO for battery work: magnetic moments and Löwdin charges, NEB barriers ([#182](https://github.com/FriendsofECCE/ECCE/issues/182)), DOS/PDOS and band structures, then phonons ([#153](https://github.com/FriendsofECCE/ECCE/issues/153)); the multi-step jobs these need.
3. CP2K ([#329](https://github.com/FriendsofECCE/ECCE/issues/329)).

**After that**
1. NWChem molecular dynamics run end to end, as a reference for the MD work.
2. Quantitative fragment analysis: fragment calculations in the parent basis, overlap populations and OPDOS ([#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171)).
3. New plots throughout ([#335](https://github.com/FriendsofECCE/ECCE/issues/335)).
4. Workflows: linked computations per field, first redox potentials and battery voltages ([#341](https://github.com/FriendsofECCE/ECCE/issues/341), [#181](https://github.com/FriendsofECCE/ECCE/issues/181)).
5. ECCE-QM implicit solvation ([#317](https://github.com/FriendsofECCE/ECCE/issues/317)); Details dialogs in C++.

**Later**
- ssh keys in Register Machines ([#245](https://github.com/FriendsofECCE/ECCE/issues/245)).
- ECCE-QM: an analytic Hessian.
- Windows and macOS clients against a central server: a real two-machine test.
- Site configuration from the server ([#192](https://github.com/FriendsofECCE/ECCE/issues/192)); local broker with a remote data server ([#246](https://github.com/FriendsofECCE/ECCE/issues/246)).
- Look ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)); help screenshots ([#219](https://github.com/FriendsofECCE/ECCE/issues/219), [#12](https://github.com/FriendsofECCE/ECCE/issues/12)); a reference manual as a PDF with each release.
- Vibrational spectra ([#173](https://github.com/FriendsofECCE/ECCE/issues/173)), contour maps ([#215](https://github.com/FriendsofECCE/ECCE/issues/215)).
- TLS follow-ups ([#236](https://github.com/FriendsofECCE/ECCE/issues/236)), the ssh transport checklist ([#204](https://github.com/FriendsofECCE/ECCE/issues/204)), NWChem basis names ([#118](https://github.com/FriendsofECCE/ECCE/issues/118)), the basis library in server mode ([#119](https://github.com/FriendsofECCE/ECCE/issues/119)), removing the vendored SGI Open Inventor ([#166](https://github.com/FriendsofECCE/ECCE/issues/166)).

## Alongside, when there is room

- **macOS** ([#133](https://github.com/FriendsofECCE/ECCE/issues/133)): use of the apps on real Macs, including older
  hardware.
- **Quantum ESPRESSO**: energy plot of the geometry trace, valence electron
  count in the Calculation Editor, bond lengths of added hydrogens.
- **Bond visibility** ([#227](https://github.com/FriendsofECCE/ECCE/issues/227)), together with the look of the
  program ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)).

## Codes planned

- **GROMACS** and **Quantum ESPRESSO/CP2K**: see 9.3.0 and 9.4.0 above ([#130](https://github.com/FriendsofECCE/ECCE/issues/130)).

## Under consideration

- **Web** ([#249](https://github.com/FriendsofECCE/ECCE/issues/249)): results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) so small calculations need no installation.
- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A standalone MO diagram tool.
