# codon — finding the minimum atom set
### Research report & v0.02 design rationale · July 2026

---

## 1. The question

You asked: for a canvas language where everything is a living cell — cells store values, have input/output ports, contain typed code (eventually real Python), and chain via wires — what is the *minimum set of atoms* that reaches full Turing power? And where are the gaps in the set you sketched (values, cells/functions, wires/flow)?

Short answer up front: **your instuition is essentially a theorem.** The set {value, cell, wire} plus one more thing — a *data-dependent gate* on the wires — is provably Turing complete, and every addition beyond that is a usability decision, not a power decision. The literature is unusually unanimous about which usability additions pay for themselves: **names, a first-class conditional, and literals.** Everything below is the evidence.

---

## 2. What theory says: two regimes, and a cliff between them

### 2.1 The tarpit regime (1–2 atoms)

Universality is astonishingly cheap. SKI combinator calculus needs **two atoms** (S and K — I is derivable). Chris Barker's *Iota* needs **one**. subleq (one-instruction computers), Rule 110 (an 8-row lookup table, proven universal by Matthew Cook in 2004), Conway's Life (2 states, 1 rule), and Brainfuck (8 instructions) all clear the Turing bar. None of them are languages a human should write. Alan Perlis named the failure mode in Epigram #54 (1982):

> "Beware of the Turing tar-pit in which everything is possible but nothing of interest is easy."

The lesson for codon: *do not optimize for atom count.* Optimizing for count lands you at 1 and at unusable. The real objective is the smallest set that is still *humane*.

### 2.2 The humane regime (5–9 concepts) — where every survivor clusters

Independently designed humane minima land in the same narrow band:

| System | Core concepts | Count |
|---|---|---|
| McCarthy's LISP (1960) | atom, eq, car, cdr, cons + cond, quote, lambda, label | 9 |
| λ-calculus (practical use) | variable, abstraction, application (+ names, added by every descendant) | 3+1 |
| Böhm–Jacopini (1966) | sequence, selection, iteration | 3 |
| Smalltalk | objects, messages, classes, instances, methods | ~5 |
| Boolean dataflow (Buck 1993) | fixed-rate actors + SWITCH + SELECT + arithmetic + comparison | ~5 |
| C (conceptual core) | values/types, expressions, functions, if, loops, pointers | ~6 |

McCarthy is the sharpest datapoint: he *knew* two combinators would do, and chose nine primitives anyway — adding `quote` (literals), `cond` (a first-class conditional, his proudest invention), and `label` (naming, so recursion doesn't need the Y combinator). Alan Kay's "Maxwell's equations of software" awe (ACM Queue, 2004) is aimed at exactly this set — the beauty response you want comes from the *nine*, not from the two.

### 2.3 The theorem that matters most for codon

Your "wires + branching gives conditionality" intuition is **Buck's theorem** (J. Buck & E. Lee, Berkeley, 1993): synchronous dataflow — boxes and wires with fixed token rates — is deliberately *not* Turing complete (it's a calculator; everything is statically schedulable). Add just **two data-dependent routing actors — SWITCH and SELECT** (a boolean token steers a value down one of two paths, or merges from one of two paths) — and the graph becomes Turing complete. A universal Turing machine can be built from switch, select, add, subtract, and compare.

So the *entire* gap between "wiring diagram" and "programming language" is one atom: **the gate**. This is the same result as Shannon's 1937 thesis (series switches = AND, parallel = OR — all of Boolean logic from wire topology alone, the thesis Howard Gardner called "possibly the most important master's thesis of the century"), and the same result as Böhm–Jacopini (selection is one of only three necessary control forms; your loop is a *cycle in the graph*, their iteration).

### 2.4 What events and time are (answer: not atoms)

The actor model (Hewitt 1973) and Smalltalk settle this cleanly. An **event is just a message arriving on a wire** — it is the wire's semantics, not a separate thing. A **clock is a cell with no inputs that emits messages** — a source. A **button is a human-fired clock.** Alan Kay (squeak-dev, 1998):

> "The big idea is 'messaging' — that is what the kernal of Smalltalk/Squeak is all about."

Time and events are therefore *derived*: they cost you zero atoms. What they do cost is a semantic decision (see §6.2 on evaluation order).

---

## 3. What history says: lessons learned the hard way

Each of these was paid for in a real system's failure or retrofit.

**L1 — Operators must be typeable text, never boxes.** Pure Data makes `+` a box; a one-line formula becomes a wire-tree. The community verdict is embedded in Pd itself: the `[expr]` object — *a box you type a C-like expression into* — had to be added and is now built-in. Excel (typed formulas in boxes) reached ~750M users; Pd reached musicians who tolerate it. "Blueprints from Hell" is mostly arithmetic drawn as nodes. → In codon, a cell's face is a line of text; `a + b` is typed, not wired.

