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
| Builder box selection | Dragging from empty space draws a box and selects; atoms move only when the drag starts on a selected atom | [#433](https://github.com/FriendsofECCE/ECCE/issues/433) |
| Builder zoom | After Add H or new atoms outside the view, the view zooms out to show them | [#409](https://github.com/FriendsofECCE/ECCE/issues/409) |
| Builder bonds | No bond-order choice while building; the atom geometry decides the bonds | [#439](https://github.com/FriendsofECCE/ECCE/issues/439) |
| Bond button | New Bond button on the Builder toolbar bonds two selected atoms | [#462](https://github.com/FriendsofECCE/ECCE/issues/462) |
| Launcher cores | Launcher on "this computer" offers the machine's real core count | [#436](https://github.com/FriendsofECCE/ECCE/issues/436) |
| Failed job | A job that fails keeps its output file, status and the progress it had shown | [#470](https://github.com/FriendsofECCE/ECCE/issues/470), [#467](https://github.com/FriendsofECCE/ECCE/issues/467) |
| Job times | Start and end times show seconds | [#463](https://github.com/FriendsofECCE/ECCE/issues/463) |
| Constraints in the Calculation Editor | Geometry constraints are listed for every run type; a Geometry run with scan constraints says it is a relaxed scan | [#456](https://github.com/FriendsofECCE/ECCE/issues/456), [#461](https://github.com/FriendsofECCE/ECCE/issues/461) |
| TS from two calculations | Show mapping works without a Save first; a warning when reactant/product were optimised at another level | [#464](https://github.com/FriendsofECCE/ECCE/issues/464), [#468](https://github.com/FriendsofECCE/ECCE/issues/468) |
| ECCE-QM TS search | TS search from one structure, frequencies after, one imaginary mode | [#452](https://github.com/FriendsofECCE/ECCE/issues/452) |
| UV-vis | TD-DFT options in the ORCA and Gaussian 16 editors; spectrum plotted, transitions labelled HOMO/LUMO | [#383](https://github.com/FriendsofECCE/ECCE/issues/383) |
| Density map | Density / orbital contour map on a plane: layout, plane choice, plane shown in the viewer; Help page | [#215](https://github.com/FriendsofECCE/ECCE/issues/215), [#472](https://github.com/FriendsofECCE/ECCE/issues/472) |
| MO diagram labels | Ethane (CH3 + CH3): construction labels left, symmetry labels right, lines weighted by share, bond effect in the hover | [#458](https://github.com/FriendsofECCE/ECCE/issues/458) |
| GROMACS box | After Optimize, atoms drawn inside a dodecahedral box | [#476](https://github.com/FriendsofECCE/ECCE/issues/476) |
| GROMACS progress | Progress box plots during minimisation and dynamics | [#477](https://github.com/FriendsofECCE/ECCE/issues/477) |
| GROMACS ensemble | Dynamics: NVE / NVT / NPT choice is easy to find | [#478](https://github.com/FriendsofECCE/ECCE/issues/478) |
| GROMACS MD plots | Geometry Trace / Step plots in the new style, x axis in time, running average | [#480](https://github.com/FriendsofECCE/ECCE/issues/480) |
| GROMACS groups | COM groups: a clear message in the window, input generation does not stop silently | [#482](https://github.com/FriendsofECCE/ECCE/issues/482) |
| Password asked once | Submit two jobs to a password-only cluster in one session: the second Launcher has the password filled in (local mode) | [#487](https://github.com/FriendsofECCE/ECCE/issues/487) |
| Launch Selected | Select several Ready calculations, Run Mgmt > Launch Selected: one summary table, one Launch, progress, results | [#492](https://github.com/FriendsofECCE/ECCE/issues/492) |
| Gaussian 16 with CPCM, larger molecule | A running optimisation shows its Geometry Trace growing; frequencies stored at the end | [#491](https://github.com/FriendsofECCE/ECCE/issues/491) |
| Machine Browser, Slurm | Machine Status runs sinfo for the machine's queue (no '##queue##') | — |
| QM step plots | Geometry Trace: energy relative to step 1 in kJ/mol, final energy in the title, whole-number steps; Step plots: Energy change on log scale; zoom out with the wheel stops at the data, pan stays inside | [#495](https://github.com/FriendsofECCE/ECCE/issues/495) |
| Play from a selected step | Geometry Trace: click a point, press Play: animation continues from that step | [#496](https://github.com/FriendsofECCE/ECCE/issues/496) |
| Spectrum legend | Vibrations, Compare with a second calc: names do not run under the IR/Raman switch; long names end in … with tooltip | [#493](https://github.com/FriendsofECCE/ECCE/issues/493) |
| Gaussian trace, one frame per step | Reconnect a G16 optimisation: number of trace points = number of steps; clicking point n shows step n | [#498](https://github.com/FriendsofECCE/ECCE/issues/498) |
| MOs of the Kebnekaise calcs | Open an MO of B04 (TS): it draws (no 246/492 basis-function message) | [#497](https://github.com/FriendsofECCE/ECCE/issues/497) |
| Calc Summary wrap | Narrow the Builder side panel: Run Directory wraps; select + copy gives the whole path | [#490](https://github.com/FriendsofECCE/ECCE/issues/490) |
| Organizer with an incomplete calculation | A calculation whose .ecce-meta lacks the property collection opens (warning in the log) instead of closing the Organizer | [#489](https://github.com/FriendsofECCE/ECCE/issues/489) |
| Log in once per session (Linux/macOS) | Comment out the ControlMaster block for kebnekaise in ~/.ssh/config, start ECCE, submit two jobs to Kebnekaise: the password is asked once; the jobs' progress updates without new prompts | [#487](https://github.com/FriendsofECCE/ECCE/issues/487) |
| Allocation in the Machine Browser | Machine settings > Kebnekaise > Connection: Allocation command = projinfo, Save; Machine Browser > Kebnekaise > Allocation shows projinfo's output | [#494](https://github.com/FriendsofECCE/ECCE/issues/494) |
| NEB progress (ORCA NEB-TS) | During an ORCA NEB-TS run the Progress box shows an NEB stage: iteration, highest-image energy, forces against their limits, plot | [#466](https://github.com/FriendsofECCE/ECCE/issues/466) |
| Duplicate with Final Orbitals, ECCE-QM | Run an ECCE-QM energy, then Duplicate with Final Orbitals: the copy converges in about 2 SCF iterations; with another basis set the Calculation Editor warns | [#407](https://github.com/FriendsofECCE/ECCE/issues/407) |
| Duplicate with Final Orbitals, NWChem | Run an NWChem SCF or DFT job, then Duplicate with Final Orbitals: the copy reads guess.movecsin and converges in a few iterations; with another basis set the Calculation Editor warns | [#407](https://github.com/FriendsofECCE/ECCE/issues/407) |
| Duplicate with Final Orbitals, Gaussian 16 | Run a G16 job, then Duplicate with Final Orbitals: the copy's input has %OldChk and Guess=Read, and its SCF needs only a few cycles; also with a remote machine | [#407](https://github.com/FriendsofECCE/ECCE/issues/407) |
| Selection styles | Select Solvent/Ions works on a GROMACS system; a style after Select Molecule changes only the selection | [#479](https://github.com/FriendsofECCE/ECCE/issues/479) |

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
