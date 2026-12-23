> **To add a code to ECCE today, see [Adding a computational code](Adding-a-computational-code).** The text below is the original from 2008, kept for its history.

*A readable transcription of [code_reg_slides.pdf](code_reg_slides.pdf)
— the original "ECCE Code Registration" deck, Gary Black, Pacific
Northwest National Laboratory, May 15 2008 — rescued from the Wayback
Machine after the old `ecce.emsl.pnl.gov` link died. The original slide
deck remains available at the link above; this page exists so the
content is readable without downloading a PDF.*

> **2026 note (FriendsofECCE fork):** some file-layout details here are
> 2008-era — the deck's paths sit under `apps/`, this fork's CMake/CPack
> build uses a flat layout instead (no `build/` directory). But the
> actual mechanics — the EDML control file, the `.desc`/parse-script
> pipeline, the Theory/Runtype details-dialog toolkit — are still
> exactly how the current code works, cross-checked against this fork's
> own `nwch.tpl`/`ai.nwchem` and `nwchem.desc`/`nwchem.dipole` files.
> Read this before starting work on adding a new computational code;
> see also the wiki's
> [Quick introduction to where to find things in the code](Quick-introduction-to-where-to-find-things-(in-the-code))
> for this fork's own, shorter map.

## Overview

* The regular ECCE distribution includes everything needed to register a new code or extend support for an existing one — including the complete set of registration files for each already-registered code (NWChem, GAMESS-UK, Gaussian 03/98, AMICA, in the original 2008 set).
* Registering a code needs simple Python and Perl scripting, plus creating/modifying XML and a few custom-format data files.
* There's precedent for how to accomplish each piece from the existing codes, but the design allows other approaches.

### Outline

1. Top-level code registration control file (EDML)
2. Creating GUI details dialogs
3. Input file generation
4. Launch preprocessor
5. Output property parsing

Out of scope for the original deck (and this page): custom GUIs for
chemistry domains that don't fit the electronic-structure model of the
Calculation Editor; custom Calculation Viewer property GUIs/
visualization; code output file importing; job submission file
generation (too platform-specific).

## Calculation setup: the pipeline

Five pieces cooperate to take a structure and a set of theory/runtype
choices to a real input deck:

```
Builder ─┐                              ┌─ Template File
          ├──▶ EDML Control File ──▶ Calculation Editor          │
Basis Set ┘         │                       │        Perl        │
   Tool              │            ┌─────────┼──── Input File Generator ──▶ Input Deck
                      │            │         │
                Theory Details  Runtype    Parameters / Geometry / ESP / Basis Set
                 (Python)      Details       │
                              (Python)   Basis Set Reformatting Script (Perl)
```

The **Builder** and **Basis Set Tool** feed the Calculation Editor a
structure and a basis set; the **EDML control file** tells the
Calculation Editor which Theory/Runtype details dialogs to show and what
the code supports; the Calculation Editor collects Parameters/Geometry/
ESP/Basis Set data and hands it, plus a code-specific **Template File**,
to a Perl **Input File Generator**, which writes the real **Input
Deck**.

## EDML control file

ECCE Data Markup Language — XML-based. Lives in
`$ECCE_HOME/data/client/cap`.

### IntegrationFiles block

Lists all the primary code registration scripts:

```xml
<IntegrationFiles>
    <InputGenerator>ai.nwchem</InputGenerator>
    <Template>nwch.tpl</Template>
    <BasisSetTranslationScript>std2NWChem</BasisSetTranslationScript>
    <LaunchPreprocessor>nwchem.launchpp</LaunchPreprocessor>
    <ParseSpecification>nwchem.desc</ParseSpecification>
    <Importer>NWChem.expt</Importer>
</IntegrationFiles>
```

### DataFiles block

MIME content types for every code input/output file stored on the
Apache data (web) server:

