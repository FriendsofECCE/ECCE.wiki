# Adding a computational code

A code is added to ECCE as a **code pack**: a folder with a few text files and small
Python scripts, made into a zip. ECCE is not changed or compiled.

The full instructions are in the source:
[docs/adding-a-code.md](https://github.com/FriendsofECCE/ECCE/blob/main/docs/adding-a-code.md).
The example there is a complete pack for an invented program, kept in
[tests/packs/example-foo](https://github.com/FriendsofECCE/ECCE/tree/main/tests/packs/example-foo)
and tested with ECCE. Copy it and change it.

**What you write**

| File | What it does |
|------|--------------|
| `pack.txt` | name, version, list of files |
| `resource.xml` | the entry in the New menu |
| `cap/<Code>.edml` | theories, run types, file names, names of the scripts |
| `codereg/<code>theory.dlg` | the Theory Details panel, one line per setting |
| `parsers/ai.<code>`, `<code>.tpl` | write the input file |
| `parsers/<code>_job.py` | the line of the job script that runs the program |
| `parsers/<code>.launchpp` | runs before a launch; may do nothing |
| `parsers/<code>.desc` and one script per result | read the output |
| `parsers/<code>.expt` | imports an output made outside ECCE |

**Make, install, remove**

    python3 tools/packs/build_pack.py my-pack/pack.txt out
    ecce-pack install out/Foo-1.0.0.zip
    ecce-pack remove Foo

**Share it.** Send the zip, or put the folder in `packs/` of the source and open a pull request.

**What still needs a change in ECCE's source** is listed at the end of the full
instructions: for example, the translation of methods and basis sets in recipes is written in C++.