**L2 — Named references are the invisible wires that scale; drawn wires are the visible ones that teach.** Excel references (`A1`, `SUM(B2:B10)`) are wires without ink — that's why a spreadsheet with 10,000 dependencies doesn't look like spaghetti. The EEs made the same call: schematic capture *died* in the 1990s when Verilog/VHDL (typed, named nets) displaced drawn wires, even at an initial performance cost — practitioners' words: "you really have a lot of wires on this page, and which ones end up where?" Smalltalk message-sends and function calls in text are the same mechanism. → codon needs both: drawn wires while a patch is small (they teach dataflow), and `send/receive` named channels as the sanctioned invisible wire — which, note, you already had in v0.01. It's not a convenience; it's the scaling atom.

**L3 — The Deutsch limit is real and is beaten by nesting, not zoom.** "You can't have more than 50 visual primitives on the screen at the same time" (L. Peter Deutsch). Max/LabVIEW retrofitted subpatches too late to save their reputations. → Cells must contain cells from day one (your biology metaphor already says this — organelles).

**L4 — Evaluation order must be impossible to get wrong.** Pd's hot/cold inlets, and fan-out order depending on *the order wires were created*, is the single most-documented beginner trap in dataflow. LabVIEW had to bolt on "sequence structures." Excel has no observable order at all — change a value, everything recalculates ("twinkling lights", Nardi & Miller 1991). → codon should be recalc-on-change (Excel semantics) for values, with explicit fire events only where the user asks for them (buttons, clocks).

**L5 — Loops are where pure visual dataflow dies; text loops are where transfer to Python lives.** Pd's `[until]` freezes the app if you mis-wire it. A Norwegian study of Scratch→Python transition found students who'd used `repeat` blocks for years *failed to even recognize* `for` and `while` as loops. → Feedback cycles belong in the visual layer for *state and iteration between cells*; `for x in ...:` belongs as text *inside* cells, because that string is the thing that transfers.

**L6 — Palettes grow monotonically unless capability lives inside the atoms.** Scratch 3.0: 125 blocks + ~80 extension blocks, because every new capability needs a new block. Factorio needs exactly **three** combinator types forever, because each combinator holds a whole typed expression. Node-RED scaled to industry with one "function node containing JavaScript." → codon's counter-move is your Egg principle: new capability = new *text inside a cell*, never a new atom.

**L7 — The ceiling fix is always lambda.** Scratch's ceiling was fixed by Snap! adding first-class procedures — Brian Harvey's talk is literally titled *"Snap!: Scheme Disguised as Scratch."* Excel became Turing complete in 2021 by adding `LAMBDA` (Microsoft Research: "With LAMBDA, Excel has become Turing-complete"), and recursion arrives by *naming* the lambda. → codon's cell already is a lambda. Keep it first-class: cells as values, cells passed on wires.

**L8 — Show the data, always.** Bret Victor: "the number one thing you can do — more important than live coding or adjustable constants — is to show the data"; "All state must be eliminated or shown." Green & Petre's empirical work found visual programs were often *harder* to read than text — except where the notation shows what text hides: live values and data flow. → Every port and wire in codon should wear its last value. This is codon's entire advantage over a .py file; spend it everywhere.

**L9 — Layout is semantics to humans; automate it.** Petre 1995: expert readability lives in "secondary notation" — alignment, grouping, whitespace — which novices neither produce nor perceive. LabVIEW has no autoformatter and it shows. → Grid snap, column guides, and ASCII-tight alignment aren't polish; they're the visual analog of syntax highlighting. (This is your "more on grid" instinct — it has an academic name.)

**L10 — Text files or death.** LabVIEW's binary VIs broke diff/merge forever; Epic's own docs concede C++ wins at scale because "it is stored as text, making it easier to diff, merge, and share." Enso proved graph↔text isomorphism is *possible* and also that maintaining two first-class syntaxes nearly killed the company (it pivoted to data-prep). → codon's canvas should serialize to readable text (JSON now, ideally a .py-adjacent format later), and the *cheap* 90% of Enso's dream is: canvas as a projection you can always export as real Python.

---

## 4. Existence proofs from real users

