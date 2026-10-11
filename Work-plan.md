# Work plan

*Last updated: 2026-10-11.* This page lists what is being worked on now and
the order of what comes next. It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.10](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.10))
receives bug fixes only. Everything else on this page is 9.x work on `main`.

## Released: [9.0.0-beta.2](https://github.com/FriendsofECCE/ECCE/releases/tag/v9.0.0-beta.2)

ECCE-QM geometry optimisation, frequencies, IR intensities and thermochemistry ([#248](https://github.com/FriendsofECCE/ECCE/issues/248)); job progress in the Organizer for ECCE-QM, ORCA, Gaussian, NWChem, MOPAC, Quantum ESPRESSO and GROMACS, including jobs out of contact ([#284](https://github.com/FriendsofECCE/ECCE/issues/284)); thermochemistry and solvation terms for Gaussian and NWChem ([#176](https://github.com/FriendsofECCE/ECCE/issues/176)); grouped Energies panel ([#283](https://github.com/FriendsofECCE/ECCE/issues/283)); Jmol element colours, smoother atoms and new icons ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)); MO diagram fixes and more character tables ([#132](https://github.com/FriendsofECCE/ECCE/issues/132)); Windows fixes for the Builder, focus, redrawing and the installer ([#254](https://github.com/FriendsofECCE/ECCE/issues/254)–[#257](https://github.com/FriendsofECCE/ECCE/issues/257)).

## Released: [8.18.9](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.9) and [8.18.10](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.10)

Security fix backported from 9.0: with password login to a compute machine,
the job monitor could send that password to the data server, and such jobs
were not monitored ([#204](https://github.com/FriendsofECCE/ECCE/issues/204), [#138](https://github.com/FriendsofECCE/ECCE/issues/138)).
8.18.10: after Symmetry > Find, the Calculation Editor no longer shows too many atoms and electrons.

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

| # | Item |
|---|---|
| 1 | **Bug reports on 9.0.0-beta.2**, Windows and macOS first ([#133](https://github.com/FriendsofECCE/ECCE/issues/133)). |
| 2 | **ssh keys in Register Machines** ([#245](https://github.com/FriendsofECCE/ECCE/issues/245)): offer to create and copy a key, passphrase in the system keychain. |
| 3 | **ECCE-QM** ([#248](https://github.com/FriendsofECCE/ECCE/issues/248)): Raman intensities (optimisation and frequencies are in 9.0.0-beta.2). |
| 4 | **Windows and macOS clients against a central server**: a real two-machine test. |
| 5 | **GROMACS** ([#106](https://github.com/FriendsofECCE/ECCE/issues/106)): the MD workflow beyond the first step, the MINFF force field ([#241](https://github.com/FriendsofECCE/ECCE/issues/241)) and a Force Field Tool ([#242](https://github.com/FriendsofECCE/ECCE/issues/242)). |
| 6 | **Site configuration from the server** ([#192](https://github.com/FriendsofECCE/ECCE/issues/192)): stage 3. |
| 7 | **Local broker with a remote data server** ([#246](https://github.com/FriendsofECCE/ECCE/issues/246)): investigate. |
| 8 | **Look** ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)): more realistic icons; redesigned periodic table; white viewer background as default (to consider). |
| 9 | **Help screenshots and remaining notes** ([#219](https://github.com/FriendsofECCE/ECCE/issues/219), [#12](https://github.com/FriendsofECCE/ECCE/issues/12)). |
| 10 | **Create account in the login dialog** ([#203](https://github.com/FriendsofECCE/ECCE/issues/203)). |
| 11 | **Vibrational spectra** ([#173](https://github.com/FriendsofECCE/ECCE/issues/173)) and **contour maps** ([#215](https://github.com/FriendsofECCE/ECCE/issues/215)). |
| 12 | **Initial guess from a completed job's MOs** ([#75](https://github.com/FriendsofECCE/ECCE/issues/75)). |
| 13 | **TLS follow-ups** ([#236](https://github.com/FriendsofECCE/ECCE/issues/236)) and the **ssh transport** checklist ([#204](https://github.com/FriendsofECCE/ECCE/issues/204)). |
| 14 | **NWChem basis names** ([#118](https://github.com/FriendsofECCE/ECCE/issues/118)), **basis library in server mode** ([#119](https://github.com/FriendsofECCE/ECCE/issues/119)). |
| 15 | **Removing the vendored SGI Open Inventor** ([#166](https://github.com/FriendsofECCE/ECCE/issues/166)). |

## Alongside, when there is room

- **macOS** ([#133](https://github.com/FriendsofECCE/ECCE/issues/133)): use of the apps on real Macs, including older
  hardware.
- **Quantum ESPRESSO**: energy plot of the geometry trace, valence electron
  count in the Calculation Editor, bond lengths of added hydrogens.
- **Bond visibility** ([#227](https://github.com/FriendsofECCE/ECCE/issues/227)), together with the look of the
  program ([#210](https://github.com/FriendsofECCE/ECCE/issues/210)).

## Codes planned

- **GROMACS**: see item 4 above.
- **CP2K**, after GROMACS ([#130](https://github.com/FriendsofECCE/ECCE/issues/130)).

## Under consideration

- **Web** ([#249](https://github.com/FriendsofECCE/ECCE/issues/249)): results in a browser (for lectures), then ECCE-QM in the browser (WebAssembly) so small calculations need no installation.
- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A standalone MO diagram tool.