```xml
<DataFiles>
    <Input type="primary" mimetype="chemical/x-nwchem-input" comment="true"
            commentstring="#">nwch.nw</Input>
    <Output type="primary" mimetype="chemical/x-nwchem-output">
            nwch.nwout</Output>
    <Output type="parse" verifypattern="%begin%input"
            mimetype="chemical/x-ecce-parse">ecce.out</Output>
    <Output type="auxiliary" mimetype="chemical/x-nwchem-mo">
            movec.nw_mo</Output>
    <Output type="property" mimetype="chemical/x-gaussian-cube">
            CUBE</Output>
    <Output type="property" mimetype="chemical/x-nwchem-md-trajectory">
            TRJ</Output>
    ...
</DataFiles>
```

### Editor block

GUI details-dialog script names, the theory category/name tree with
each theory's supported runtypes, and the summary field blocks the
Calculation Editor's left-hand summary panel reads:

```xml
<Editor theorydialog="nedtheory.py" runtypedialog="nedruntype.py">
    <Theory category="SCF" name="RHF">
        <runtype>Energy</runtype>
        <runtype>Gradient</runtype>
        <runtype>Geometry</runtype>
        <runtype>Vibration</runtype>
        <runtype>GeoVib</runtype>
        <runtype>Property</runtype>
        <runtype noSpherical="true">ESP</runtype>
    </Theory>
    ...
    <Theory category="DFT" name="RDFT">
        <runtype>Energy</runtype>
        <runtype>Gradient</runtype>
        <runtype>Geometry</runtype>
        <runtype>Vibration</runtype>
        <runtype>GeoVib</runtype>
        <runtype>Property</runtype>
    </Theory>
    ...

    <TheorySummary>
        <item key="ES.Theory.SCF.Direct" label="SCF Integrals"></item>
    </TheorySummary>
    <TheorySummary>
        <item key="ES.Theory.SCF.ConvergenceAlgorithm"
              label="SCF Conv. Algorithm"></item>
    </TheorySummary>
    <TheorySummary topLabel="SCF Convergence-">
        <item key="ES.Theory.SCF.ConvergenceGradient.Value"
              label="Gradient"></item>
        <item key="ES.Theory.SCF.ConvergenceDensity.Value"
              label="Density"></item>
        <item key="ES.Theory.SCF.ConvergenceEnergy.Value"
              label="Energy"></item>
    </TheorySummary>
    ...
    <RuntypeSummary>
        <item key="ES.Runtype.GeomOpt.SearchAlgorithm" label="Algorithm"></item>
    </RuntypeSummary>
    <RuntypeSummary>
        <item key="ES.Runtype.GeomOpt.SearchFor" label="Search for"></item>
    </RuntypeSummary>
    ...
</Editor>
```

Three more blocks round out the file:

* `GaussianBasisSetRules` — controls Basis Set Tool behavior per code.
* `GeometryConstraintRules` — controls the Calculation Editor's Geometry Constraints toolkit.
* `MOOrdering` — controls Calculation Viewer MO computation.

## GUI details dialogs

wxPython-based — the de facto standard GUI toolkit for sophisticated
Python GUI development, and Python bindings onto the same underlying
cross-platform C++ toolkit (wxWidgets) used for every core ECCE
application. Lives in `$ECCE_HOME/codereg` (this fork:
`scripts/codereg`). A `pydi` test script can show details dialogs
standalone, outside ECCE.

ECCE's GUI input-field classes wrap the standard wxPython classes and
add: combining multiple widgets for streamlined development, numeric
range validation, warning/error messaging, communication with the
Calculation Editor for saving/restoring values (ECCE normally only
saves a key/value pair once the user has overridden the default), and
support for read-only invocations that prohibit input field changes.

### Boilerplate details dialog code

