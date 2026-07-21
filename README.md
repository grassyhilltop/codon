# codon

A minimal visual programming language for CS beginners.
**4 atoms — value · cell · wire · gate — plus 2 grammar rules: name (a wire with no ink) and nest (cells in cells).**
Everything else on the canvas is a molecule you can open. Text inside cells is the power ceiling (real Python); the canvas is the cognitive-load reducer, not the language.

## Files

| File | What it is |
|---|---|
| `REPORT.md` | Research report: theory, lessons learned the hard way, existence proofs, the recommended atom set |
| `atom-map.html` | One-page visual of the kernel: 4 atoms, 2 rules, 3 drawn proofs, the Python isomorphism |
| `codon_v0.01.html` | First sketch (Bloctopus standalone) — kept for the version menu |
| `codon_v0.02.html` | Current prototype — open in any browser |
| `research/sources.md` | Full annotated URL list behind the report |
| `first prototype/` | Original design-session files (untouched) |

## v0.02 in one minute

Open `codon_v0.02.html`. Two scenes:

- **playground** — buttons/says (events as messages), a live gate (`temp > 72`), an expr cell you type `a + b` into (operators are text, never boxes), a register built from a value on a cycle (`count + 1` finds `count` **by name** — no drawn wire), and a code·py cell that auto-binds wired-in cells as live local variables (`fan = 42`; a second fan becomes `fan1`, `fan2`).
- **tiny net** — a 2-2-1 network where a neuron is just a cell containing `tanh(w·x + b)`; weights ride the wires (thickness = |w|, blue +, orange −, TensorFlow-Playground convention); drag a weight number vertically; loss finds `y` by name.

⚙ settings: port language (synapse/pd/circle/max), wire style (subway/curved/straight/stepped), grid size + snap + column guides, corner radius, min cell width, live values.
Version badge → snapshots, JSON export/import, and v0.01.

## Versioning convention

One file per design version (`codon_v0.0N.html`), never overwritten — plus git history. Canvas states export as JSON from the version menu.

## Next (v0.03 candidates)

- Nesting UI (double-click a cell to enter it; molecules openable to their atoms in place)
- micrograd-style backprop pass in real CS-101 Python inside the neuron cells, gradients shown on the same wires
- Canvas → straight-line Python export (the isomorphism made executable)
- A clock-driven training loop drawn as a cycle through a gate
