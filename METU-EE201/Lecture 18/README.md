# EE201 — Lecture 18: Inductors

Lecture notes and slides for the inductor lecture of EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_18.tex` | Handout / lecture notes (article, 10 pages), the dual of Lecture 17: the LTI inductor, stored energy, duality with the capacitor; series and parallel inductors, voltage division; from 0⁻ to 0⁺ (continuity of i_L, step and impulse voltage sources, DC values at 0⁻, 0⁺ and ∞); initial-condition models; forced jumps (current division with a current step, two inductors and a switch: the spark). Six worked examples. |
| `EE201_Lecture_18_slides.tex` | Beamer deck (24 slides, 63 PDF pages), 4-station roadmap; the 0⁺ test for switches (when i_L can jump) with a flowchart; Example 18.1 is in the notes only; series/parallel derived for two inductors first, then n. |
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

Follows the inductor part of Prof. Emre Tuna's recorded lectures, built as the dual of the capacitor lecture. Time-domain analysis of RL circuits is in Lecture 19.