```python
from templates import *

class NedTheoryFrame(EcceFrame):
    def __init__(self, parent, title, app, helpURL=""):
        EcceFrame.__init__(self, parent, title)
        panel = NedTheoryPanel(self, helpURL)
        self.Finalize()

class NedTheoryPanel(EccePanel):
    def __init__(self, parent, helpURL):
        EccePanel.__init__(self, parent, helpURL)
        # All dialog input fields created here
        self.AddButtons()

    def CheckDependency(self):
        noop = 0
        # Dependency/constraint logic for dialog here

# main logic
frame = NedTheoryFrame(None,
            title = "ECCE NWChem Editor: Theory Details",
            app = app, helpURL = "")
```

### Input field classes

| Class | Purpose |
|---|---|
| `EcceCheckBox` | toggle for binary state input |
| `EcceComboBox` | drop-down menu for selecting one of several options |
| `EcceSpinCtrl` | type-in field for integers with range validation plus up/down arrow keys |
| `EcceFloatInput` | type-in field for floating point numbers with range validation |
| `EcceExpInput` | specialization of `EcceFloatInput` requiring exact powers of 10 |
| `EcceTextInput` | type-in field for free-form input |

```python
# EcceCheckBox
self.symmetryTog = EcceCheckBox(self, label = "Use Available Symmetry",
                                 name = "ES.Theory.UseSymmetry",
                                 default = True)

# EcceComboBox
qualityChoice = ["Extra Coarse", "Coarse", "Medium", "Fine", "Extra Fine"]
self.quality = EcceComboBox(self, label = "Quality:",
                             name = "ES.Theory.DFT.GridDensity",
                             choices = qualityChoice, default = 2)

# EcceSpinCtrl
self.maxIter = EcceSpinCtrl(self, label = "Max. Iterations:",
                             name = "ES.Theory.SCF.ConvergenceIterations",
                             hardRange = "[0..)", default = 20)

# EcceFloatInput
self.gradient = EcceFloatInput(self, label = "Gradient:",
                                name = "ES.Theory.SCF.ConvergenceGradient.Value",
                                hardRange = "[0..)", softRange = "[1e-10..1e-2]",
                                default = 1e-4, unit = "Hartree")
```

### Dialog layout classes

| Class | Purpose |
|---|---|
| `EcceFrame` | top-level window class, 1 instance per dialog |
| `EccePanel` | top-level container/sizer class, 1 instance per dialog |
| `EcceLineSeparator` | horizontal separator line |
| `EcceLineLabelSeparator` | horizontal separator line with embedded label |
| `EcceBoxSizer` | grid layout of children with a fixed column count, optionally under a labeled separator line and/or inside a framed/labeled box |
| `EcceHBoxSizer` / `EcceVBoxSizer` | horizontal or vertical layout of all children, no frame/label |
| `EcceLineLabelHBoxSizer` / `EcceLineLabelVBoxSizer` | horizontal or vertical layout inside a framed/labeled box |
| `EcceTabPanel` | tabbed notebook page, for maximizing dialog space usage |

### Global variables available to dialogs

Referenced as `EcceGlobals.<variable>`: `Category` (theory category),
`Theory` (theory name), `RunType`, `SymmetryGroup`, `NumElectrons`,
`SpinMultiplicity` (1=singlet, 2=doublet, etc.), `NumFrozenOrbs` (frozen
core), `NumOccupiedOrbs`, `NumVirtualOrbs` (excluded virtual),
`NumNormalModes`.

### `CheckDependency`

A single point in each details dialog to collect all constraint/
dependency logic — streamlines development, no need for a custom event
callback per bit of constraint logic. Every input-field change by the
user triggers it; the field count on these dialogs is small enough that
checking all dependencies on every change isn't a performance issue.
Commonly used to enable/disable fields based on other field values, set
defaults based on other field values, populate an `EcceComboBox`'s
choice list dynamically, or issue warnings dependent on multiple field
values. The plain wxPython `Bind` method still works for individual
constraints when wanted. A previous ECCE details-dialog toolkit used
more "object oriented" per-field callback binding — time showed this
increased effort and complexity versus the single-method approach.

### Putting it together