- **Minecraft redstone**: dust (wire) + torch (NOT) + repeater + comparator. Kids built CHUNGUS 2 — an 8-bit CPU with 256 bytes of RAM running Tetris and Minecraft-in-Minecraft. Proof of sufficiency *and* of the density wall: it's the size of a skyscraper and runs at 1 Hz. Wires + switches complete; wires + switches **don't densify**.
- **Factorio**: exactly 3 combinator types (arithmetic, decider, constant) + wires → players build full 8-bit computers. The density rescue is that *each box holds an expression* — the strongest direct precedent for codon cells.
- **Zachtronics (TIS-100)**: 13 instructions, 2 registers, sold as entertainment. Constraint is not a cost to users; it's the pleasure. The risk is never "too few atoms," it's "too little density per atom."
- **NAND2Tetris**: 240k+ Coursera learners build Tetris from a single primitive — *only because* each layer is sealed into a named chip before the next. Naming + nesting are what make one atom survivable.
- **Excel**: GPT-2's forward pass has been implemented in pure Excel formulas ("Spreadsheets Are All You Need"); a Doom-style ray-caster exists in .xls. Typed-expressions-in-boxes reaches neural-network expressiveness with no drawn wires at all.
- **TensorFlow Playground**: the direct template for your NN success metric — weights drawn as wires, "thickness denoting absolute magnitude and color indicating sign," per-node activation shown, tagline "you can't break it."
- **micrograd (Karpathy)**: a complete backprop engine in ~100 lines — proof that the *semantics* of your NN goal fits inside CS-101 Python cells.

---

## 5. The menu of candidate minimum sets

**Set 0 — cell + wire (2 atoms).** Cells contain code; wires move messages. Turing complete only because the *text inside* is (this is Node-RED). Honest, scales, but the visual layer teaches nothing — conditionality and state are invisible. A wrapper, not a language.

**Set A — value, cell, wire (3 atoms).** Your sketch; λ-calculus laid on paper (value↔variable, cell↔abstraction, wire↔application). Beautiful, but the visual layer alone is *not* Turing complete — branching exists only as text inside cells. Fine if you accept that; the theory (Buck) says you're one atom short of not having to accept it.

**Set B — value, cell, wire, gate (4 atoms) — recommended.** Add the data-dependent gate: a switch on a wire, steered by a boolean. Now the visual layer itself is Turing complete (Buck 1993), conditionals are visible EE-style (series = AND, parallel = OR — Shannon), loops are cycles through gates (Böhm–Jacopini), and a register is a value cell on a feedback cycle. The gate's predicate is *typed text* (`temp > 72`), per L1 — one gate replaces Pd's [>], [select], [route], [moses] zoo.

**Set C — Set B + clock (5 atoms).** Only if you want time visible in the physics rather than derived. Recommendation: don't. A clock is a self-firing cell; a button is a human-fired cell. Keeping them molecules preserves the teaching moment ("look inside the button — it's just a cell").

### The recommended kernel, stated fully

**4 atoms:**

1. **VALUE** — a literal in a box: `42`, `"hi"`, `[1,2,3]`, or another cell. It *is* the state atom: a value on a feedback wire is a register. (LISP: quote/atom. Victor: state shown, never hidden.)
2. **CELL** — the one container: named, ports top (in) and bottom (out), holds lines — values, expressions, real Python, or other cells. (λ: abstraction. McCarthy: lambda. Your biology: the cell membrane.)
3. **WIRE** — a message path, in three costumes that are semantically identical: drawn ink, a named channel (`send/receive` — ink-free wire, the scaling costume), or a name referenced in text (`fan1` inside code — the Excel costume). (λ: application. Kay: messaging.)
4. **GATE** — a wire that passes only when its typed predicate is true; the only conditional. (McCarthy: cond. Buck: switch/select. Shannon: the switch. Böhm–Jacopini: selection.)

**+ 2 free rules (not atoms — grammar):**

- **NAME** — any cell can be named; names are wires without ink; a named cell may reference itself → recursion without a Y combinator (McCarthy's `label`, Excel's named LAMBDA).
- **NEST** — cells contain cells → abstraction, the Deutsch-limit escape, NAND2Tetris chips, your molecules.

**Everything else is a molecule** (visibly openable to atoms): button = cell that fires on click · clock = cell that fires on time · slider = value with a drag handle · say/display = cell that shows its input · **neuron = cell containing `tanh(w·x + b)`** · and/or/not = gate arrangements · loop = cycle through a gate · register = value on a feedback cycle.

The beauty pitch, LISP-style, without parentheses: *values flow along wires into cells; a gate is just a wire with an opinion; and there is nothing else.* Isomorphism to Python is direct — cell = `def`, wire = call/argument, gate = `if`, name = variable binding — so every canvas has a straight-line reading as CS-101 Python and vice versa.

---

## 6. Direct answers to your open questions

**6.1 Are events/time atoms?** No — messages on wires (actor model). Sources (button, clock) are cell flavors. §2.4.

**6.2 The gap you actually have: evaluation order.** Not in your list at all, and it's the #1 documented dataflow trap (L4). You must pick the semantics: continuous *recalc-on-change* for values (Excel), plus discrete *fire* events for actions (buttons/sends). v0.02 implements exactly this split: values twinkle continuously; bangs animate along wires.

