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
| Localised orbitals | ECCE-QM calculation of ethene (HF/6-31G*), then Viewer > MOs: choose "Localised MO" instead of "MO", pick an orbital, Compute; switch back to MO | Table shows labelled orbitals (core, sigma C-C, pi C-C, sigma C-H); the pi orbital draws as the familiar pi lobes; switching back to MO works | [#533](https://github.com/FriendsofECCE/ECCE/issues/533) | c1386974 |
| Organic and Spectroscopy examples | File > Open Example Calculations > Organic Chemistry, then Spectroscopy; open a few calculations and read their Annotation | Both sets import in seconds; every example has a "This calculation shows ..." note that is correct and worth showing in class | [#447](https://github.com/FriendsofECCE/ECCE/issues/447) | 65f07d36 |

## Branches waiting for review (review package)

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
| Polyoxometalates | Builder > Structure Library > Polyoxometalates; open several entries. | Each looks like the named ion, bonds sensible; six categories. | [#405](https://github.com/FriendsofECCE/ECCE/issues/405) | review deb |
