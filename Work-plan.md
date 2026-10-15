# Work plan

*Last updated: 2026-10-15.* This page lists what is being worked on now and
the order of what comes next. It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.11](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.11))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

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

**9.1.1**: a hint for rotating in Select mode, which on a Mac trackpad is Ctrl + drag ([#320](https://github.com/FriendsofECCE/ECCE/issues/320)); discoverability of first steps ([#321](https://github.com/FriendsofECCE/ECCE/issues/321)); MO lobes drawn with bands on Wayland ([#322](https://github.com/FriendsofECCE/ECCE/issues/322)); Basis Set Tool on small screens ([#319](https://github.com/FriendsofECCE/ECCE/issues/319)); Register Machines checks that a code path is the code ([#318](https://github.com/FriendsofECCE/ECCE/issues/318)); Builder icons and organometallic attachment ([#323](https://github.com/FriendsofECCE/ECCE/issues/323), [#325](https://github.com/FriendsofECCE/ECCE/issues/325)); Builder panes ([#328](https://github.com/FriendsofECCE/ECCE/issues/328)); dialogs that do not draw typed text or scroll under Wayland, and a Builder pane resize that froze ([#339](https://github.com/FriendsofECCE/ECCE/issues/339), [#332](https://github.com/FriendsofECCE/ECCE/issues/332)); names with spaces ([#333](https://github.com/FriendsofECCE/ECCE/issues/333)); fixes [#336](https://github.com/FriendsofECCE/ECCE/issues/336), [#337](https://github.com/FriendsofECCE/ECCE/issues/337), [#338](https://github.com/FriendsofECCE/ECCE/issues/338).

**9.2.0**, in order
1. NWChem molecular dynamics run end to end (prepare, minimise, equilibrate, dynamics), as the reference for the MD work below.
2. Initial guess from a completed job ([#75](https://github.com/FriendsofECCE/ECCE/issues/75)).
3. GROMACS: reading .gro files with the box as the cell, periodic molecules ([#262](https://github.com/FriendsofECCE/ECCE/issues/262)), what a minimisation shows ([#334](https://github.com/FriendsofECCE/ECCE/issues/334)); preparing a system inside ECCE: proteins with GROMACS's own force fields, then minerals with MINFF ([#241](https://github.com/FriendsofECCE/ECCE/issues/241)). Topologies made elsewhere (e.g. on web services) remain supported.
4. Quantum ESPRESSO: molecular dynamics, DFT+U and dispersion; then CP2K ([#329](https://github.com/FriendsofECCE/ECCE/issues/329)).
5. MO diagrams with fragment orbitals ([#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#301](https://github.com/FriendsofECCE/ECCE/issues/301)).
6. New plots throughout ([#335](https://github.com/FriendsofECCE/ECCE/issues/335)).
7. Workflows: linked computations per field, first redox potentials ([#341](https://github.com/FriendsofECCE/ECCE/issues/341)).
8. ECCE-QM implicit solvation ([#317](https://github.com/FriendsofECCE/ECCE/issues/317)); Details dialogs in C++.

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

- **GROMACS** and **Quantum ESPRESSO/CP2K**: see 9.2.0 above ([#130](https://github.com/FriendsofECCE/ECCE/issues/130)).

## Under consideration

- **Web** ([#249](https://github.com/FriendsofECCE/ECCE/issues/249)): results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) so small calculations need no installation.
- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A standalone MO diagram tool.