```python
from templates import *

class NedTheoryFrame(EcceFrame):
    def __init__(self, parent, title, app, helpURL=""):
        EcceFrame.__init__(self, parent, title)
        panel = NedTheoryPanel(self, helpURL)
        self.Finalize()

class NedTheoryPanel(EccePanel):
    def __init__(self, parent, helpURL):
        EccePanel.__init__(self, parent, helpURL)

        geometrySizer = EcceBoxSizer(self, "Geometry", 2)

        self.symmetryTog = EcceCheckBox(self, label = " Use Available Symmetry",
                            name = "ES.Theory.UseSymmetry", default = False)
        geometrySizer.AddWidget(self.symmetryTog)

        self.symmetryTol = EcceFloatInput(self, label = "Tolerance:",
                            name = "ES.Theory.SymmetryTol", default = 1e-2,
                            hardRange = "(0..)", unit = "Angstroms")
        geometrySizer.AddWidget(self.symmetryTol)

        self.useAutoZ = EcceCheckBox(self, label = " Use Automatic Z-matrix",
                            name = "ES.Theory.UseAutoZ", default = True)
        geometrySizer.AddWidget(self.useAutoZ)
        self.panelSizer.Add(geometrySizer)

        self.AddButtons()

    def CheckDependency(self):
        self.symmetryTol.Enable(self.symmetryTog.GetValue())

frame = NedTheoryFrame(None,
            title = "ECCE NWChem Editor: Theory Details",
            app = app,
            helpURL = "http://www.emsl.pnl.gov/docs/nwchem/nwchem.html")
```

## Input file generation

Invocation:

```
<input_generator> -n <base_file_name> -t <template_file> [-p] [-f] [-b] [-q] [-c]
```

* The `template_file` argument is overwritten in place with the generated input file — so it's really a working copy of the EDML-registered template.
* `base_file_name` is used to derive the names of the other input files needed, and the generator must be invoked from the directory those files live in.
* The flags declare which auxiliary files exist: `-p` → `<base>.param` (details-dialog key/value pairs for both theory and runtype, plus special ECCE values like calculation name, annotation, theory, runtype, electron count, charge); `-f` → `<base>.frag` (chemical system, ECCE's standard MVM format); `-b` → `<base>.basis` (basis set, already converted to the target code's format); `-q` → `<base>.esp` (ESP constraints from the Partial Charge editor); `-c` → `<base>.con` (geometry constraints from the Geometry Constraint editor).

Lives in `$ECCE_HOME/scripts/parsers`. ECCE-registered codes generate
input with a Perl script plus a template file, but a developer can use
any mechanism (Python, a compiled executable, no template file at all)
as long as it honors the command-line conventions above.

### Template placeholders

The template file contains `##`-delimited keywords, each corresponding
to either a details-dialog input field's `name` parameter (or a unique
substring of it) or a subroutine name in the input generator script.
Field-name substitution works well for keyword-driven input formats like
NWChem's, poorly for more obtuse ones like Gaussian's route card — those
need the subroutine form instead, which can coerce a combination of
field values into whatever syntax the format actually needs. A template
line whose `##keyword##` has neither a matching field value (not
applicable to the current theory/runtype, or left at its default) nor a
matching/non-empty subroutine result is simply removed from the
generated input file. The input generator is also responsible for
splicing in the other captured input (fragment file, basis set file,
etc.) as a properly formatted whole.

```
# nwch.tpl snippet
Title "##annotation##"        # ECCE user annotation or calculation name given in .param file
Start  ##title##              # ECCE calculation name given in .param file

echo

Memory ##MemorySize## mw      # Details dialog ES.Theory.SCF.MemorySize
##Charge##                    # Input generator script subroutine
##chemsys##                   # Input generator script subroutine to write the chemical system
ecce_print ##parseFile##      # ECCE registered parse file name given in .param file
##basis##                     # Input generator script subroutine to write the basis set

scf
  ##SCFTheory##                        # Input generator script subroutine to format theory category/name
  ##SCFDirect##                        # Input generator script subroutine, see below
  thresh ##SCF.ConvergenceGradient.Value##   # Details dialog ES.Theory.SCF.ConvergenceGradient.Value
  maxiter ##SCF.ConvergenceIterations##      # Details dialog ES.Theory.SCF.ConvergenceIterations
  ##SCFLevel##                         # Input generator script subroutine, see below
end
```

