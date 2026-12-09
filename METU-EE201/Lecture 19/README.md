# EE201 — Lecture 19: First-Order RC and RL Circuits

Time-domain analysis of first-order circuits, EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_19.tex` | Handout / lecture notes (article, 9 pages): RC circuits (zero-input response, time constant, currents and energy, zero-state response with a constant input, complete response); RL circuits by duality (zero-input, zero-state, complete response, a switch example); step and impulse sources from 0⁺ to t > 0; an RC/RL summary table. Eight worked examples. |
| `EE201_Lecture_19_slides.tex` | Beamer deck (25 slides, 70 PDF pages): a one-slide review of both elements, then a 3-station roadmap (RC, RL, steps and impulses). |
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

Covers the first-order circuit part of Prof. Emre Tuna's recorded lecture 36 (RC and RL). Placed after both elements, as in the other sections. Mixed examples are in Lecture 20.
