*Last updated: 2026-10-27 02:00.* Hand checks waiting for a person at the screen. An item is added when a fix
is merged and removed when it has been checked; anything that fails goes back to its issue. "In build" is the first
commit that contains the fix: the package you test must be that build or later.

**How to help:** anyone can take an item. Install the build named (packages from the latest
[CI run](https://github.com/FriendsofECCE/ECCE/actions) on `main`, or build as in `GETTING_STARTED.md`), follow
"How to test", and comment on the linked issue: what you did, what you saw, operating system and version, and a
screenshot if something looks wrong.

## Linux, on main

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
| GROMACS launch messages | GROMACS Dynamics: Dynamics tab, constant pressure on, pressure relaxation time 0.5 ps; Run settings, barostat interval 100; time step 2 fs (the default). Launch | The launch check stops on grompp's warning; the message says 'Dynamics tab, pressure relaxation time (tau-p)' and 'Run settings, barostat interval (nstpcouple)' instead of bare .mdp keys, and suggests a larger relaxation time | [#527](https://github.com/FriendsofECCE/ECCE/issues/527) | 169c1982 |
| Compare between gas runs | Examples/General_Chemistry/Gases,_liquids_and_solids/he-gas/dynamics: Speed Distribution, Compare… (then Displacement) | ar-gas is offered and its curve is added; the same from ar-gas | [#560](https://github.com/FriendsofECCE/ECCE/issues/560) | deb 776983a9 (10-27 12:07) |
| Allocation profiles | Launcher, machine KebnekaiseX: Save as profile… (e.g. Project, with the hpc2n2026-351 account); then switch Profile (moving to Register Machines, #541 reopened) | Fields fill from the chosen profile; Default keeps your old values; a launched calculation reopens on its own profile | [#541](https://github.com/FriendsofECCE/ECCE/issues/541) | deb 776983a9 (10-27 12:07) |
| Allocation left | Summary of a running Kebnekaise calculation (with the ssh connection open) | Launch Info shows Allocation: <account> and Left: … % of … CPU-h/month used (past 30 days) (checked hh:mm) | [#613](https://github.com/FriendsofECCE/ECCE/issues/613) | deb 776983a9 (10-27 12:07) |

## Windows

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