```perl
# ai.nwchem snippet (input generator script subroutine)
#!/usr/bin/env perl

sub SCFDirect {
  local($result);
  $result = $AbiDict{"ES.Theory.SCF.Direct"};

  if ($result eq "" &&
      $AbiDict{"SCF.DiskSize"}) {
    $result = "semidirect filesize ".
              $AbiDict{"SCF.DiskSize"}."000000";
  } elsif ($result eq "Direct") {
    $result = "direct";
  }
  return $result;
}

sub SCFLevel {
  local($shift1, $shift2, $crossover, $result);
  $shift1 = $AbiDict{"LevelShiftSize"};
  $shift2 = $AbiDict{"NewLevelShiftSize"};
  $crossover = $AbiDict{"NewLevelShiftCrossover"};

  if ($shift1) {
    if ($crossover && (! $shift2 )) {$shift2 = 0.0 }
    $result = "level pcg $shift1 $crossover $shift2";
  } else {
    $result = "";
  }
  $_ = $result;
  return $result;
}
```

### Basis set reformatting

Existing support (as of the original 2008 deck) covers NWChem, Gaussian
92/94/98/03, GAMESS, GAMESS-UK, ACES II, AMICA, HONDO, MELDF, MOLCAS,
MOLPRO, Supermolecule, TX93. Reworking an existing reformatting script
for a new code is typically easiest starting from whichever existing
code is closest in basis-set format. Two Perl scripts are needed: the
one named in the EDML file's `<BasisSetTranslationScript>`,
conventionally `std2<code>`, invoked by the Calculation Editor during
input generation; and a script for writing the target code's basis-set
format from ECCE's standard internal format, conventionally
`wr<code>GBS.pm`, invoked by the `std2<code>` script. See `std2NWChem`
and `wrNWChemGBS.pm` in `$ECCE_HOME/scripts/parsers` for a worked
example.

## Launch preprocessor

Augments the generated code input file with any directives that
weren't knowable before the job is actually launched. Invoked with `-p
<param_file>`, where the parameter file holds Job Launcher GUI settings
— run directory, scratch directory, node/processor counts, and so on.
Lives in `$ECCE_HOME/scripts/parsers`. Some codes don't cleanly separate
chemistry-calculation input from job-submission input, which makes this
preprocessing step critical rather than optional; as of the original
deck, the NWChem launch preprocessor script only added the scratch
directory.

## Output parsing

```
Compute Machine  │  ECCE Application Machine
                  │
Code Output       │
    │             │
    ▼             │
Job Monitor ──▶ Text Block 1 ──▶ Parse Script 1 ──┐
    ▲          Text Block 2 ──▶ Parse Script 2 ──┤──▶ ECCE Data Server ──▶ Calculation Viewer
    │              ...             ...            │
Parse         Text Block N ──▶ Parse Script N ──┘
Descriptor        │             (Perl, ECCE Application Machine)
(compute machine)
```

### Parse descriptor

During job execution, the `eccejobmonitor` Perl script scans the output
file for matches against strings named by the parse descriptor file.
When a descriptor's start pattern matches, it buffers data until that
descriptor's end marker is found, then ships the block via SSH from the
compute machine to the `eccejobstore` process on the ECCE application
machine. Lives in `$ECCE_HOME/scripts/parsers`.

```
# nwchem.desc snippet
[TEVEC]
Script=nwchem.te
Begin=task_gradient%begin%total energy
Frequency=all
End=task
[END]

