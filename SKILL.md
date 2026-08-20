---
name: schemdraw-skill
description: Generate or update schematic-style circuit/connectivity/block diagrams programmatically using the schemdraw Python library (github.com/cdelker/schemdraw). Use when asked for a "circuit diagram", "block diagram", "connectivity diagram", "wiring diagram", or to write/update a schemdraw script. This is for standalone illustrative diagrams (docs, READMEs, reports) — not a tool for editing real EDA source files (KiCad .kicad_sch/.kicad_pcb, Eagle, Altium, etc.); if the project has those, they must be edited through their own native tools, never by hand-editing or by drawing over them with schemdraw.
---

# schemdraw

`schemdraw` (https://github.com/cdelker/schemdraw) draws schematic-style diagrams
programmatically in Python: circuits, logic/digital timing diagrams, state machines,
and flowcharts. It's good for a standalone illustrative diagram to drop into docs — it
is **not** a CAD tool and should never be used as a substitute for editing a project's
real schematic/PCB files if it has them (KiCad, Eagle, Altium, ...). Those go through
their own native tools; schemdraw only produces a picture.

## Setup — the venv lives in this skill folder, not the target project

Don't install schemdraw into a system/base Python, and don't create a per-project venv
either — this skill carries its **own** venv at `.venv` right next to this `SKILL.md`
(i.e. wherever this skill folder is checked out — `~/.claude/skills/schemdraw-skill/.venv`
for a user-wide install, or `<project>/.claude/skills/schemdraw-skill/.venv` if this
skill is checked out per-project), with pinned versions in this folder's
`requirements.txt`. One venv, reused across every project this skill is used in — target
projects should not get their own `scripts/.venv`/`requirements.txt` for this.

```bash
# one-time, inside this skill's own folder (already done if .venv exists here)
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# run a diagram script that lives in some OTHER project, using THIS venv's interpreter:
~/.claude/skills/schemdraw-skill/.venv/bin/python3 /path/to/that/project/scripts/diagram.py
```

`cairosvg` converts schemdraw's SVG output to PNG — useful when the target project has
no system SVG→raster tool (`rsvg-convert`/`inkscape`/`imagemagick`) installed, which is
common. Always run diagram scripts through this skill's venv interpreter (its full path,
since the target project's cwd won't have `.venv` in it), never a bare `python3`.

## Basic pattern

```python
from pathlib import Path
import cairosvg
import schemdraw
import schemdraw.elements as elm

OUT_DIR = Path(__file__).resolve().parent.parent / "docs"   # adapt to the project's convention
OUT = str(OUT_DIR / "my-diagram.svg")

with schemdraw.Drawing(file=OUT, show=False) as d:
    d.config(fontsize=9, lw=1.6, margin=3)   # drawing-wide style defaults
    d += elm.Resistor().right().label('R1')
    d += elm.Ground()

d.save(OUT)
cairosvg.svg2png(url=OUT, write_to=str(OUT_DIR / "my-diagram.png"), scale=2)
```

- Always compute output paths from `__file__` (or an explicit project-root constant),
  never hardcode an absolute path from wherever the script happened to be first
  drafted — a script that only works from one specific machine/directory is a bug.
- `with schemdraw.Drawing(...) as d:` is the drawing context; `d +=` (or assigning
  `elm.X().at(...)`) adds an element and advances the "drawing cursor."
- Backends: default is SVG (fast, used above); `schemdraw.use('matplotlib')` or
  `Drawing(canvas='matplotlib')` renders raster/PDF directly instead, if preferred over
  the cairosvg conversion step.

## Placement & anchors

```python
elm.Resistor().up()            # direction chaining: .up()/.down()/.left()/.right()
elm.Resistor().at(other.end)   # place at a specific point or another element's anchor
elm.Diode().to(resistor.start) # stretch a 2-terminal element to an endpoint
elm.Line().tox(cap.start)      # extend horizontally/vertically to a coordinate
elm.Resistor().length(1.5)     # exact length
q.base                         # access a named anchor after placement
q.anchors                      # dict of anchors relative to origin, before placement
elm.Diode().flip()             # mirror; .reverse() flips direction instead
d.push(); ...; d.pop()         # save/restore cursor position+direction
with d.hold(): ...             # same, as a context manager
```

## Multi-pin blocks (`Ic`/`IcPin`)

For a component with named pin groups — an MCU, connector, or any block with several
labeled pins per side:

```python
u1 = elm.Ic(pins=[
    elm.IcPin(name='D0-D3', side='left', slot='1/3', pin='2-5'),
    elm.IcPin(name='SDA', side='right', slot='1/2', pin='18'),
    elm.IcPin(name='SCL', side='right', slot='2/2', pin='19'),
], edgepadW=1.8, edgepadH=1.1, leadlen=2.4)
u1.label('MCU\nU1', loc='bottom')

d += u1
target = u1.absanchors['D0-D3']   # world-space (x, y) of this pin group, once placed
```

- `side` is `'left'/'right'/'top'/'bottom'`; `slot` is `'i/N'` (position i of N along
  that side); `pin` is the label text shown next to the lead (can be a range string).
- `absanchors['name']` gives the placed, world-space position of a named pin — use it to
  route wires (`elm.Wire().at(src).to(dst)`) out to other blocks placed elsewhere. This
  is the pattern to reach for whenever a diagram groups many signals onto one big block
  and fans them out to smaller blocks, rather than drawing every individual wire/pin.

## Styling

`d.config(fontsize=, lw=, color=, font=, background=, unit=)` sets drawing-wide defaults
(`unit` = default 2-terminal element length). Per-element overrides win over
`d.config()`. `schemdraw.theme('dark')` (and other named themes) is available for
dark-mode variants.

## Workflow

1. Check whether the target project already has a schemdraw script/convention (existing
   `scripts/*.py`, an existing `docs/*.svg`) — match its layout style and output
   location rather than inventing a new one.
2. Write/edit the script, run it via the venv's `python3`, and confirm it writes both an
   `.svg` and a `.png` (via `cairosvg`, unless the project already handles PNG export
   some other way).
3. View the PNG (e.g. with a file-reading tool that can render images) to sanity-check
   layout before calling it done — text overlap and off-canvas elements are easy to
   introduce when adding new blocks.
4. If a README or doc page embeds the diagram by path, no further step is needed;
   otherwise mention where the output files landed.
