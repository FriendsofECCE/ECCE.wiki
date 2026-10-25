*Last updated: 2026-10-25 afternoon.* Hand checks waiting for a person at the screen. An item is added when a fix
is merged and removed when it has been checked; anything that fails goes back to its issue. "In build" is the first
commit that contains the fix: the package you test must be that build or later.

**How to help:** anyone can take an item. Install the build named (packages from the latest
[CI run](https://github.com/FriendsofECCE/ECCE/actions) on `main`, or build as in `GETTING_STARTED.md`), follow
"How to test", and comment on the linked issue: what you did, what you saw, operating system and version, and a
screenshot if something looks wrong.

## Linux, on main

| Check | How to test | What to look for | Issue | In build |
|---|---|---|---|---|
| Units and names | Builder: measure a distance and an angle on any molecule; open a calculation with Löwdin charges (ECCE-QM, Theory Details: Löwdin) and its Properties list; a Geometry Trace or Relaxed Scan plot | Labels read "1.090 Å" and "104.52°"; "Löwdin" and "Å" display correctly everywhere (no "A", "Angstrom", "Loewdin") | [#539](https://github.com/FriendsofECCE/ECCE/issues/539) | 2e400d39 |
| IRC Path panel | Open an ECCE-QM IRC calculation (e.g. your ts_search-1_point_17-2-1) > IRC Path; click a plot point, then switch to Table and click a row | Each point/row shows its structure; the status line names the point; Graph/Table switches | [#452](https://github.com/FriendsofECCE/ECCE/issues/452) | 5996e01a |
| Density Map levels | Density Map of the ethene HOMO with the plane moved 1.8 Å above the molecule (Offset) | Contours drawn, legend says levels are scaled to the plane's maximum | [#532](https://github.com/FriendsofECCE/ECCE/issues/532) | b6686582 |
| Density Profile | Open an atom calculation (e.g. the ECCE-QM examples, or any atom) and H2/N2 > Density Profile; switch Along a line / Around an atom, the quantity (density, ψ², ψ; radial distribution) and Total + all occupied | Curves look like the textbook pictures (1s/2s/2p shells; bonding build-up, antibonding node); y axis names the quantity; status line in plain words; nothing overlaps | — | 773b1a3a |
| Constraints line per run type | ORCA or Gaussian 16: Builder, mark a distance or angle as Scan, open the Calculation Editor with run type Geometry; then switch to Energy and GeoVib | The scan line is there as soon as the editor opens for Geometry, gone for run types that do not use it, wrapped to the editor's width | [#502](https://github.com/FriendsofECCE/ECCE/issues/502) | 169c1982 |
| TS from two calculations, warnings | Transition state from two calculations with a linear reactant and product (e.g. a straight SN2 pair) | One short line per problem, no repeats | [#503](https://github.com/FriendsofECCE/ECCE/issues/503) | 169c1982 |
| GROMACS launch messages | GROMACS Dynamics with a setting grompp warns about (e.g. a very short energy interval), Launch | The message names the editor's tab and field, with the .mdp key in brackets | [#527](https://github.com/FriendsofECCE/ECCE/issues/527) | 169c1982 |