[DIPOLE]
Script=nwchem.dipole
Begin=begin%total dipole
Frequency=all
Lines=2
[END]

[ESPCHARGE]
Script=nwchem.esp
File=##CalcName##.q
Begin=##CalcName##.q
[END]
```

### Properties file

Maps property names (keys) to a data representation, based on the
dimensionality and per-dimension data type. The Calculation Viewer uses
the representation attribute to pick the right property-panel GUI and
how (or whether) to visualize, graph, or raw-display it; descriptive
label and units are also properties-file attributes the Viewer's panels
read. As of the original deck, ~250 properties were listed — the best
strategy for a new one is to find an existing entry close to it. Lives
in `$ECCE_HOME/data/client/config`.

```
#class     user_label                  prop_key    units       representation
######     ##########                  ########    #####       ###############
#
Energy     Zero Point Energy           EZEROPT     Energy      PropValue
Energy     Total Energy Vector         TEVEC       Energy      PropTSVector<Geometry Step>
Energy     Kinetic Energy Vector       KEVEC       Energy      PropTSVector<Geometry Step>
Energy     Potential Energy Vector     PEVEC       Energy      PropTSVector<Geometry Step>
Energy     SCF Energy Vector           ESCFVEC     Energy      PropTSVector<Geometry Step>
Energy     DFT Energy Vector           EDFTVEC     Energy      PropTSVector<Geometry Step>
Energy     MP2 Energy Vector           EMP2VEC     Energy      PropTSVector<Geometry Step>
#
Charge     Mulliken Charges            MULLIKEN    Charge      PropVector<Atom>
Charge     Mulliken Shell Charges      MLKNSHELL   Charge      PropVector<Unknown>
Charge     Electron Density at Nuclei  EDENS       EFieldGrad  PropVector<Atom>
Charge     Fermi Contact               FERMI       MHertz      PropVector<Atom>
Charge     ESP Charge Fitting          ESPCHARGE   Charge      PropTable<Atom,Charge>
#
Derived    S**2                        S2          NA          PropValue
Derived    Dipole Moment               DIPOLE      Dipole      PropVector<Coordinate>
Derived    MP2 Dipole Moment           MP2DIPOLE   Dipole      PropVector<Coordinate>
Derived    Quadrupole Moment           QUADPOLE    Quadrupole  PropVector<Unknown>
```

### Parse scripts

`eccejobstore` invokes the right parse script (by name, from the
matching descriptor) with command-line arguments over the buffered data
block; the script reformats the raw output text into the shape the
properties file declares for that key, and `eccejobstore` uploads the
result to the ECCE data server and sends a JMS message notifying
interested applications — the Calculation Viewer(s) already open on
that calculation pick it up and display/visualize it. Lives in
`$ECCE_HOME/scripts/parsers`.

Invocation: `<parse_script> <key> <runtype> <theory_category>
<theory_name> <open_shells> >parseOutFile <parseInFile` — note the
parse-out/in files are given via shell redirection (parse scripts read
stdin, write stdout). By convention `<key>` is passed as a literal `.`
placeholder, left over "for historical reasons" — parse scripts already
know or determine the key they need for the output file. Most parse
scripts load only the command-line arguments they actually need, and
many need none at all.

Four basic parse-output formats, keyed to the data representation:

<table>
<tr><th>Scalar</th><th>Table</th><th>Vector</th><th>Vector of Tables</th></tr>
<tr><td>

```
key:
size:
values:
END
```

</td><td>

```
key:
size:
rowLabels:
columnLabels:
values:
END
```

</td><td>

```
key:
size:
columnLabels:
values:
END
```

</td><td>

```
key:
size:
vectorLabels:
rowLabels:
columnLabels:
values:
END
```

</td></tr>
</table>

#### Worked example: `nwchem.dipole`

Reformats a data block already extracted from `ecce.out` via the parse
descriptor:

```
task_optimize driver task_gradient scf%begin%total dipole%3%double
4.38894415454724e-01 3.91321140865017e-01 -4.38827528892410e-01
```

...into the format the properties file specifies for `DIPOLE`:

```
key: DIPOLE
size:
3
rowLabels:
x y z
values:
1.02648373484354 1.1658016598219 -1.07813172811085
units:
Debye
END
```

```perl
#!/usr/bin/env perl
# Force output to be flushed
$| = 1;

