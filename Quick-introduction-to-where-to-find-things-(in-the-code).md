The first time you attempt to look into the ECCE code you may be a bit
overwhelmed. It helps to have an idea of where different aspects of the
code are located, so here is a very, very brief overview.

This page assumes the current `main` layout (CMake/CPack, `packaging/`
directory) — the old recursive-make `build/` directory this page used to
reference has been removed entirely; don't go looking for it.

**[Code Registration Guide](Code-Registration-Guide)** — a readable
transcription of the original PNNL "ECCE Code Registration" deck (Gary
Black, 2008), rescued from the Wayback Machine after the old
`ecce.emsl.pnl.gov` link died. Goes deeper than this page on the EDML
control file, the Theory/Runtype details-dialog toolkit, input file
generation, and output parsing (parse descriptor → parse script →
properties file pipeline) — read it before starting real work on adding
a new computational code. It's 2008-era and some file layout details are
dated (e.g. paths under `apps/` instead of this build's flat layout),
but the actual EDML/`.desc`/parse-script mechanics it documents are
still exactly how the current code works — confirmed by cross-checking
several of the slides' own examples (the `nwch.tpl`/`ai.nwchem` snippet,
the `nwchem.desc`/`nwchem.dipole` parse-script pair) against this
session's own investigation of the same files. The
[original PDF](code_reg_slides.pdf) (with its real screenshots) is still
here too, for reference.

## Version number

* `data/client/config/Version` — the version string baked into the
  compiled app and used to derive the `.deb` package version (see
  `CMakeLists.txt`'s `string(REPLACE "-" "~" ...)` logic for the
  Debian-version-ordering translation, e.g. `-alpha.2` → `~alpha.2`).

## Setting up computations

* `scripts/codereg` — one `*theory.py` and one `*runtype.py` per
  computational code (a "Theory Details" / "Runtype Details" dialog). To
  add new features to an existing code's dialogs, edit these; to add a
  brand-new code, you'll need a new pair. These are Python 3 / wxPython
  Phoenix (ported from Python 2 / wxPython Classic in an earlier session
  of this modernization) — `globals.py` and `templates.py` hold the
  shared base classes every script imports; most Classic→Phoenix API
  breaks (font construction, sizer `.Add()`, event renames) were already
  found and fixed there.

## Parsing output

* `scripts/parsers` — the rules/scripts that parse job output (and, for
  some codes, generate input) live here. Two important naming
  conventions:
  * `ai.*` (or `std2<Code>`, depending on the code) generates the input
    file before job submission.
  * `*.expt` parses the full output stream and writes the `.frag`,
    `.basis`, and `.param` job-description files ECCE reads back.

  The most important files for bug fixes, though, are usually:
  * the **`*.desc`** file — tells ECCE when a given property shows up in
    the output, which script to call to extract it, and how often
    (`Frequency=first|last|all` — get this wrong and you silently get
    the wrong geometry step's data; see
    [#6](https://github.com/FriendsofECCE/ECCE/issues/6)/[#7](https://github.com/FriendsofECCE/ECCE/issues/7)
    for a real example of exactly that bug).
  * the "other" files the `.desc` entries reference (e.g.
    `nwchem.geomtrace`) — these do the actual parsing/extraction and
    print the result for ECCE to pick up.

## Adding support for a new computational code

Apart from writing Perl parser scripts under `scripts/parsers`, these
need touching to wire a new code in:

* `packaging/dataserver/httpd.conf.ecce` — MIME types, if the new code's
  output needs one the data server doesn't already serve (this replaces
  the old `build/server_admin/httpd.conf.ecce`, which no longer exists)
* `data/client/cap/*.edml` — a new file, describing the code's
  capabilities (basis-set handling, theory list, etc.)
* `data/client/config/ResourceDescriptor.xml` and
  `ResourceDescriptorRxn.xml` — this is where a code actually becomes
  visible: a `<ResourceType>` block referencing the `.edml` file is what
  puts a "New \<Code\> Calculation..." entry in the menu. See
  `data/client/config/disabled-codes-archive.txt` for worked examples —
  it holds the exact blocks that used to wire up AMICA/Gaussian-03/
  Gaussian-98/MetaDyn, cut out (with restore instructions) rather than
  deleted, when those were retired from the menu.
* `data/client/pixmaps/calc*.xpm` — a new icon
* `scripts/codereg/*runtype.py` and `*theory.py` — new files (see
  "Setting up computations" above)
