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
    # bgcolor='white' matters: schemdraw's default background is transparent, which is
    # invisible/unreadable on a dark-themed viewer (GitHub dark mode, dark terminal, ...).
    # Always set it explicitly for any diagram meant to be viewed outside your own editor.
    d.config(fontsize=9, lw=1.6, margin=3, bgcolor='white')
    d += elm.Resistor().right().label('R1')
    d += elm.Ground()

d.save(OUT)
# background_color= here is redundant with bgcolor above but cheap insurance —
# keep both so the PNG is never transparent even if the SVG-level setting is ever dropped.
cairosvg.svg2png(url=OUT, write_to=str(OUT_DIR / "my-diagram.png"), scale=2, background_color='white')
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

`d.config(fontsize=, lw=, color=, font=, bgcolor=, unit=)` sets drawing-wide defaults
(`unit` = default 2-terminal element length; the background color param is **`bgcolor`**,
not `background` — passing `background=` raises `TypeError: unexpected keyword argument`
on schemdraw 0.23). Per-element overrides win over `d.config()`. `schemdraw.theme('dark')`
(and other named themes) is available for dark-mode variants.

## Gotchas that cause overlapping/broken-looking output

These were each hit and fixed while building a real diagram (a Teensy 4.1 + JST-XH
connector block diagram) — worth checking for whenever a render looks wrong:

- **A zigzag element (`Resistor`, `Inductor`, etc.) squeezed into a short `.to()` span
  renders diagonally/skewed, not compressed-but-straight.** `elm.Resistor().at(p1).to(p2)`
  is meant to stretch the element between two points, but if the requested span is short
  relative to the element's natural drawn size, the result visibly tilts even when `p1`
  and `p2` share the same x (i.e. a "vertical" resistor renders leaning). Symptom: a
  resistor that should run straight up/down instead cuts diagonally across neighboring
  elements. **Fix: never rely on `.to()` (or the unset default length, which is ~3 units
  and will silently overshoot through whatever sits below/beside it) for a short jog.**
  Route the zigzag element with an explicit `.length()` in its natural direction
  (`.right().length(1.8)`, somewhere with open space), then use a plain `Line()` — not
  another zigzag element — for the short connecting jog; a straight `Line` has no fixed
  decorative pattern, so any length (even sub-1-unit) renders correctly.
- **Two same-shaped elements routed to the same coordinate from different pins will
  overlap/coincide along their shared span.** E.g. two pullup resistors both jogging up
  to the same rail at the *same* x. Give each its own x lane (different `.length()` on
  their horizontal run) so their vertical jogs land at different x.
- **An unset resistor `.length()` is long enough to overshoot several pin-rows.** Always
  set `.length()` explicitly on 2-terminal elements placed near other content, rather
  than trusting the default to "just fit."
- **`IcPin`-based blocks: label text can run into the pin's own lead/circle** if the box
  is sized only by `edgepadW`/`edgepadH` — those don't auto-grow to fit label text length.
  Either widen `edgepadW` generously or shift the label left with `ofst=(-n, 0)` (or both).
- **A `.label()` chained onto a *rotated* element (e.g. `elm.Ground().down()`) does not
  use the global `loc='right'/'bottom'` direction you'd expect** — `loc` is relative to
  the element's own (rotated) local frame, so `loc='right'` on a `.down()`-oriented
  element can land the text somewhere unintuitive (observed: overlapping the symbol
  itself, or off to an unexpected side). **Fix:** for anything already rotated, skip the
  chained `.label()` and instead place a standalone `elm.Label().at(absolute_point)` —
  query the element's `.absanchors[...]` (or `.absanchors['start']`/`.absanchors['end']`)
  for its placed position and compute an offset in global coordinates by hand.
- **Non-ASCII arrow glyphs (`→`, `←`) render as a tofu/box glyph under cairosvg's default
  font**, even though other Unicode (em dash `—`, ellipsis `…`, `×`, `Ω`) rendered fine in
  the same drawing. Use `->`/`to` in label text instead of a Unicode arrow.
- **Crowded pin rows**: if labels near adjacent same-side IC pins collide, the general fix
  is `pinspacing=` on the `Ic(...)` call (e.g. bump from the ~0.6 default to `0.9`) — since
  most other coordinates in a well-built script are derived from `absanchors[...]`, this
  one change ripples through and fixes spacing everywhere without hand-tuning every label.

## Debugging overlaps by cropping

The full diagram PNG is often too dense to spot a small text/geometry collision at a
glance. Crop the suspect region with Pillow (already a transitive dep pulled in by
nothing here — install it into this skill's venv the same way as schemdraw/cairosvg if
it's missing) before deciding a fix worked:

```python
from PIL import Image
im = Image.open("docs/my-diagram.png")
im.crop((x0, y0, x1, y1)).save("/tmp/crop.png")   # pixel coords, in the *rendered* PNG
```

Then view the crop. This caught several collisions (a resistor tilted into a header's
pin column, a label overlapping its own ground symbol) that were essentially invisible
in the full-page view but obvious once cropped in.

## Workflow

1. Check whether the target project already has a schemdraw script/convention (existing
   `scripts/*.py`, an existing `docs/*.svg`) — match its layout style and output
   location rather than inventing a new one.
2. Write/edit the script, run it via the venv's `python3`, and confirm it writes both an
   `.svg` and a `.png` (via `cairosvg`, unless the project already handles PNG export
   some other way). Set `bgcolor='white'` (see Styling) unless the project's diagrams are
   deliberately transparent/dark-themed.
3. View the PNG (e.g. with a file-reading tool that can render images) to sanity-check
   layout before calling it done — text overlap and off-canvas elements are easy to
   introduce when adding new blocks. For anything suspicious, crop in (see above) rather
   than trusting a glance at the full page — several real overlaps were only visible once
   zoomed in on the specific region.
4. If a README or doc page embeds the diagram by path, no further step is needed;
   otherwise mention where the output files landed.
