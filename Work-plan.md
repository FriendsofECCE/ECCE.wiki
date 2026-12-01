# Work plan

*Last updated: 2026-12-01 01:40 CET.* What is being worked on now and the order of what comes next. Hand checks waiting to be done: [To test](To-test). The [issue tracker](https://github.com/FriendsofECCE/ECCE/issues) has the details of each item. There are no dates; the order is the order of work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14)) receives bug fixes only. **9.4.x** (latest [v9.4.16](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.16), 2026-11-13; 9.5.x latest [v9.5.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.5.2), 2026-11-13) is the long-term-support line for teaching: it gets bug fixes until summer 2027. Everything else goes to **9.6.x** (latest [v9.6.1](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.6.1), 2026-11-27), released from `main`.

## 9.6.1 released; what is next

9.6.1 was tagged on 2026-11-27 (commit `1d815fb15`) and released with Linux, Windows and macOS packages; see [Release 9.6.1](Release-9.6.1) for what is in it. It is a bug-fix release for 9.6.0: work lost by an untracked Generate Bonds (#1308, present in every released version of ECCE and a backport candidate for 9.4.x and 8.x) and by a Builder wrongly marked modified when another tab opened a calculation (#1307), the docking search box that could hold no receptor atoms (#1296), the Organizer tree's lost drag, the SSH folder listing off the window's thread (#1220), Vina poses in the Viewer (#1293), carbon monoxide's bond order in Clean (#1292), the Calculation Editor on a 768-pixel screen (#189), the Windows fixes (#1284, #1285, #1287, #1289), and the test and release-round guards (#1279, #1301, #1309, #1322). The hand checks it needs are on [To test](To-test). Still open from it: the window's close button can quit without asking with a tool tab selected (#1291) — 9.6.1 adds logging for it (`ECCE close:` in the terminal), not a fix.

Next, in order:

1. **Docking**: a pocket finder, so a receptor without a bound ligand gets a search box of its own ([#1320](https://github.com/FriendsofECCE/ECCE/issues/1320)); placing and taking as the ligand a structure added to a docking calculation is merged ([#1297](https://github.com/FriendsofECCE/ECCE/issues/1297)); the binding-site view and pose table ([#1294](https://github.com/FriendsofECCE/ECCE/issues/1294)) is merged; a manual search box no longer reaches the deck as a 20 A cube at the origin ([#1367](https://github.com/FriendsofECCE/ECCE/issues/1367)) and a lining residue in polar contact with the ligand is drawn past the facing cap ([#1320](https://github.com/FriendsofECCE/ECCE/issues/1320)); the Poses panel now picks the ligand the job docked, by the stored input's residues rather than by element and size ([#1337](https://github.com/FriendsofECCE/ECCE/issues/1337)); a scripted detail is no longer replaced by the details dialog's default batch ([#1366](https://github.com/FriendsofECCE/ECCE/issues/1366)); then a starting point for docking a molecule of your own into a protein ([#1298](https://github.com/FriendsofECCE/ECCE/issues/1298)) and the rest of the Vina Viewer work ([#1293](https://github.com/FriendsofECCE/ECCE/issues/1293)), and the 2-D interaction diagram ([#1295](https://github.com/FriendsofECCE/ECCE/issues/1295)).
2. **Spring-course lab calculations**: the run-throughs in ECCE for the lab set ([#762](https://github.com/FriendsofECCE/ECCE/issues/762), [#564](https://github.com/FriendsofECCE/ECCE/issues/564)), each done end to end in the program.
3. **Coarse-grained models**: beads and coarse-grained force fields, after LAMMPS ([#1030](https://github.com/FriendsofECCE/ECCE/issues/1030)).

Also open and queued: the Perl-to-Python port ([#868](https://github.com/FriendsofECCE/ECCE/issues/868)), which has many branches awaiting merge; no Perl is to be left in the Windows package.

Done: salt bridges in the Poses panel contacts ([#1295](https://github.com/FriendsofECCE/ECCE/issues/1295) parts 1–2; the 2-D diagram itself is still open); residue labels follow the Foreground colour ([#1353](https://github.com/FriendsofECCE/ECCE/issues/1353)); a cancelled offload job stops its remote run ([#1302](https://github.com/FriendsofECCE/ECCE/issues/1302)); an abbreviated commit id on a branch is found by the offload tool ([#1314](https://github.com/FriendsofECCE/ECCE/issues/1314)). In progress: tests that skip silently when the build is out of tree ([#1368](https://github.com/FriendsofECCE/ECCE/issues/1368)). New: redo of a solvent delete passes an out-of-range atom index ([#1370](https://github.com/FriendsofECCE/ECCE/issues/1370)).

Carried over from the 9.6.1 round, not fixed in it: the failing orbital check in the first-start example set ([#1310](https://github.com/FriendsofECCE/ECCE/issues/1310)) — fixed (an imported calculation now stores the run's MO vectors; the shipped copy regenerated), an inline custom basis losing the orbitals from results.h5 in two MO-of-diatomics examples ([#1311](https://github.com/FriendsofECCE/ECCE/issues/1311)), the flash on tab change ([#1210](https://github.com/FriendsofECCE/ECCE/issues/1210): the snapshot overlay was rejected — it freezes the page while the tab strip and menu bar swap around it, and the headless test cannot see that; the next step is the close sequence itself), the stray control in the Periodic Builder ([#1243](https://github.com/FriendsofECCE/ECCE/issues/1243)), the IRC playback direction, the zoom tooltip ([#1255](https://github.com/FriendsofECCE/ECCE/issues/1255), awaiting a hand check), and asking before quitting whichever tab is selected ([#1291](https://github.com/FriendsofECCE/ECCE/issues/1291)).

## Major projects

1. **ECCE as one program** (project board: [Monolith](https://github.com/orgs/FriendsofECCE/projects/1); [#983](https://github.com/FriendsofECCE/ECCE/issues/983)): one GUI process, then tabs with three layouts (Normal, Small, Wide, and Customize...).
2. **ECCE by Example**, the manual (project board: [Manual](https://github.com/orgs/FriendsofECCE/projects/2)): chapters by field with real calculations and screenshots, kept current with each ECCE release.
3. **No unsignable code in the packages** (project board: [Unsignable code](https://github.com/orgs/FriendsofECCE/projects/3); [#1028](https://github.com/FriendsofECCE/ECCE/issues/1028)): MACE evaluated by ECCE's own C++, without PyTorch ([#955](https://github.com/FriendsofECCE/ECCE/issues/955)); the wxPython dialogs in C++ ([#411](https://github.com/FriendsofECCE/ECCE/issues/411)); the Perl scripts in Python ([#868](https://github.com/FriendsofECCE/ECCE/issues/868)); the MinGW runtime and libraries linked statically.
4. **New codes** (project board: [New codes](https://github.com/orgs/FriendsofECCE/projects/4)): LAMMPS ([#1030](https://github.com/FriendsofECCE/ECCE/issues/1030)); ECCE-MD, a teaching-scale classical MD engine ([#1031](https://github.com/FriendsofECCE/ECCE/issues/1031)); ECCE-PW, a teaching-scale plane-wave DFT code ([#1032](https://github.com/FriendsofECCE/ECCE/issues/1032)).
5. **The ECCE server** (project board: [Server](https://github.com/orgs/FriendsofECCE/projects/6); [#208](https://github.com/FriendsofECCE/ECCE/issues/208)): the server submits and monitors remote computations and authenticates to the cluster.

The results file (project board: [Results file](https://github.com/orgs/FriendsofECCE/projects/5); [#690](https://github.com/FriendsofECCE/ECCE/issues/690)) is the foundation 3 and 4 build on.

## In progress

| Item | Issues | Release |
| Tests that silently do not run: a test that cannot find its build skips or exits 0 under an out-of-tree ctest (about 40 found); #1361 (Builder script lines skipped) merged. Agent today: #1333 Fragment::covalentRadii (in progress), then #1368 and the tickets below | [#1368](https://github.com/FriendsofECCE/ECCE/issues/1368), [#1333](https://github.com/FriendsofECCE/ECCE/issues/1333) | 9.6.x |
|---|---|---|
| CREST and MLP Details dialogs in C++ (.dlg); the native-dialog check extended to CREST, MLP and Vina. Done: Vina check (on main), CREST and MLP Runtype (branch ready). CREST and MLP Theory wait for two .dlg format gaps ([#1340](https://github.com/FriendsofECCE/ECCE/issues/1340)) | [#1153](https://github.com/FriendsofECCE/ECCE/issues/1153), [#411](https://github.com/FriendsofECCE/ECCE/issues/411) | 9.6.x |
| Importing a Vina run made outside ECCE: the poses are in the run directory, not the printout, and the receptor/ligand split is now `ecce-docksplit` | [#1342](https://github.com/FriendsofECCE/ECCE/issues/1342) | 9.6.x |
| Vina input, launch and pose reading in Python, using the receptor/ligand split in C++ (ecce-docksplit) | [#1335](https://github.com/FriendsofECCE/ECCE/issues/1335), [#868](https://github.com/FriendsofECCE/ECCE/issues/868) | 9.6.x |
| Vina poses slow to open on large systems, residue labels white on white: timing each step first | [#1293](https://github.com/FriendsofECCE/ECCE/issues/1293) | 9.6.x |
| Pocket picker on the receptor surface: the surface itself, both ways of showing the pocket on it (replace the colouring, or tint over it) and chain letters in the pocket list are merged. In progress: the selection paints ~58 lining residues and drowns the cavity ([#1356](https://github.com/FriendsofECCE/ECCE/issues/1356)); Builder residue labels white on white, and the other hard-coded-white label sites with it ([#1357](https://github.com/FriendsofECCE/ECCE/issues/1357)). Queued: the Builder's right panel is too crowded for a 1920-wide screen ([#1358](https://github.com/FriendsofECCE/ECCE/issues/1358)); a ligand with any hydrogen at all gets no polar hydrogens, so its donors are silently lost ([#1360](https://github.com/FriendsofECCE/ECCE/issues/1360)) | [#1356](https://github.com/FriendsofECCE/ECCE/issues/1356), [#1357](https://github.com/FriendsofECCE/ECCE/issues/1357), [#1358](https://github.com/FriendsofECCE/ECCE/issues/1358), [#1360](https://github.com/FriendsofECCE/ECCE/issues/1360), [#1351](https://github.com/FriendsofECCE/ECCE/issues/1351) | 9.6.x |
| A floating panel docks without Ctrl only on the right | [#1215](https://github.com/FriendsofECCE/ECCE/issues/1215) | 9.6.x |
| Perl to Python, merging to main one branch at a time (fresh-clone basis and parser suites before and after each merge). Merged: the nine unreachable basis-set exporters removed; gbsDAVConverter; every live basis-set exporter (ECCE-QM, NWChem, ORCA, Gaussian 16/09/03/98, molcas, GAMESS-UK) in Python, their port tests registered. Next: the parser slices (partial charges, excited states, Gaussian 16 trace, GROMACS launch check), then csh2sh, processmachine, verifyinput after their build-needing suites. Merged also: the #1330 queue-test fix. Merged 11-29: partial charges, excited states, Gaussian 16 trace, GROMACS launch check, CP2K, xTB, CREST/MLP and GROMACS parsers, MOPAC part A, csh2sh, processmachine, verifyinput, MOPAC part B, ORCA parts A-C; 11-30: Gaussian 16 (3 parts), Quantum ESPRESSO, NWChem (2 parts). Next: Gaussian 09, then G03/94/98 and GAMESS-UK output parsers, the live input generators, gensub and the job monitor | [#868](https://github.com/FriendsofECCE/ECCE/issues/868), [#1328](https://github.com/FriendsofECCE/ECCE/issues/1328), [#1331](https://github.com/FriendsofECCE/ECCE/issues/1331) | 9.6.x |
| 9.6.0 in progress: Organizer window blank and not responding at start while a remembered ssh server logs in, and can stay blank (#1272). Vina preview without "no theory" and no editor flicker (#1261, testing). Merged, in the next test build: desk drawn after the last tool tab closes (#1237), undo of a deleted solvent draws it again (#1248), editable PDB from the file manager (#1259) | [#1272](https://github.com/FriendsofECCE/ECCE/issues/1272), [#1269](https://github.com/FriendsofECCE/ECCE/issues/1269), [#1261](https://github.com/FriendsofECCE/ECCE/issues/1261), [#1237](https://github.com/FriendsofECCE/ECCE/issues/1237) | 9.6.0 |
| Hand-test findings 2026-11-22: merged, to check by hand: crash in an open menu (#1239), Delete key after Select Solvent (#1240), Centre lattice with replicates (#1235), Open Structures removed from the Viewer (#1242), Builder thumbnails for calculations that had none (#1238). In progress: selected-atom overlay in the 3-D view (#1236), run-state icon background (#1241), Periodic Builder stray control (#1243), slow details pane (#1237). Queued: docking set-up without atom numbers, molecule list for the ligand (#1244) | [#1236](https://github.com/FriendsofECCE/ECCE/issues/1236), [#1241](https://github.com/FriendsofECCE/ECCE/issues/1241), [#1243](https://github.com/FriendsofECCE/ECCE/issues/1243), [#1237](https://github.com/FriendsofECCE/ECCE/issues/1237) | 9.5.x |
| Vibrational spectra: JCAMP-DX read and export merged; instrument formats (OMNIC, OPUS, SPC, WDF) next | [#986](https://github.com/FriendsofECCE/ECCE/issues/986) | 9.5.x |
| Organic reaction examples: E2 vs SN2 and keto–enol ready (IRCs being rerun without per-point orbitals, #1114); SN1/E1 in ORCA with implicit water running | [#1098](https://github.com/FriendsofECCE/ECCE/issues/1098) | 9.5.x |
| 9.4.17 (teaching line): Report a Problem fixes for macOS, ORCA Raman with B3LYP, Basis Set Tool size, Geometry Trace axis title (on release/9.4.17, not tagged) | [#1099](https://github.com/FriendsofECCE/ECCE/issues/1099), [#1058](https://github.com/FriendsofECCE/ECCE/issues/1058) | 9.4.17 |
| Counterpoise (BSSE) correction: ECCE-QM, ORCA and Gaussian 16 merged (fragments, ghost atoms, the Counterpoise option, corrected ΔE), counterpoise single points on scans merged; greying the option when it cannot apply needs rework | [#1091](https://github.com/FriendsofECCE/ECCE/issues/1091) | 9.5.x |
| Organizer: New from This → Rerun renamed Duplicate; Reset for Rerun in a calculation's right-click menu | [#1089](https://github.com/FriendsofECCE/ECCE/issues/1089) | 9.6.0 |
| ECCE as one program: Windows and macOS. Done: second start in local mode, macOS tab crash (#1119), macOS Quit with tabs (#1123), macOS CI build (#1121), Finder file types. Quit in separate-window mode on macOS (#1120). Builder structure to GROMACS/MINFF (#1140), crash when closing a Viewer tab (#1139), Diffraction and other panels in tabs (#1141). In progress: macOS memory growth per tab (#1136, release-critical); hand-test findings in tabs: Viewer reopens empty (#1209), MOs/Surfaces selection (#965), SSH Disconnect (#1221), slow SSH connect (#1220), flash on tab change (#1210); Quit while a tab is closing (#1131) | [#1069](https://github.com/FriendsofECCE/ECCE/issues/1069) | 9.6.0 |
| ECCE as one program: per-code Theory/Runtype Details dialogs in C++ (ECCE-QM, Gaussian 16, ORCA, xTB, MOPAC done, opt-in); next NWChem (one case left), QE, CP2K, GROMACS, then CREST, Vina, MLP, MetaDyn; then native by default | [#411](https://github.com/FriendsofECCE/ECCE/issues/411) | 9.6.0 |
| Run folders on a cluster are complete ECCE calculations (a marked copy; the original stays in Local data) | [#1083](https://github.com/FriendsofECCE/ECCE/issues/1083) | 9.6.0 |
| Results file: CP2K converter done; automatic conversion after a CP2K job waits on molecular CP2K input (decision) | [#690](https://github.com/FriendsofECCE/ECCE/issues/690) | 9.5.x |
| MACE stage 2 merged (2A Set up and Vibration, 2B ECCE's own optimiser, cell relaxation and MD, 2C site screening); left: the GPU build tested on a cluster |  [#728](https://github.com/FriendsofECCE/ECCE/issues/728) | 9.5.x |
| Teaching-lab run-through in ECCE (Gaussian 16 scan, QST3, IRC, thermochemistry, Raman); umbrella sampling itself is in 9.5.2 | [#762](https://github.com/FriendsofECCE/ECCE/issues/762), [#564](https://github.com/FriendsofECCE/ECCE/issues/564) | 9.5.x (course mid-February 2027) |
| Orbitals of the selected scan step for Gaussian 16: done on its branch (per-point orbitals for scans; IRC still to do) | [#549](https://github.com/FriendsofECCE/ECCE/issues/549) | 9.5.x |
| MO diagram of a complex from its fragment calculations (research-style look, separate from the Builder's teaching diagram) | [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#162](https://github.com/FriendsofECCE/ECCE/issues/162) | 9.5.x |
| H₂ potential curve and chirality examples: H₂ part done; chirality waits for the chiroptical spectra | [#858](https://github.com/FriendsofECCE/ECCE/issues/858) | 9.5.x |
| QSAR next stage: PCA and PLS compared with scikit-learn in the tests | [#961](https://github.com/FriendsofECCE/ECCE/issues/961) | 9.5.x |
| Builder: the last GTK spin-control warning at start: second approach (fix at the spin control) being tested | [#995](https://github.com/FriendsofECCE/ECCE/issues/995) | 9.6.0 |
| Diffraction research parts (patterns that look like measurements, publication output) | [#985](https://github.com/FriendsofECCE/ECCE/issues/985) | 9.5.x |

## Ready, not released

| Item | Issues | Release |
| Builder opens SDF/MOL, MOL2 and PDBQT natively, and any other format Open Babel reads (through `obabel`, when installed) | [#1343](https://github.com/FriendsofECCE/ECCE/issues/1343) | 9.6.x |
| NMR chemical-shift spectra in the Builder (references, broadening, exports) | [#384](https://github.com/FriendsofECCE/ECCE/issues/384) | 9.5.x |
| Relaxed Scan panel: Compare across calculations (Zero modes, Join, small multiples, CSV/PNG) | [#1095](https://github.com/FriendsofECCE/ECCE/issues/1095) | 9.5.x |
| ORCA EPR: g-tensor and hyperfine results as Builder property tables (part 1) | [#820](https://github.com/FriendsofECCE/ECCE/issues/820) | 9.5.x |
| Organizer: an SSH folder lists in one batch per directory (fast on a cluster) | [#1082](https://github.com/FriendsofECCE/ECCE/issues/1082) | 9.6.0 |
| ECCE as one program: basis panel in the Set-up tab, stage 2 merged (per-element sets, ECPs, fitting sets) | [#1063](https://github.com/FriendsofECCE/ECCE/issues/1063) | 9.6.0 |
| ECCE as one program: the launch panel in the Set-up tab follows new machines and state changes | [#1064](https://github.com/FriendsofECCE/ECCE/issues/1064) | 9.6.0 |
|---|---|---|
| Builder: a turned view lit from the camera; Save Image at 2x/4x draws the orbital surface on a finer grid | [#1075](https://github.com/FriendsofECCE/ECCE/issues/1075) | 9.6.0 |
| ECCE as one program: popup menus and secondary windows of tools in tabs | [#1068](https://github.com/FriendsofECCE/ECCE/issues/1068) | 9.6.0 |
| Organizer: busy cursor and status line at once after clicking a tool, a 'Starting…' window after 1.5 s, a note after 30 s | [#1071](https://github.com/FriendsofECCE/ECCE/issues/1071) | 9.6.0 |
| ECCE as one program, stage 2: Builder, Calculation Editor, Basis Set Tool, MD editors and MD Prepare open as tabs (behind ECCE_ONE_PROCESS=1; without it ECCE works as before) | [#1061](https://github.com/FriendsofECCE/ECCE/issues/1061), [#1062](https://github.com/FriendsofECCE/ECCE/issues/1062), [#983](https://github.com/FriendsofECCE/ECCE/issues/983) | 9.6.0 |
| Properties list: Vibrational spectra, Electronic spectra, Magnetic resonance, Diffraction and scattering as groups | [#1079](https://github.com/FriendsofECCE/ECCE/issues/1079) | 9.6.0 |
| Density of States (OPDOS): A's selection takes atoms from B (and the other way round); settings under Options; both plots in a window | [#1078](https://github.com/FriendsofECCE/ECCE/issues/1078) | 9.6.0 |
| Density Map: a Fill tick under Options colours the map between the contours (two signs for orbitals, viridis for densities) | [#1077](https://github.com/FriendsofECCE/ECCE/issues/1077) | 9.6.0 |
| Density Profile: only the top line (mode, From/to), the orbital list and the plot visible; the other controls under Options | [#1074](https://github.com/FriendsofECCE/ECCE/issues/1074) | 9.6.0 |
| Quantum ESPRESSO on a cluster: a pseudopotential directory per machine in Register Machines, written into pseudo_dir at launch; a warning before launch when files the deck names are missing there | [#989](https://github.com/FriendsofECCE/ECCE/issues/989) | 9.6.0 |
| Builder: a pane docked into the side column goes under the Properties list, also when dropped on its top edge; Dock shows the re-docked pane | [#1073](https://github.com/FriendsofECCE/ECCE/issues/1073) | 9.6.0 |
| ELF and LOL surfaces closed (no torn sheets); surface mesh check for tests | [#1076](https://github.com/FriendsofECCE/ECCE/issues/1076) | 9.6.0 |
| File > Save Image...: print-quality PNG of the 3-D view (1x, 2x, 4x; blended transparency, smooth edges, no corner text) | [#1059](https://github.com/FriendsofECCE/ECCE/issues/1059) | 9.6.0 |
| ORCA numerical frequencies write NumFreq alone, so B3LYP Raman runs | [#1058](https://github.com/FriendsofECCE/ECCE/issues/1058) | 9.6.0 |
| launchjob -pipe removes only a FIFO or ECCE's own credentials file, never a device or the caller's file | [#1060](https://github.com/FriendsofECCE/ECCE/issues/1060) | 9.6.0 |
| results.h5 for an ORCA basis named only on the route card; ECP cores recorded | [#1055](https://github.com/FriendsofECCE/ECCE/issues/1055) | 9.6.0 |
| ecce-npa and the Viewer row 'Natural (NPA) Charges, computed by ECCE' | [#1054](https://github.com/FriendsofECCE/ECCE/issues/1054) | 9.6.0 |
| Builder script: constraints scan for relaxed scans | [#1053](https://github.com/FriendsofECCE/ECCE/issues/1053) | 9.6.0 |
| Readers take lines of any length (calculation import, trajectories, properties, PDB, CAR, XYZ, MVM, basis, settings); NWChem trajectories accept lowercase 'f' | [#1026](https://github.com/FriendsofECCE/ECCE/issues/1026), [#1045](https://github.com/FriendsofECCE/ECCE/issues/1045), [#1070](https://github.com/FriendsofECCE/ECCE/issues/1070) | 9.6.0 |
| Preferences > Codes: choose which codes are offered for new calculations | [#1049](https://github.com/FriendsofECCE/ECCE/issues/1049) | 9.6.0 |
| Geometry Trace axis titles; MO graph views keep a usable height at 1366x768 | [#1041](https://github.com/FriendsofECCE/ECCE/issues/1041), [#1057](https://github.com/FriendsofECCE/ECCE/issues/1057) | 9.6.0 |
| Vibrational Frequencies: a note on small imaginary modes after an xTB GeoVib | [#1042](https://github.com/FriendsofECCE/ECCE/issues/1042) | 9.6.0 |
| Make Workflow... selects the moved calculation; Basis Set Tool opens at the size of its content | [#1010](https://github.com/FriendsofECCE/ECCE/issues/1010), [#1029](https://github.com/FriendsofECCE/ECCE/issues/1029) | 9.6.0 |
| Test fixes: Xvfb never :0, mqtt-builtin-interop, constraints helper link, headless MO capture frame, launchjob -pipe wait | [#1024](https://github.com/FriendsofECCE/ECCE/issues/1024), [#1027](https://github.com/FriendsofECCE/ECCE/issues/1027), [#1023](https://github.com/FriendsofECCE/ECCE/issues/1023), [#1056](https://github.com/FriendsofECCE/ECCE/issues/1056), [#1047](https://github.com/FriendsofECCE/ECCE/issues/1047) | 9.6.0 |
| Linux and macOS: local sessions use ECCE's own broker; servers keep Mosquitto (on main; session-end tests and stale-socket cleanup done; a desktop hand test left) | [#1007](https://github.com/FriendsofECCE/ECCE/issues/1007) | 9.6.0 |
| Builder: no black flash when a large PDB is loaded | [#999](https://github.com/FriendsofECCE/ECCE/issues/999) | 9.6.0 |
| Diffraction: Debye scattering of molecules and clusters; helical fibre transform (clean B-DNA and α-helix layer lines); readable labels and symbols | [#1009](https://github.com/FriendsofECCE/ECCE/issues/1009), [#991](https://github.com/FriendsofECCE/ECCE/issues/991) | 9.6.0 |
| QSAR: each column explained; a readable report (summary in words, copyable tables, VIP, scree plot, plots with hover and round ticks) | [#1011](https://github.com/FriendsofECCE/ECCE/issues/1011), [#1012](https://github.com/FriendsofECCE/ECCE/issues/1012) | 9.6.0 |
| Diffraction: zoom and pan in the detector frame, precession and fibre images | [#1014](https://github.com/FriendsofECCE/ECCE/issues/1014) | 9.6.0 |
| Geometry Step Plots only without a Geometry Trace; Reaction overview Copy Details | [#1008](https://github.com/FriendsofECCE/ECCE/issues/1008), [#899](https://github.com/FriendsofECCE/ECCE/issues/899) | 9.6.0 |
| Diffraction as a docked Properties pane: Pattern breakout window, automatic recalculation, Options windows per view, hover tooltips; \|F\| and extinct flags in detector frames | [#1013](https://github.com/FriendsofECCE/ECCE/issues/1013) | 9.6.0 |
| Stress tensor shown on the cell: principal stresses as arrows, pressure, von Mises and shear | [#1015](https://github.com/FriendsofECCE/ECCE/issues/1015) | 9.6.0 |
| Organizer menus: a help page for the menu bar, toolbar and Preferences; right-click page completed | [#1020](https://github.com/FriendsofECCE/ECCE/issues/1020) | 9.6.0 |
| Broker sockets no longer inherited by job programs and terminals | [#1025](https://github.com/FriendsofECCE/ECCE/issues/1025) | 9.6.0 |
| Launch: regression test for input lines of any length (fix already on main) | [#957](https://github.com/FriendsofECCE/ECCE/issues/957) | 9.6.0 |
| Windows: local sessions use the broker built into ECCE (as in 9.4.15) | [#990](https://github.com/FriendsofECCE/ECCE/issues/990) | 9.6.0 |
| QSAR as one window per folder (Table, PCA, PLS tabs), headings in words | [#996](https://github.com/FriendsofECCE/ECCE/issues/996) | 9.5.x |
| 3-D viewer: white background by default | — | 9.5.x |
| Builder: Cut Cluster (a capped cluster from a periodic structure) | [#1033](https://github.com/FriendsofECCE/ECCE/issues/1033) | 9.5.x |
| Organizer: view the text of a file in a local or SSH folder | [#1084](https://github.com/FriendsofECCE/ECCE/issues/1084) | 9.6.0 |
| Organizer: right-click an output file → Import as Calculation (local folders tested; SSH folders untested) | [#1092](https://github.com/FriendsofECCE/ECCE/issues/1092) | 9.6.0 |
| Builder: saveimage draws the view a scene script turned (rotate/zoom had no effect in saved images) | [#1090](https://github.com/FriendsofECCE/ECCE/issues/1090) | 9.5.x |
| MD analysis: speed summary in words, most probable speed as vₚ | [#1093](https://github.com/FriendsofECCE/ECCE/issues/1093) | 9.5.x |

## Next, in order

| # | Item | Issues | Release |
|---|---|---|---|
| 0b | Builder Displace...: a default amplitude that leaves a soft mode (decision on the issue) | [#1072](https://github.com/FriendsofECCE/ECCE/issues/1072) | 9.6.0 |
| 0c | CP2K: what is still missing after the first version (cell optimisation, MD, k-points, ...) | [#412](https://github.com/FriendsofECCE/ECCE/issues/412) | 9.5.x |
| 1 | Results file (results.h5) for all codes, the base other work builds on | [#690](https://github.com/FriendsofECCE/ECCE/issues/690) | 9.5.x |
| 2 | MACE evaluated by ECCE's own C++ (no PyTorch) | [#955](https://github.com/FriendsofECCE/ECCE/issues/955) | 9.5.x |
| 3 | Theory and Runtype details and the other wxPython windows in C++ (needed for the tabbed Set-up layout; code packs stay files only) | [#411](https://github.com/FriendsofECCE/ECCE/issues/411) | 9.5.x |
| 3c | Perl job monitor and machine-registration scripts to Python (no Perl in the Windows package) | [#868](https://github.com/FriendsofECCE/ECCE/issues/868) | 9.5.x |
| 3d | Code signing groundwork: inventory of bundled binaries; static linking of the MinGW runtime and libraries | [#1028](https://github.com/FriendsofECCE/ECCE/issues/1028) | 9.5.x |
| 3a | Bugs: the last GTK spin-control warning at Builder start | [#995](https://github.com/FriendsofECCE/ECCE/issues/995) | 9.6.0 |
| 3b | Diffraction examples (A/B-DNA, coiled coil, β-sheets, collagen, polymers); stress arrows hidden by atoms (mock-ups first) | [#1016](https://github.com/FriendsofECCE/ECCE/issues/1016), [#1021](https://github.com/FriendsofECCE/ECCE/issues/1021) | 9.6.0 |
| 3e | LAMMPS as a supported code; ECCE-MD (teaching-scale classical MD built in); then ECCE-PW (teaching-scale plane-wave DFT built in, after the results file and native MACE) | [#1030](https://github.com/FriendsofECCE/ECCE/issues/1030), [#1031](https://github.com/FriendsofECCE/ECCE/issues/1031), [#1032](https://github.com/FriendsofECCE/ECCE/issues/1032) | 9.5.x |
| 4 | Fragment-orbital diagram window: mock-ups from a real calculation in the agreed style, then the window; Reaction overview text (design question) | [#930](https://github.com/FriendsofECCE/ECCE/issues/930), [#899](https://github.com/FriendsofECCE/ECCE/issues/899) | 9.6.0 |
| 5 | Viewer: a better-looking Wireframe (mock-ups first) | [#1005](https://github.com/FriendsofECCE/ECCE/issues/1005) | 9.6.0 |
| 6 | Command line: put a file on a registered machine and run a command there | [#1002](https://github.com/FriendsofECCE/ECCE/issues/1002) | 9.5.x |
| 7 | Teaching profiles: a course code that hides menu items, panels and codes (design on the issue; stage 1 next after the solvent Hessian) | [#953](https://github.com/FriendsofECCE/ECCE/issues/953) | 9.5.x |
| 8 | ECCE-QM after the closed-shell DFT Hessian: open-shell and solvent Hessian, then CIS/TD-DFT, then range-separated hybrids | [#394](https://github.com/FriendsofECCE/ECCE/issues/394), [#454](https://github.com/FriendsofECCE/ECCE/issues/454), [#563](https://github.com/FriendsofECCE/ECCE/issues/563) | 9.5.x |
| 9 | Chiroptical spectra (ECD, VCD, optical rotation), then the chirality examples | [#878](https://github.com/FriendsofECCE/ECCE/issues/878), [#858](https://github.com/FriendsofECCE/ECCE/issues/858) | 9.5.x |
| 10 | One job monitor per compute machine; ssh key setup in Register Machines | [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#245](https://github.com/FriendsofECCE/ECCE/issues/245) | 9.5.x |
| 11 | Workflow canvas editor; battery electrodes with Quantum ESPRESSO (DFT+U, moments, voltages) | [#763](https://github.com/FriendsofECCE/ECCE/issues/763), [#181](https://github.com/FriendsofECCE/ECCE/issues/181) | 9.5.x |
| 12 | Open bugs: crash after an ssh timeout (waits for a hand test with the VPN down) | [#780](https://github.com/FriendsofECCE/ECCE/issues/780) | 9.5.x |
| 13 | Deformation density and Fukui functions | [#801](https://github.com/FriendsofECCE/ECCE/issues/801), [#802](https://github.com/FriendsofECCE/ECCE/issues/802) | 9.5.x |
| 14 | MD plots in ECCE's plot panel; `ecce-mkdir` | [#869](https://github.com/FriendsofECCE/ECCE/issues/869), [#870](https://github.com/FriendsofECCE/ECCE/issues/870) | 9.5.x |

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