* `scripts/gensub` — job-submission script generator; may need a new
  code-specific branch
* `siteconfig/submit.site` — code-specific submission details (e.g.
  scratch files to clean up on completion)
* `src/wxgui/comm/WxCalcImport.C` — add a reference so imported output
  files can be recognized as belonging to the new code
* **`CMakeLists.txt`** — not on the original version of this list, and
  the single most common thing to forget: every one of the `scripts/*`
  files above needs an `install()` rule, or it simply won't exist in the
  packaged `.deb` no matter how correct the script itself is. This
  modernization hit this exact gap — a script present in the repo but
  never installed — repeatedly and independently for `std2NWChem`,
  `processmachine`, `gensub`, `eccejobmonitor`, and `scripts/codereg`
  (see `CLAUDE.md`'s "Audit: every `$ECCE_HOME/scripts/*` reference"
  section for the full story). If a new tool mysteriously reports
  "command not found" only in the installed package, never when you
  test the script by hand, this is almost always why.

The `ResourceDescriptor.xml` file is where the new code becomes reachable
from the GUI — it references the `.edml` file, which in turn references
the `*runtype.py`/`*theory.py` dialogs, `ai.*`/`std2<Code>`, and `*.desc`.

### Which codes are actually supported right now

`CodeFactory::getFullySupportedCodes()`
(`src/dsm/xml/CodeFactory.C`) is the authoritative check — a code counts
as fully supported only if its `.edml` has both an `<InputGenerator>`
and a `<Template>` entry. As of this writing that's NWChem, Gaussian-09/
16, GAMESS-UK, MOLCAS, Polyrate, DirDyVTST, and a few others; several
more (AMICA, Gaussian-03, Gaussian-98, MetaDyn) were reversibly
"unwired" from the menu (kept in the repo, archived reference above) as
no-longer-relevant, and four embryonic stubs that never had menu wiring
to begin with (DeltaHF, MELDF, SUPERMOLECULE, TX93) live under
`data/client/cap/disabled/`.

Codes with an open tracking issue instead of code (wanted, not yet
started, or needing a maintenance decision):
[Dalton (#20)](https://github.com/FriendsofECCE/ECCE/issues/20),
[GAMESS-US (#21)](https://github.com/FriendsofECCE/ECCE/issues/21),
[ORCA (#38)](https://github.com/FriendsofECCE/ECCE/issues/38),
[materials-modelling codes — Quantum ESPRESSO/VASP/SIESTA (#58)](https://github.com/FriendsofECCE/ECCE/issues/58),
[ACESII → ACESIII/CFOUR (#56)](https://github.com/FriendsofECCE/ECCE/issues/56),
[HONDO → HONDOPLUS (#57)](https://github.com/FriendsofECCE/ECCE/issues/57).
Check the issue tracker before starting work on any of these — the
scoping/decision may already be underway.

## Queues

Queue manager support is handled by:
* `siteconfig/QueueManagers`
* `scripts/eccejobmonitor` — copied to the remote machine and run there
  to report job progress/completion back to ECCE

## The server side (JMS messaging + data server)

Not in the original version of this page, worth knowing since it's
almost entirely new in this fork: ECCE's "server" is really two
independent per-user background services, both under
`packaging/`:

* `packaging/gateway/` — ActiveMQ-based JMS messaging broker (how
  `gateway` launches other apps like `organizer`/`builder`)
* `packaging/dataserver/` — Apache + `mod_dav` WebDAV server (structure
  library, basis sets, saved calculation data)

Both start automatically from the `ecce-<app>` wrapper scripts
(`CMakeLists.txt` generates these) — see `GETTING_STARTED.md` in the
repo root for the day-to-day commands.

## Property data (calculation results)

Also new-ish to call out: `src/tdat/properties/Prop*.C` is a family of
copy-pasted-from-a-common-template classes (`PropTable`, `PropVector`,
`PropVecTable`, `PropTSTable`, `PropTSVecTable`, `PropTSVecVector`,
`PropVecString`, `PropTSVecString`, `PropGrids`, ...) that hold parsed
calculation results (MOs, energies, geometry traces, ...) as indexed
tables/vectors. They share the same accessor shape (a bounds-checked
`value(...)` getter) closely enough that a bug found in one is worth
checking for in all the others — this has happened more than once (see
`CLAUDE.md`'s `SparseBits`, `GUIValues`, and `Prop*.C` audit write-ups).
If you're fixing an out-of-bounds/crash bug in one of these, grep the
sibling files for the same pattern before considering it done.