$label = <STDIN>;
chop($label);
$line = <STDIN>;
chomp($line);
@values = split(/ +/,$line);
##########################################################
#  convert atomic units to debye
##########################################################
$size = @values;
for ($i = 0; $i < $size; $i++) {
  $values[$i] = 2.541766*$values[$i];
}
##########################################################
# for mp2, both the mp2 and scf dipoles are output
##########################################################
$label =~ /(\S+)%begin/;
$prebegin = $1;  # might be task_<tasktype> or a theory type

if ($prebegin =~ /mp2/) {
  $key = "MP2DIPOLE";
} else {
  $key = "DIPOLE";
}

print "key: $key\n";
print "size:\n3\n";
print "rowlabels:\n";
print "x y z\n";
print "values:\n";
foreach $i (@values) { print " $i"; }
print "\nunits:\nDebye\n";
print "\nEND\n";
```

#### Worked example: `nwchem.esp` (table data)

Reformats a `<CalcName>.q` file:

```
  3    3
O    0.000000    0.000000   -0.012125   -0.824086   -0.823655   -1.638648
H   -0.078299    0.000000    0.048499    0.412455    0.412240    0.000000
H    0.078299    0.000000    0.048499    0.411631    0.411415   -1.618905
```

...into:

```
key: ESPCHARGE
size:
3 3
rowLabels:
1 2 3
columnLabels:
ESP RESP CRESP2
values:
-8.2408600000000000e-01 -8.2365500000000000e-01 -1.6386480000000000e+00 4.1245500000000000e-01
  4.1224000000000000e-01 0.0000000000000000e+00 4.1163100000000000e-01 4.1141500000000000e-01 -
  1.6189050000000000e+00
units:
e
END
```

```perl
#!/usr/bin/env perl
# Force output to be flushed
$| = 1;

# read the data from stdin:
$line = <STDIN>;
$line =~ s/^\s*//;
$line =~ s/\s*$//;
($natom,$ncol) = split(/ +/,$line);
$icnt = 0;
@charges = ();
while (<STDIN>) {
  last if ($icnt >= $natom);
  $line = $_;
  $line =~ s/^\s*//;
  $line =~ s/\s*$//;
  @values = ();
  @values = split(/ +/,$line);
  for ($i = 4; $i<4+$ncol; $i++) {
    push(@charges, $values[$i]);
  }
  $icnt++;
}
#
# Print out the data in standard format.
#
print "key: ESPCHARGE\n";
print "size:\n";
print $natom . " " . "$ncol\n";
print "rowlabels:\n";

for ($i=1;$i<=$natom;$i++) {
  print "$i ";
  if ($i % 12 == 0 &&  $i < $natom - 1) { print "\n";}
}
if ($ncol == 5) {
  print "\ncolumnlabels:\nESP CESP RESP CRESP CRESP2\n";
} elsif ($ncol == 4) {
  print "\ncolumnlabels:\nESP CESP RESP CRESP\n";
} elsif ($ncol == 3) {
  print "\ncolumnlabels:\nESP RESP RESP2\n";
} elsif ($ncol == 2) {
  print "\ncolumnlabels:\nESP CESP\n";
} elsif ($ncol == 1) {
  print "\ncolumnlabels:\nESP\n";
}
print "values:";
$icnt = 0;
for ($i=0; $i<= $#charges; $i++) {
  if ($icnt % $ncol == 0) {print "\n";}
  printf("%.15e ",$charges[$icnt]);
  $icnt++;
}
print "\nunits:\ne\n";
print "END\n";
```
