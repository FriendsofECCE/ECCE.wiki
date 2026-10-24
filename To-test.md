*Last updated: 2026-10-24 evening.* Hand checks waiting for a person at the screen. An item is added when a fix
is merged and removed when it has been checked; anything that fails goes back to its issue. "In build" is the first
commit that contains the fix: the package you test must be that build or later.

**How to help:** anyone can take an item. Install the build named (packages from the latest
[CI run](https://github.com/FriendsofECCE/ECCE/actions) on `main`, or build as in `GETTING_STARTED.md`), follow
"How to test", and comment on the linked issue: what you did, what you saw, operating system and version, and a
screenshot if something looks wrong.

## Linux, on main

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
| Mode composition | Open a finished frequency calculation (e.g. one with C=O) > Vibrations > Composition...; then select the C=O bond (two atoms) in the viewer and open Spectrum... | Table lists the main contributions per mode; the C=O-dominated peak is drawn in amber with "highlight: C..-O.. stretch" in the key | [#486](https://github.com/FriendsofECCE/ECCE/issues/486) | bf12589a |

## Branches waiting for review (review package)

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
| Polyoxometalates | Builder > Structure Library > Polyoxometalates; open several entries. | Each looks like the named ion, bonds sensible; six categories. | [#405](https://github.com/FriendsofECCE/ECCE/issues/405) | review deb |
