# codon

**A visual programming language with three atoms, and a slider that turns it back into Python.**

Open it: **[grassyhilltop.github.io/codon](https://grassyhilltop.github.io/codon/)** · no install, works from a double-clicked file

---

Most visual languages ask you to believe that the picture is the program. codon makes the
opposite argument: the picture and the program are the *same object*, and you should be able to
watch one become the other. Drag the slider at the top of the page and the drawing tightens,
column by column, into the plain Python it always was.

It is a working programming canvas — cells, wires, a conditional, real Python inside any cell —
but it is aimed squarely at one job: **prototyping small programs, and especially small neural
networks, fast enough to see what they are doing.** The whole design is bent toward the moment
where someone stops treating a model as a black box. And because the drawing is only ever a
projection of code, what you learn here is not a dialect you have to unlearn later: the slider
hands you the Python, and that is the thing that transfers.

It may also be a decent on-ramp to **mechanistic interpretability**. If you want to reason about
what is happening inside a model, you first need working intuitions about the pieces — a weight,
an activation, a sign, a path through a graph — and you need them in a form that maps onto real
systems rather than onto a toy. Drawing those pieces, watching values ride the wires, and then
reading the same thing as code is a cheap way to get there.

### Why it exists

This came out of trying to teach how AI actually works to people who are not computer science
majors: designers, biologists, clinicians, undergraduates who have written a little Python and
stopped. The usual on-ramps ask them to accept a stack of abstractions on faith, which is exactly
the habit you do not want in anyone who will later have to judge whether a system is safe.

The bet is simple. **To build AI that is useful and safe, you have to understand how its building
blocks work** — the LEGO bricks of the thing, not the marketing description of it. A neural
network is a small number of very plain parts, repeated. codon tries to make those parts, and the
fact that they are plain, hard to miss.

![the isomorphism slider](docs/media/morph.gif)

That is a two-layer neural network on the left and this on the right, with nothing added or
removed in between:

```python
dose = 0.5
m1 = 2.6
c1 = -0.1
h1 = relu(m1 * dose + c1)      # a wire IS the substitution of an argument
m2 = -2.6
c2 = 2.5
h2 = relu(m2 * dose + c2)
w3 = 0.9
w4 = 0.9
c3 = 0.1
y = w3 * h1 + w4 * h2 + c3
loss = (y - target) ** 2
```

Each column is a file. At the right-hand end of the slider each column has grown a tab, because
that is what a column always was.

---

## The spec, in one picture

![the three atoms](docs/media/atoms.svg)

### The three atoms

**1. CELL.** A named box with one line inside it. In its simplest form that is all it is:

```
fan  42
```

Give it arguments and the first line becomes a def line: the name, then its arguments as small
text fields on that same line, each with its own socket directly above it, and the body folded
out underneath, with the answer on the line that produces it.

```
h1  [x] [m1] [c1]
return relu(m1 * x + c1)          1.2
```

The body can be a literal, an expression, or a page of real Python.

**2. WIRE.** A path from one cell's output to one of another cell's argument boxes. A wire is
not a suggestion of dataflow; it is literally the substitution of that argument by the source
cell's name. Wire `dose` into `h1`'s `x` and the Python reads `relu(m1 * dose + c1)`.

**3. GATE.** A wire with an opinion: a switch, drawn the way a schematic draws one, with two
terminals, a blade, and a dashed control link out to the condition that throws it. It is a ladder
rung turned ninety degrees, so when it is closed there is one unbroken conductor running from the
socket, through the blade, to the axon. This is the only conditional in the language.

### The two rules, which cost no atoms

**NAME.** A name is a wire with no ink. A cell reaches another by writing its name, so a graph
with ten thousand references is not a graph with ten thousand drawn lines. A named cell may name
itself, which gives you recursion without a Y combinator.

**NEST.** Cells hold cells. This is the escape hatch from the Deutsch limit ("you can't have
more than 50 visual primitives on the screen at once") and the only reason any of this survives
past one screenful.

### What is deliberately *not* an atom

**A value is not an atom. A value is a cell that has finished computing.** v0.02 had four atoms
because `value` felt primitive. It isn't: a literal is just a cell whose one line happens to
contain no free variables, and collapsing it into `cell` removed a concept without removing any
power. Three atoms is the current floor.

**A neuron is not an atom either.** It is a cell whose one line happens to be
`relu(m * x + c)`. If a neuron needed its own block, the kernel would be lying about what a
neural network is. Everything else you would expect (button, clock, slider, display,
send/receive, register) is a *molecule*: a cell in a costume, openable to show it was only ever
cells.

---

## The five design decisions that matter

### 1. Operators are typed, not wired

Pure Data makes `+` a box, so a one-line formula becomes a wire-tree and a real patch becomes the
thing its own community calls spaghetti. Pd's answer was to add `[expr]`, a box you type an
expression into. Excel never made the mistake and reached hundreds of millions of users. Factorio
needs exactly three combinator types forever, because each one holds a whole expression.

So in codon, a cell's face is a line of text. `a + b` is typed. You wire *cells*, not arithmetic.

### 2. Colour is a scarce resource, so sign is a glyph

Half of any real mechanism is suppression, and a notation that cannot draw inhibition is drawing
half a system. Biology (SBGN) uses a bar-head, ladder logic uses a normally-closed contact,
digital logic uses an inversion bubble, Petri nets use an inhibitor arc. They are all the same
idea, and none of them is colour.

codon puts the minus sign **on the wire**, as a glyph, selectable in settings between all four
traditions. The consequence is the good part: the cell's own line never has to say `not`.

```python
power = True
fault = not power     # the "not" is the bar-head on the wire, not text in the cell
alarm = not fault
```

The cell says only what it reads; the wire says what happens on the way. Two inverting wires in
series read as a double negative on the page, exactly as they do in the code.

That frees colour to carry exactly one meaning, everywhere in the language: **this is live right
now.** Which brings us to:

### 3. Events are dots that travel

A button press is one bit. So it is drawn as one dot, moving down the wire at a speed you can
follow, lighting the wire as it goes and the cell when it lands. Pd taught a generation what a
"bang" is; this is a bang you can point at.

![a bang travelling the wire](docs/media/bang.gif)

### 4. A conditional should look like a switch

Shannon's 1937 thesis showed that all of Boolean logic falls out of switches in series and
parallel, and it is still the cleanest way to explain conditionality to someone who has never
programmed. So the gate is a switch: two terminals, a swinging blade, and a dashed control link
reaching out to the condition that operates it. It stands vertically, which matters more than it
sounds: the socket, the blade and the axon all sit on one line, so a closed gate is visibly one
unbroken conductor and an open one is visibly a break in it. You can also click it and throw it
by hand.

![the gate opening and closing](docs/media/gate.gif)

### 5. Hover anything and everything it touches lights up

Excel's real superpower is that a spreadsheet with 10,000 dependencies does not look like
spaghetti, because the wires are invisible until you ask. codon borrows the ask: hover a name and
every place it lives (the cell that owns it, every argument box bound to it, every occurrence in
every line of code, every wire carrying it) lights up at once.

![brushing](docs/media/brush.gif)

---

## What a name means, exactly

Every visual language eventually has to answer "is this `y` the same as that `y`", and most of
them dodge it. codon's answer is the one a spreadsheet gives:

- **One page is one namespace.** Every cell's name is a global, visible to every other cell.
- **A wire into an argument slot means "put that name here".** It is substitution, not a call.
- **Columns arrange the page. They do not scope anything.** `y` in one column and `y` in another
  are the same `y`, for the same reason two paragraphs of one document are the same document.

So a neuron whose body reads `relu(m * x + c)`, with `m1`, `dose` and `c1` wired into its three
sockets, is exactly this and nothing more:

```python
dose = 0.5
m1 = 2.6
c1 = -0.1
bend1 = relu(m1 * dose + c1)
```

There is no `make_bend1`, no hidden scope, and nothing a first program has to hold in its head
that is not already on the canvas. The parameters hang off the neuron in the picture and sit
above it in the code, and the two read the same way.

This is a deliberate ceiling, not an oversight. Globals stop scaling somewhere around a few dozen
cells — but the whole point of a first neural network is that it is smaller than that, and the
cost of teaching scope before arithmetic is that arithmetic never arrives. For anyone who wants
real functions, **settings → python view → defs** turns every argument-taking cell into a `def`
and wires the call for you.

Hover any name in the python view and every occurrence lights up, in every column, so "is this
the same variable" is a question you answer by looking rather than by reasoning.

---

## Does it hold at scale?

Here is Karpathy's microGPT, whole, in one screen. Eight cells, five columns, about 250 lines of
CS-101 Python. The column is the file, the cell is the block, the cell's face is its `def` line,
and every cell scrolls. Press run and the executing cell lights up while a bar walks the line
inside it that is currently running.

![microGPT at a glance](docs/media/microgpt.png)

Drag the slider and this becomes five `.py` tabs.

---

## Where the design came from

The kernel is not a guess; it is the narrow band that every independently designed humane minimum
lands in.

| System | Core concepts | Count |
|---|---|---|
| McCarthy's LISP (1960) | atom, eq, car, cdr, cons, cond, quote, lambda, label | 9 |
| λ-calculus, as actually used | variable, abstraction, application, + names | 3+1 |
| Böhm–Jacopini (1966) | sequence, selection, iteration | 3 |
| Smalltalk | objects, messages, classes, instances, methods | ~5 |
| Boolean dataflow (Buck 1993) | fixed-rate actors, SWITCH, SELECT, arithmetic, compare | ~5 |
| **codon** | **cell, wire, gate, + name, + nest** | **3+2** |

Universality itself is cheap: SKI needs two combinators, Iota needs one, Rule 110 needs an 8-row
lookup table. Perlis named the failure mode in 1982: *"Beware of the Turing tar-pit in which
everything is possible but nothing of interest is easy."* Optimising for atom count lands you at
one atom and at unusable. The objective is the smallest set that is still humane.

The one result that decides codon's shape is **Buck and Lee (Berkeley, 1993)**: synchronous
dataflow, boxes and wires with fixed token rates, is deliberately *not* Turing complete. Add one
data-dependent routing actor, a switch steered by a boolean, and the graph becomes Turing
complete. So the entire distance between "a wiring diagram" and "a programming language" is the
gate, and that is why the gate is an atom while a neuron is not.

The full research write-up, with the ten hard-won lessons that shaped the interaction design
(operators must be typeable, evaluation order must be impossible to get wrong, loops are where
pure visual dataflow dies, layout is semantics), is in
**[docs/research-report.md](docs/research-report.md)**.

How it actually got built, including the parts that were wrong and had to be found, is in the
**[design journal](docs/JOURNAL.md)** — the four-atom version, the conditional drawn lying down,
the arguments that appeared twice, and the one invisible SVG that swallowed every click on the
canvas for a day.

The visual grammar owes its discipline to a second survey, of how other fields draw dynamic
systems: SBGN's typed influence arrows, ladder logic's live-highlighted rungs, ISA-101's rule
that colour is reserved entirely for abnormal conditions, and Beck's decision to sacrifice one
dimension globally and never make an exception.

---

## Using it

Click empty paper and type. Everything on the canvas is typeable on a keyboard; there are no
glyphs you cannot produce yourself.

```
fan 42                            a cell holding a literal
h1(x, m1, c1) relu(m1 * x + c1)   a cell with three arguments
gate x > 0                        a switch
slider t 0.5                      a literal with a handle
button                            a source you fire by hand
```

| | |
|---|---|
| drag a port | draw a wire |
| drag one cell onto another | the axon plugs into the socket and connects |
| click a wire | select it; `×` deletes it, `i` flips it to inhibit |
| double-click a cell | its first line opens as the text you typed; edit and press enter |
| hover a cell, click `+` | append an argument |
| click any value | edit it in place |
| double-click a comment | type in it; drag it to move, corner to resize |
| `1` `2` `3` | jump the isomorphism slider |
| `-` `=` `0` | zoom the canvas |
| shift-drag / option-drag | ignore the grid / duplicate |

**Running Python.** A small interpreter ships inside the page and covers CS-101 Python
(assignment, `if`/`elif`/`else`, `for`, `while`, `def`, lists, `print`) with no network and no
install, so a double-clicked file works on a plane. Switch the engine to `real` in settings and it
fetches CPython through Pyodide once, then runs the same cells for real.

**Type-to-code.** Type an intent in plain English (`random number from 1 to 10`, `fizzbuzz`,
`count down from 10`) and you get a working cell, not a stub.

**Deep links.** Any view is a URL:
[`?scene=net&morph=1`](https://grassyhilltop.github.io/codon/?scene=net&morph=1) ·
[`?scene=build`](https://grassyhilltop.github.io/codon/?scene=build) ·
[`?scene=gpt&zoom=0.55`](https://grassyhilltop.github.io/codon/?scene=gpt&zoom=0.55)

---

## Where it is used

codon is the notation behind **[Tiny AI](https://github.com/grassyhilltop/tiny-ai)**
([live](https://grassyhilltop.github.io/tiny-ai/)), a build-it-from-scratch neural network course.
Lab 1 draws its network in codon, brushed together with the rotary knobs, the equation, the
Python, and a LEGO black box in 3D whose bricks are the same four neurons and seven weights.
Hover a weight anywhere and it lights up in all five places at once.

codon does not need that course to be worth reading, and the course does not need codon to work.
They just happen to make the same argument from two directions.

---

## Versions

| | |
|---|---|
| [v0.03](https://grassyhilltop.github.io/codon/) | three atoms, arguments on the border, circuit-standard gate, inhibition glyphs, isomorphism slider, microGPT |
| [v0.02](versions/v0.02.html) | four atoms, settings drawer, first tiny-net |
| [v0.01](versions/v0.01.html) | first sketch |

Each version is a single self-contained HTML file with no build step and no dependencies. The
canvas exports to JSON, and to `.py`.

---

## Status

v0.03, July 2026. A prototype and an argument, not a product. Known edges: the mini interpreter is
a subset and gives up on anything exotic; feedback cycles update on a bang rather than
continuously (deliberately, so that "recalculate" can never mean "hang"); the microGPT scene is
for reading rather than running.

By **[Joel Sadler](https://www.linkedin.com/in/souljadler/)**, built in collaboration with Claude
(Anthropic). Ideas taken, with thanks, from Pure Data, Excel, Smalltalk, Factorio, LabVIEW's
mistakes, SBGN, IEC 61131-3 ladder logic, and Bret Victor.
