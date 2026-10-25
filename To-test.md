*Last updated: 2026-10-25 23:20.* Hand checks waiting for a person at the screen. An item is added when a fix
is merged and removed when it has been checked; anything that fails goes back to its issue. "In build" is the first
commit that contains the fix: the package you test must be that build or later.

**How to help:** anyone can take an item. Install the build named (packages from the latest
[CI run](https://github.com/FriendsofECCE/ECCE/actions) on `main`, or build as in `GETTING_STARTED.md`), follow
"How to test", and comment on the linked issue: what you did, what you saw, operating system and version, and a
screenshot if something looks wrong.

## Linux, on main

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
| New examples | Spectroscopy > Sulfate coordination: co_en2_cl_oso3; Organic > Conformations: the four scans | Spectra and MOs; Relaxed Scan plots (NMA forward and reverse differ) | [#485](https://github.com/FriendsofECCE/ECCE/issues/485) | 4e6e7557 |
| GROMACS launch messages | GROMACS Dynamics with a setting grompp warns about (e.g. a very short energy interval), Launch | The message names the editor's tab and field, with the .mdp key in brackets | [#527](https://github.com/FriendsofECCE/ECCE/issues/527) | 169c1982 |

## Windows

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
