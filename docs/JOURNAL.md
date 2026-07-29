# codon design journal

A running log of how this got built, kept deliberately unflattering. Most of the entries below
are things that were wrong and had to be fixed, because that is the part that is usually
deleted and it is the part worth reading.

The short version of the arc: **four atoms became three, a neuron stopped being a special
block, arguments moved twice before landing, the conditional was drawn sideways before someone
pointed out it should stand up, and one invisible SVG quietly broke half the app for a day.**

---

## v0.01 · the first sketch

![v0.01](media/journal-v001.png)

A canvas of boxes with ports. No claim about a minimum set yet, no theory, just the feel of
Pure Data with rounder corners. Two things from this version survived everything since: text
input fields sitting on the cell's own line, and ports drawn as something you plug into rather
than as dots on a rectangle.

## v0.02 · four atoms, and a research report

![v0.02](media/journal-v002.png)

The kernel was proposed as **value, cell, wire, gate**, backed by a literature pass
([the report](research-report.md)) whose one load-bearing result is Buck and Lee 1993: dataflow
plus one data-dependent switch is Turing complete, and without the switch it is a calculator.
That is why the gate is an atom.

What this version got wrong, most of which was only obvious once someone else looked at it:

- **`value` is not an atom.** A literal is a cell whose one line has no free variables.
  Four atoms was one too many and nobody noticed until the question was asked directly.
- **`neuron` was its own kind of box**, with `tanh(w·x + b)` hidden inside it. That is the
  kernel lying about what a neural network is. It also used `·` for multiply, a character you
  cannot type.
- **Sign was carried by colour**, blue for positive and orange for negative, borrowed from
  TensorFlow Playground. It looks fine and it spends the one preattentive channel you have on
  something a glyph can do for free.
- **Emoji and typographic characters everywhere**: `°`, `⌁`, `·py`, `⟵`. On a canvas whose
  whole pitch is "everything here is typeable", that is a broken promise in the first
  five seconds.
- **Arguments were invisible.** You could see that `spin` took something, but not what, or in
  what order.

## v0.03 · three atoms

`value` collapsed into `cell`, `neuron` became a cell whose body happens to be
`relu(m * x + c)`, and the whole file went pure ASCII. Then the interesting failures started.

### Things that were broken and had to be found

**Arguments on the top border collided with their own sockets.** The first attempt put each
argument in a small box straddling the cell's top edge, with its synapse directly above. Both
wanted the same 16 pixels. The fix was to lift the sockets clear, which then made the sockets
look detached from the boxes they fed.

**Literal cells had no input socket at all.** `inCount` returned the argument count, and a
literal has no arguments, so the register demo (a value on a feedback cycle, which is the
entire explanation of what a counter is) silently had nowhere for its wire to land. It looked
fine. It just did nothing.

**Inhibitory wires double-negated.** The gene network was written with bodies like
`not cI and not IPTG` *and* inhibitory wires feeding them, so the two cancelled and the
feed-forward loop reported `True` where it should have reported `False`. The fix was the good
one: if the minus sign lives on the wire as a glyph, the cell's own line must never say `not`.
That is now a design rule rather than a bug fix.

**microGPT crashed the browser tab.** Code cells evaluate on every render, and the mini
interpreter was cheerfully trying to execute 250 lines of transformer, including a recursive
`randn`, on every keystroke. Two fixes: a `noEval` flag for cells that are reading material,
and a wall-clock budget inside the interpreter so no cell can ever hang the page.

**The isomorphism slider collapsed five columns into one.** Columns were being derived by
clustering x positions with a gap threshold, and in the tiny net the cells are close enough
together that the whole graph read as a single column. Scenes now name their columns.

**The morph had a dead frame.** The drawn layer faded out at 48% and the code layer faded in
at 42%, so there was a window where the cells were empty boxes. It read as a glitch. The two
crossfades now overlap generously, and the box outline survives the whole trip so the eye can
follow a cell to its line.

**Every column crossed at once.** Technically correct, visually mush. Columns now leave a beat
apart, so the transition reads as a wave sweeping left to right.

### The first design review

Screenshots came back with a list. The useful ones:

- **The gate was drawn lying down.** Two terminals side by side with the blade swinging up.
  It is a correct schematic symbol and it was the wrong choice, because the flow in codon runs
  top to bottom and the switch ran left to right. Standing it up (a ladder rung turned ninety
  degrees) means the socket, the blade and the axon share one line, so a closed gate is visibly
  one unbroken conductor.
- **Arguments were duplicated.** A cell showed `w1 w2` in little boxes on its top edge *and*
  the same names again in the body line underneath. Two pictures of the same fact. Cells now
  read as a def line: the name, its arguments as fields, and the maths folded out below.
- **The socket stem ran through the cup.** The stem was drawn from the arc's centre downward,
  so a vertical line sat inside the semicircle. Small, ugly, and it took a second pair of eyes.
- **The plug dot was in a weird place.** It was positioned with CSS inside a flex column and
  landed slightly off. Ports are drawn in SVG now, so the socket is a semicircle of radius R
  centred at a point and a plugged axon is a filled dot at *that same point*. Centre on centre.

### The second design review

The list that produced the current version:

- **One invisible SVG was swallowing every click on the canvas.** The wire hit-testing layer is
  a full-size `<svg>` with `pointer-events: stroke` on its paths, but the root element itself
  still captures. Result: click-anywhere-and-type stopped working, and so did the
  describe-code button, and it was not obvious the two were the same bug. One line of CSS.
- **The wires wobbled while dragging a slider.** Argument fields were sized to fit whichever
  was wider, the name or the current value. So `0.3` became `0.35` became `0.4`, the field
  rewidthed, the socket above it moved, and the wire twitched a few pixels. Fields are now
  sized from the name and a typical number only. The value can clip; the geometry cannot move.
- **Sources drew a phantom socket.** `portXs` returned one port for a count of zero, so buttons
  and clocks grew an input cup they could never use.
- **The bindings row was drawn underneath the code.** Variables arriving on wires were rendered
  above the code box, then the highlight layer, which is absolutely positioned, was drawn on
  top of them. They also belonged inside the code in the first place: they *are* code.
- **The answer sat beside the arguments**, where `spin fan | 50.0` reads as though `50.0` were a
  second argument. It now sits on the return line, which is the line that produces it.
- **The palette listed `cell` twice** and described atoms with notes beside them instead of
  showing what you would actually get. Atom tiles are small pictures now.

### Open questions being carried forward

- **Scoping.** Settled for now as: a cell with arguments is a `def` and its arguments are local
  to it; a cell without arguments is a binding at the top level of one file, visible to
  everything. Columns arrange the page, they do not scope. There is a setting to render each
  column as its own `.py` instead, to see whether that reads better. It probably does for
  microGPT and probably does not for a neural network.
- **Argument fields: name or value?** Currently the name, swapping to the live value while you
  hover the cell, with both other options available in settings. Showing both at once (label
  above, value below) is the border style. No clear winner yet.
- **How much of the canvas should be one file.** Cells-become-defs is the default because that
  is what a reader expects. Straight-line substitution produces prettier code for small graphs.
  Both ship.

---

*Kept alongside [the README](../README.md), which is the tidy version.*
