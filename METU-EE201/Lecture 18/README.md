# EE201 — Lecture 18: Inductors

Lecture notes and slides for the inductor lecture of EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_18.tex` | Handout / lecture notes (article, 11 pages), the dual of Lecture 17 in five parts: (1) the LTI inductor, stored energy, duality with the capacitor; (2) series and parallel inductors, voltage division; (3) first-order RL circuits: zero-input response, τ = L/R, zero-state response, complete response, a switch example at 0⁻, 0⁺ and ∞; (4) from 0⁻ to 0⁺: continuity of i_L, step and impulse sources, initial-condition models; (5) forced jumps: current division with a current step, two inductors and a switch (the spark). Eight worked examples. |
| `EE201_Lecture_18_slides.tex` | Beamer deck (30 slides, 88 PDF pages), same five parts, 5-station roadmap. |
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

Follows the inductor part of Prof. Emre Tuna's recorded lectures and the RL part of lecture 36,
built as the dual of the capacitor lecture with the same order and roadmap. The examples are new
and use simple numbers.
