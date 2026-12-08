# EE201 — Lecture 19: First-Order Circuits — Examples

Worked examples for first-order circuits, EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_19.tex` | Handout / lecture notes (article, 8 pages): one method for all first-order circuits with constant sources (0⁻, 0⁺, ∞ and τ; x(t) = x(∞) + [x(0⁺) − x(∞)]e^{−t/τ} for every variable); RC examples (a source switched on, a resistor switched in); RL examples (a source switched on, a pulse input); op-amp first-order circuits (the integrator with saturation, the leaky integrator); diode first-order circuits (fast charge and slow discharge, the free-wheeling diode); a summary. Eight worked examples. |
| `EE201_Lecture_19_slides.tex` | Beamer deck (18 slides, 55 PDF pages) for the lecture itself — one example per slide with question → answer builds, 5-station roadmap. |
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

Builds on Lectures 17 (capacitors, RC) and 18 (inductors, RL), and on Lecture 16 (op-amps, ideal
diode). All examples are new and use simple numbers.
