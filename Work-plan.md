# Work plan

*Last updated: 2026-11-10 12:09 CET.* What is being worked on now and the order of what comes next. Hand checks waiting to be done: [To test](To-test). The [issue tracker](https://github.com/FriendsofECCE/ECCE/issues) has the details of each item. There are no dates; the order is the order of work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.14](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.14)) receives bug fixes only. **9.4.x** (latest [v9.4.12](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.4.12), 2026-11-08) is the long-term-support line for teaching: it gets bug fixes until summer 2027. Everything else goes to **9.5.x**, released from `main`.

## In progress

| Item | Issues | Release |
|---|---|---|
| Example sets: stored copies regenerated for the new results.h5 contents; isosurface and aug-cc-pVDZ checks of the ORCA basis fix | [#690](https://github.com/FriendsofECCE/ECCE/issues/690), [#942](https://github.com/FriendsofECCE/ECCE/issues/942) | 9.5.2 |
| Three tests failing on main (workflow protonation, workflow auto-run, a help page) | [#941](https://github.com/FriendsofECCE/ECCE/issues/941) | 9.5.2 |
| GROMACS MD Analysis panel (RDF with coordination number, energy terms, RMSD, radius of gyration, density profile, H-bonds; `ecce-gmxanalysis`), box per frame, "save velocities" option; trajectory, energy and topology files now kept with the calculation. Done on its branch, waiting for its NerdEgg tests | [#877](https://github.com/FriendsofECCE/ECCE/issues/877) | 9.5.2 |
| MO diagram of a complex from its fragment calculations: levels with Mulliken symbols, lines from the fragment-orbital shares, coverage shown; metal fragment in its state in the complex by default. Its own research-style look, separate from the Builder's teaching diagram | [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#162](https://github.com/FriendsofECCE/ECCE/issues/162) | 9.5.2 |
| H₂ potential curve: the basic curve in General Chemistry, "why RHF fails" (RHF, UHF, CCSD) in Computational; Morse fit in the scan panel and `ecce-morse`. H₂ examples rerun with MOs; stored copies to be regenerated (in 9.4.11 already) | [#858](https://github.com/FriendsofECCE/ECCE/issues/858) | 9.5.2 |
| Workflow examples: CREST solvation shell (urea + 10 waters), protonation sites (4-aminopyridine), and a Na⁺(H₂O)₆ chain (CREST conformers → coordination patterns → ORCA) that replaces the old Na_hydration example; computed on radium, round 4 next | [#841](https://github.com/FriendsofECCE/ECCE/issues/841) | examples |
| Reactions picked instead of typed in the Reaction overview and Compare Energies (design agreed); testing on NerdEgg | [#900](https://github.com/FriendsofECCE/ECCE/issues/900) | 9.5.2 |

## Ready, not released (main, 9.5.2)

| Item | Issues |
|---|---|
| ORCA with a basis given by name (cc-pVXZ): ECCE now uses ORCA's segmented contraction, read from the output, so the density views, MO composition and isosurfaces of these calculations are right (stored calculations: Re-Parse Outputs); H₂ scan examples regenerated with per-point orbitals | [#942](https://github.com/FriendsofECCE/ECCE/issues/942), [#549](https://github.com/FriendsofECCE/ECCE/issues/549) |
| results.h5 holds vibrations (frequencies, IR, Raman, modes) and every point of scans, optimisations, IRC and MD runs; ECCE-QM writes its own file at full precision | [#690](https://github.com/FriendsofECCE/ECCE/issues/690), [#883](https://github.com/FriendsofECCE/ECCE/issues/883) |
| ORCA relaxed scans keep every point's orbitals: MOs, MO Diagram, Density Map and Density Profile follow the selected scan point | [#549](https://github.com/FriendsofECCE/ECCE/issues/549) |
| Test examples for hand checks (Compare Forces pair, a CREST run the topology check empties, code icons); the CREST topology warning also for imported calculations; CREST pre-launch check fixed; help-page check fixed | [#915](https://github.com/FriendsofECCE/ECCE/issues/915), [#831](https://github.com/FriendsofECCE/ECCE/issues/831), [#941](https://github.com/FriendsofECCE/ECCE/issues/941) |
| Density Profile along a line: electrons per length (the density integrated over each perpendicular plane), optionally within a cylinder about the line; a π orbital, zero on the axis, shows its charge | [#749](https://github.com/FriendsofECCE/ECCE/issues/749) |
| Duplicate with Final Orbitals for MOPAC and CP2K (Quantum ESPRESSO later) | [#407](https://github.com/FriendsofECCE/ECCE/issues/407) |
| General Chemistry examples: Intermolecular interactions (water dimer and monomer, Na⁺·H₂O, NaCl ion pair, HCl, Ar₂; ORCA), seen with the Density Profile and Density Map. The ECCE-QM version follows D3(BJ) | [#724](https://github.com/FriendsofECCE/ECCE/issues/724) |
| Density of States panel: click a peak to list its orbitals and draw one; Gaussian or Lorentzian line shape; the coefficient check names the worst orbital and warns below the refusal level; open-shell curves checked; independent check with d functions and open shell | [#171](https://github.com/FriendsofECCE/ECCE/issues/171) |
| Folders with many calculations open about 3.5× faster (200 calculations 2.1 s → 0.6 s); workflow step states (the xTB step before CREST becomes Ready by itself, hand-made steps through the editor); MOPAC COSMO solvent | [#928](https://github.com/FriendsofECCE/ECCE/issues/928), [#926](https://github.com/FriendsofECCE/ECCE/issues/926), [#821](https://github.com/FriendsofECCE/ECCE/issues/821) |
| Organizer: Shift+click after an auto-refresh extends from the clicked calculation, and a Ctrl+click deselection survives the refresh; calculations can be copied out of a workflow (pasting into one is refused with a message); Back to Table closes the workflow view; Move to... in crowded folders; temporary job folders removed after use; a reload during a progress dialog no longer crashes (Windows) | [#925](https://github.com/FriendsofECCE/ECCE/issues/925), [#939](https://github.com/FriendsofECCE/ECCE/issues/939), [#935](https://github.com/FriendsofECCE/ECCE/issues/935), [#931](https://github.com/FriendsofECCE/ECCE/issues/931), [#929](https://github.com/FriendsofECCE/ECCE/issues/929), [#924](https://github.com/FriendsofECCE/ECCE/issues/924), [#932](https://github.com/FriendsofECCE/ECCE/issues/932) |
| Viewer: floating panels (MO Diagram etc.) no longer stay above the viewer; vibration arrows show through an atom only where the head is inside it; switching the surface kind removes the old surface; surfaces at the grid edge; NH₃ orbital normalisation | [#895](https://github.com/FriendsofECCE/ECCE/issues/895), [#936](https://github.com/FriendsofECCE/ECCE/issues/936), [#907](https://github.com/FriendsofECCE/ECCE/issues/907), [#892](https://github.com/FriendsofECCE/ECCE/issues/892), [#927](https://github.com/FriendsofECCE/ECCE/issues/927) |
| Vibrations: Match bands finds the common atoms itself (no typing), a sulfate band is no longer paired with one above 1500 cm⁻¹; the compared spectrum is drawn in a colour distinct from the Raman curve; long dialog texts wrap | [#803](https://github.com/FriendsofECCE/ECCE/issues/803) |
| Density of States panel: Use selection fills from the other field's current atoms; Reaction overview chart and list get their height and the result text scrolls; bond-mode hint (Shift+click the second atom); ORCA RI approximation and auxiliary basis in the Calculation Editor summary | [#934](https://github.com/FriendsofECCE/ECCE/issues/934), [#899](https://github.com/FriendsofECCE/ECCE/issues/899), [#462](https://github.com/FriendsofECCE/ECCE/issues/462), [#894](https://github.com/FriendsofECCE/ECCE/issues/894) |
| Command line and jobs: `ecce-thermo`/`ecce-rate` work outside the `ecce` wrapper; `ecce-reconnect`/`ecce-fetch`/`ecce-terminate` stop at once when the Organizer has died; `ecce-launch --move` moves a queued job to another machine; the account used at submit is stored; Reconnect Selected stores the job id; clearer Launcher, Register Machines and CREST texts with CREST's own failure reasons | [#938](https://github.com/FriendsofECCE/ECCE/issues/938), [#816](https://github.com/FriendsofECCE/ECCE/issues/816), [#830](https://github.com/FriendsofECCE/ECCE/issues/830), [#871](https://github.com/FriendsofECCE/ECCE/issues/871), [#887](https://github.com/FriendsofECCE/ECCE/issues/887), [#806](https://github.com/FriendsofECCE/ECCE/issues/806) |
| File > Export tested through the menu; Windows CI reports a crash only for a crash; Builder nub sizes checked across shape changes (the reported large nubs not reproduced) | [#913](https://github.com/FriendsofECCE/ECCE/issues/913), [#937](https://github.com/FriendsofECCE/ECCE/issues/937), [#506](https://github.com/FriendsofECCE/ECCE/issues/506) |
| Display settings pane (Render > Display Settings...); transparent atoms and a clipping plane; workflow boxes show their step, links horizontal/vertical only; Gaussian 16 orbitals for re-contracted basis sets (cc-pVXZ) | [#881](https://github.com/FriendsofECCE/ECCE/issues/881), [#879](https://github.com/FriendsofECCE/ECCE/issues/879), [#905](https://github.com/FriendsofECCE/ECCE/issues/905), [#921](https://github.com/FriendsofECCE/ECCE/issues/921) |
| Workflow fixes: recipe steps get their input and become Ready; a step without launch settings opens the Launcher; auto-run keeps the workflow view open; a CREST step gets its xTB optimisation first; the SN2 example has its Rate box; CREST and xTB steps show Theory and Runtype; a CREST protomer shows its proton | [#901](https://github.com/FriendsofECCE/ECCE/issues/901), [#902](https://github.com/FriendsofECCE/ECCE/issues/902), [#904](https://github.com/FriendsofECCE/ECCE/issues/904), [#906](https://github.com/FriendsofECCE/ECCE/issues/906), [#910](https://github.com/FriendsofECCE/ECCE/issues/910), [#912](https://github.com/FriendsofECCE/ECCE/issues/912) |
| Builder Replace Group accepts the two atoms of a bond; MO Diagram for MOPAC as a level diagram with symmetry labels | [#909](https://github.com/FriendsofECCE/ECCE/issues/909), [#911](https://github.com/FriendsofECCE/ECCE/issues/911) |
| Waiting for a hand check: periodic cell labels and no stray mark (Periodic Builder); sphere quality by displayed atom count (real GPU); workflow focus after creating a step (expected fixed by #901/#902); Thermochemistry note wrapping in a narrow pane | [#723](https://github.com/FriendsofECCE/ECCE/issues/723), [#880](https://github.com/FriendsofECCE/ECCE/issues/880), [#903](https://github.com/FriendsofECCE/ECCE/issues/903), [#908](https://github.com/FriendsofECCE/ECCE/issues/908) |
| ORCA import: -3c composites give their theory and basis; def2-mTZVP, def2-mTZVPP and vDZP in the basis library. ma-def2-SVP on its branch, checked against ORCA, waiting for an import test and the examples to be re-stored | [#898](https://github.com/FriendsofECCE/ECCE/issues/898) |
| Test example set: data for 7 of the 9 hand checks on main; data for #621 (series from structures) and #707 (bands and spectra) on its branch, then a test package with all nine | [#915](https://github.com/FriendsofECCE/ECCE/issues/915) |
| Workflow auto-run and play buttons; Protonation Sites recipe | [#736](https://github.com/FriendsofECCE/ECCE/issues/736), [#851](https://github.com/FriendsofECCE/ECCE/issues/851) |
| Packing in solids; Quantum ESPRESSO pw.x import | [#859](https://github.com/FriendsofECCE/ECCE/issues/859), [#447](https://github.com/FriendsofECCE/ECCE/issues/447) |
| ORCA RI choice; ORCA g shells in the orbital views | [#834](https://github.com/FriendsofECCE/ECCE/issues/834), [#861](https://github.com/FriendsofECCE/ECCE/issues/861) |
| Energy Calculator 1 M standard state and log K; `ecce-rerun --last-geometry` | [#835](https://github.com/FriendsofECCE/ECCE/issues/835), [#837](https://github.com/FriendsofECCE/ECCE/issues/837) |
| `results.h5` written for every finished calculation, read by the Density Map, Density Profile and MO composition; screenshot hooks; Terminate ends a program left behind; Structure Library by chemistry; native G16 dialogs (opt-in) | [#411](https://github.com/FriendsofECCE/ECCE/issues/411), [#405](https://github.com/FriendsofECCE/ECCE/issues/405), [#690](https://github.com/FriendsofECCE/ECCE/issues/690), [#860](https://github.com/FriendsofECCE/ECCE/issues/860), [#855](https://github.com/FriendsofECCE/ECCE/issues/855) |
| CREST ensembles: members superposed with their RMSD, thumbnails in the table | [#708](https://github.com/FriendsofECCE/ECCE/issues/708) |
| GROMACS: Speed and MSD data for every run | [#877](https://github.com/FriendsofECCE/ECCE/issues/877) |
| Fragment-orbital analysis: `ecce-fragorb` (FO compositions, OPDOS), checked against Multiwfn; Fragment analysis recipe (ORCA) and Fragment orbitals box with PDOS/OPDOS | [#201](https://github.com/FriendsofECCE/ECCE/issues/201), [#171](https://github.com/FriendsofECCE/ECCE/issues/171) |
| Several calculations of a folder into a workflow at once, links proposed; `ecce-workflow create` | [#874](https://github.com/FriendsofECCE/ECCE/issues/874) |
| DirDyVTST, Polyrate and Amica removed (stored calculations still list) | [#873](https://github.com/FriendsofECCE/ECCE/issues/873) |
| Reaction rates: `ecce-rate` (TST with Wigner and Eckart tunnelling, Arrhenius/Eyring fits); Rate box in TS-search-with-IRC workflows; `a, b -> [ts] -> c` in the Reaction overview with an energy profile; VTST later | [#872](https://github.com/FriendsofECCE/ECCE/issues/872) |
| Command line: `ecce-ensemble` pick, minimum, benchmark | [#836](https://github.com/FriendsofECCE/ECCE/issues/836) |
| Builder: Add from SMILES, Replace Group, with ECCE's own SMILES reader | [#833](https://github.com/FriendsofECCE/ECCE/issues/833), [#867](https://github.com/FriendsofECCE/ECCE/issues/867) |
| Project table right-click on one row has Run again; geometry trace keeps the zoom | [#875](https://github.com/FriendsofECCE/ECCE/issues/875), [#876](https://github.com/FriendsofECCE/ECCE/issues/876) |
| Dipole Moment: optional bond dipoles | [#849](https://github.com/FriendsofECCE/ECCE/issues/849) |
| NWChem MD: the task after an optimisation starts from the optimised structure | [#865](https://github.com/FriendsofECCE/ECCE/issues/865) |
| CREST cluster growth in the Progress box; Nonet; side panel width; Density Map layout | [#862](https://github.com/FriendsofECCE/ECCE/issues/862), [#853](https://github.com/FriendsofECCE/ECCE/issues/853), [#843](https://github.com/FriendsofECCE/ECCE/issues/843), [#852](https://github.com/FriendsofECCE/ECCE/issues/852) |

## Next, in order

| # | Item | Issues | Release |
|---|---|---|---|
| 1 | results.h5 stages B and C: orbital isosurfaces and the MO diagram read it; NWChem and CP2K converters; MOPAC Slater basis; scans and trajectories (energy and geometry per point) so examples can drop large outputs | [#690](https://github.com/FriendsofECCE/ECCE/issues/690), [#883](https://github.com/FriendsofECCE/ECCE/issues/883) | 9.5.2 |
| 2 | Duplicate with Final Orbitals for Quantum ESPRESSO (.save) | [#407](https://github.com/FriendsofECCE/ECCE/issues/407) | 9.5.x |
| 3 | Orbitals of the selected scan step for Gaussian 16 (as for ECCE-QM); slow Calculation Editor Save on Windows | [#549](https://github.com/FriendsofECCE/ECCE/issues/549), [#940](https://github.com/FriendsofECCE/ECCE/issues/940) | 9.5.x |
| 4 | ECCE-QM: D3(BJ) dispersion (started, paused for the two-agent limit) | [#453](https://github.com/FriendsofECCE/ECCE/issues/453) | 9.5.x |
| 5 | ECCE-QM: CIS/TD-DFT, then range-separated hybrids, then the DFT/open-shell/solvent analytic Hessian | [#454](https://github.com/FriendsofECCE/ECCE/issues/454), [#563](https://github.com/FriendsofECCE/ECCE/issues/563), [#394](https://github.com/FriendsofECCE/ECCE/issues/394) | 9.5.x |
| 6 | Chiroptical spectra (ECD, VCD, optical rotation), then the chirality examples | [#878](https://github.com/FriendsofECCE/ECCE/issues/878), [#858](https://github.com/FriendsofECCE/ECCE/issues/858) | 9.5.x |
| 7 | One job monitor per compute machine; ssh key setup in Register Machines | [#632](https://github.com/FriendsofECCE/ECCE/issues/632), [#245](https://github.com/FriendsofECCE/ECCE/issues/245) | 9.5.x |
| 8 | Workflow canvas editor; battery electrodes with Quantum ESPRESSO (DFT+U, moments, voltages) | [#763](https://github.com/FriendsofECCE/ECCE/issues/763), [#181](https://github.com/FriendsofECCE/ECCE/issues/181) | 9.5.x |
| 9 | Open bugs: crash after an ssh timeout (waits for a hand test with the VPN down) | [#780](https://github.com/FriendsofECCE/ECCE/issues/780) | 9.5.x |
| 10 | Deformation density and Fukui functions | [#801](https://github.com/FriendsofECCE/ECCE/issues/801), [#802](https://github.com/FriendsofECCE/ECCE/issues/802) | 9.5.x |
| 11 | Perl job monitor to Python; MD plots in ECCE's plot panel; `ecce-mkdir` | [#868](https://github.com/FriendsofECCE/ECCE/issues/868), [#869](https://github.com/FriendsofECCE/ECCE/issues/869), [#870](https://github.com/FriendsofECCE/ECCE/issues/870) | 9.5.x |

## Later in 9.5.x, by area (order within an area not settled)

| Area | Items | Issues |
|---|---|---|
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
