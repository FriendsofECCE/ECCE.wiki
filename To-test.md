*Last updated: 2026-10-23 evening.* Hand checks waiting for a person at the screen. An item is added when a fix
is merged and removed when it has been checked; anything that fails goes back to its issue. The build under
test is named in each section.


**How to help:** anyone can take an item. Build or install the version named in the section (packages from the
latest [CI run](https://github.com/FriendsofECCE/ECCE/actions) on `main`, or build as in `GETTING_STARTED.md`),
try the check, and comment on the linked issue: what you did, what you saw, operating system and version, and a
screenshot if something looks wrong. Items are taken off this page once someone has reported them as working.

## On main (43123b43 and later)

| Check | What to look for | Issue |
|---|---|---|
| Copy numbers | Organizer and Calculation Summary values (e.g. final energy) can be selected with the mouse and copied; table cells open a read-only field on double-click | [#408](https://github.com/FriendsofECCE/ECCE/issues/408) |
| Bond button | New Bond button on the Builder toolbar bonds two selected atoms | [#462](https://github.com/FriendsofECCE/ECCE/issues/462) |
| Launcher cores | Launcher on "this computer" offers the machine's real core count | [#436](https://github.com/FriendsofECCE/ECCE/issues/436) |
| Constraints in the Calculation Editor | Geometry constraints are listed for every run type; a Geometry run with scan constraints says it is a relaxed scan | [#456](https://github.com/FriendsofECCE/ECCE/issues/456), [#461](https://github.com/FriendsofECCE/ECCE/issues/461) |
| TS from two calculations | Show mapping works without a Save first; a warning when reactant/product were optimised at another level | [#464](https://github.com/FriendsofECCE/ECCE/issues/464), [#468](https://github.com/FriendsofECCE/ECCE/issues/468) |
| ECCE-QM TS search | TS search from one structure, frequencies after, one imaginary mode | [#452](https://github.com/FriendsofECCE/ECCE/issues/452) |
| UV-vis | TD-DFT options in the ORCA and Gaussian 16 editors; spectrum plotted, transitions labelled HOMO/LUMO | [#383](https://github.com/FriendsofECCE/ECCE/issues/383) |
| Density map | Density / orbital contour map on a plane: layout, plane choice, plane shown in the viewer; Help page | [#215](https://github.com/FriendsofECCE/ECCE/issues/215), [#472](https://github.com/FriendsofECCE/ECCE/issues/472) |
| GROMACS box | After Optimize, atoms drawn inside a dodecahedral box | [#476](https://github.com/FriendsofECCE/ECCE/issues/476) |
| GROMACS progress | Progress box plots during minimisation and dynamics | [#477](https://github.com/FriendsofECCE/ECCE/issues/477) |
| GROMACS ensemble | Dynamics: NVE / NVT / NPT choice is easy to find | [#478](https://github.com/FriendsofECCE/ECCE/issues/478) |
| GROMACS MD plots | Geometry Trace / Step plots in the new style, x axis in time, running average | [#480](https://github.com/FriendsofECCE/ECCE/issues/480) |
| GROMACS groups | COM groups: a clear message in the window, input generation does not stop silently | [#482](https://github.com/FriendsofECCE/ECCE/issues/482) |
| QM step plots | Geometry Trace: energy relative to step 1 in kJ/mol, final energy in the title, whole-number steps; Step plots: Energy change on log scale; zoom out with the wheel stops at the data, pan stays inside | [#495](https://github.com/FriendsofECCE/ECCE/issues/495) |
| Gaussian trace, one frame per step | Reconnect a G16 optimisation: number of trace points = number of steps; clicking point n shows step n | [#498](https://github.com/FriendsofECCE/ECCE/issues/498) |
| Allocation in the Machine Browser | Machine settings > Kebnekaise > Connection: Allocation command = projinfo, Save; Machine Browser > Kebnekaise > Allocation shows projinfo's output | [#494](https://github.com/FriendsofECCE/ECCE/issues/494) |
| Duplicate with Final Orbitals, NWChem | Run an NWChem SCF or DFT job, then Duplicate with Final Orbitals: the copy reads guess.movecsin and converges in a few iterations; with another basis set the Calculation Editor warns | [#407](https://github.com/FriendsofECCE/ECCE/issues/407) |

## Branches waiting for review

| Check | What to look for | Issue |
|---|---|---|
| Polyoxometalates library (branch `wip/405-pom`) | Builder → Structure Library → Polyoxometalates: each entry opens, looks like the named ion, bonds sensible; the list of missing species is on the issue | [#405](https://github.com/FriendsofECCE/ECCE/issues/405) |

## Windows / macOS

| Check | What to look for | Issue |
|---|---|---|
| Vibrations spectrum (Windows 11) | Spectrum shows one curve; peaks can be picked at once | [#445](https://github.com/FriendsofECCE/ECCE/issues/445) |

## Clusters

| Check | What to look for | Issue |
|---|---|---|
| Gaussian 16 Cartesian optimisation | Theory 'Use Cartesian Coordinates' gives `Opt=(Cartesian)` in the route (seen in the input) and the job converges | [#488](https://github.com/FriendsofECCE/ECCE/issues/488) |

## Installs

| Check | What to look for | Issue |
|---|---|---|
| Install from scratch | RHEL 9, Ubuntu 24.04, Debian trixie: client, server, each deployment mode | [#193](https://github.com/FriendsofECCE/ECCE/issues/193) |
| GROMACS live plots | Progress box plots grow while a GROMACS minimisation/dynamics runs (local and Kebnekaise) | [#513](https://github.com/FriendsofECCE/ECCE/issues/513) |
| Failed submit reason | A failed submit (e.g. wrong run directory) leaves the reason in the Organizer status line of the Ready calculation; a good relaunch clears it | [#516](https://github.com/FriendsofECCE/ECCE/issues/516) |
| MD averages | GROMACS dynamics: Progress box and summary show average ± SD (minimisation: last value) | [#517](https://github.com/FriendsofECCE/ECCE/issues/517) |
| Rerun clears progress | Rerun + Launch: the old plots do not flash before the new run | [#519](https://github.com/FriendsofECCE/ECCE/issues/519) |
| Dynamics tab | Ensemble row and hint on their own lines, no overlap with Data Collection Steps | [#515](https://github.com/FriendsofECCE/ECCE/issues/515) |
| GROMACS rerun progress | Rerun a GROMACS task (same run directory): the Progress box follows the NEW run from the start | [#513](https://github.com/FriendsofECCE/ECCE/issues/513) |
| Plot list + key | Geometry Trace Plot: lists only the series the run has; Step Plots legend wraps in a narrow panel | [#518](https://github.com/FriendsofECCE/ECCE/issues/518) |
| Old GROMACS calc wrapped | Open a GROMACS calculation made before 9.3.3: final structure and trajectory inside the box | [#512](https://github.com/FriendsofECCE/ECCE/issues/512) |
| Duplicate study task | Right-click a GROMACS study task > Duplicate for Rerun: copy appears in the study, Ready | [#514](https://github.com/FriendsofECCE/ECCE/issues/514) |
| Steps as time | Dynamics tab: (N ps / ns) beside Data Collection and Equilibration Steps; no grompp nstcalcenergy error at Launch | [#527](https://github.com/FriendsofECCE/ECCE/issues/527) |
| ssh dir message | No "ssh control directory not used" message during a session | [#487](https://github.com/FriendsofECCE/ECCE/issues/487) |