**6.3 Conditionals via wire topology?** Yes — that's Shannon + Buck, and it's sound pedagogy (EE tradition). But give the gate a typed predicate face (`temp > 72`) rather than composing everything from raw AND/OR boxes, or you've rebuilt Pd's spaghetti (L1). Raw gate-topology logic remains available as a *lesson* (see the AND/OR arrangement in the atom map visual), not as the daily idiom.

**6.4 Looping as circular flow?** Yes, with one honest caveat: a productive cycle needs a gate in it (termination) and an initial value (base case) — precisely `while` and its init. Teach the cycle for state/feedback; teach `for x in ...:` as text inside cells, because that's what transfers to Python (L5).

**6.5 "Can we compose all other CS primitives?"** Yes: booleans/logic (gates), state (value + cycle), sequence (wire chains), functions/recursion (named cells), data structures (values holding lists / cells holding cells), objects (named cells with internal state receiving messages — Smalltalk), concurrency (cells are actors; it's free). The one thing you cannot compose from the visual layer and shouldn't try: dense algorithmic interiors — that's the Egg.

---

## 7. What v0.02 ships (change log against your asks)

- **Atom palette rebuilt** to the 4-atom kernel + rules; molecules openable to show their atoms; Egg (code·py, terminal) unchanged in spirit.
- **Settings drawer**: port style (codon synapse / PD tabs / circles / Max), wire style (subway 45° / curved / straight / stepped), grid size, snap toggle, corner radius, column guides for layer alignment, min cell width.
- **Smaller min width** — cells hug their text (floor 48px).
- **ASCII-grid discipline** — all cell faces are one mono-spaced line, heights and widths quantized to the grid, args rendered as plain text in the line (not chips), per L9.
- **Disclosure chevrons outside the cell**, left edge.
- **Live variable binding into code cells** — wire a cell named `fan` (value 42) into a code cell and `fan = 42` appears as a live, faded binding line above your code; two fans become `fan1`, `fan2`. This is L2's named-wire costume made automatic.
- **Gate atom** on the canvas with typed predicate, demonstrably steering flow.
- **Tiny-net scene** — x₁, x₂ → 2 hidden neurons → output, weights as draggable values, wire thickness ∝ |w| and color = sign (TensorFlow Playground convention), live forward pass in CS-101 expressions. Backprop hooks left for a micrograd-style Python pass later.
- **Visible versioning** — version badge + menu (v0.01 preserved alongside), canvas snapshot export/import as JSON, and a real git repo in your codon folder.

---

## 8. Sources (selected)

Theory: Perlis, *Epigrams on Programming* (1982) · McCarthy 1960 + Lisp 1.5 Manual p.13 · Kay, ACM Queue 2004 ("Maxwell's Equations of Software") · Böhm & Jacopini, CACM 1966 · Buck & Lee, Berkeley 1993 (Boolean dataflow) · Kahn 1974 · Lee & Messerschmitt 1987 (SDF) · Hewitt et al., IJCAI 1973 · Ingalls, *Design Principles Behind Smalltalk*, BYTE 1981 · Kay, squeak-dev 1998 · Cook, *Complex Systems* 2004 (Rule 110) · Gordon & Peyton Jones, MSR blog 2021 (Excel LAMBDA Turing-complete).

History: Puckette, *Max at Seventeen* (2002) · Yadegari, [expr] history · Deutsch limit (via Lakin) · Green & Petre, JVLC 1996; Petre, CACM 1995; Whitley, JVLC 1997 · Resnick, CACM 2009 (low floor/high ceiling/wide walls) · Weintrop & Wilensky, IDC 2015 · NTNU Scratch→Python study · Harvey, SPLASH 2016 (Snap!) · Epic, *Blueprint vs C++* docs · nodered.org · Enso/Luna history · Edwards, OOPSLA 2005 (Subtext) · Victor, *Learnable Programming* (2012) · Nardi & Miller 1991 · Hermans, *Spreadsheets are Code*.

Proofs: Shannon 1937 (MIT) · minecraft.wiki + CHUNGUS 2 coverage (PC Gamer/PCWorld) · Factorio wiki (combinators) · TIS-100 / Zach Barth interviews · NAND2Tetris (Coursera, 242k learners) · Wireworld computer (quinapalus.com) · Rendell's Life UTM · *Spreadsheets Are All You Need* (GPT-2 in Excel) · TensorFlow Playground (arXiv:1708.03788) · karpathy/micrograd · Kay, *Early History of Smalltalk* (ST-72 lessons) · comp.arch.fpga on schematic→HDL.

Full URL list preserved in `research/` alongside this report.
