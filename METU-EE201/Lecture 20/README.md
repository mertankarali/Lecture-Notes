# EE201 — Lecture 20: First-Order Circuits — Examples

Worked examples for first-order circuits, EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_20.tex` | Handout / lecture notes (article, 9 pages): one method for all first-order circuits with constant sources (0⁻, 0⁺, ∞ and τ; x(t) = x(∞) + [x(0⁺) − x(∞)]e^{−t/τ} for every variable); RC and RL examples; op-amp first-order circuits (the leaky integrator); diode first-order circuits (fast charge and slow discharge, the free-wheeling diode); two more examples (an op-amp high-pass filter, a switch and a clamping diode that turns on and off). Nine worked examples. |
| `EE201_Lecture_20_slides.tex` | Beamer deck (19 slides, 28 PDF pages) — one example per slide: the circuit and question, then only the key answers in the top-right corner, 6-station roadmap. |
| `build.sh` | Compiles both, removes auxiliary files, opens the PDFs. |

## Compiling

```
./build.sh              # both, clean up, open the PDFs
./build.sh --no-open    # compile and clean only
./build.sh slides       # only the deck
./build.sh notes        # only the handout
./build.sh --clean      # only remove *.aux, *.log, *.out, ...
```

Uses `latexmk` when available, otherwise two `pdflatex` passes. All figures are drawn with
`tikz` / `circuitikz` — no external image files.

## Contents

Builds on Lectures 16 (op-amps, ideal diode) to 19 (first-order RC and RL circuits). All examples are new and use simple numbers.
