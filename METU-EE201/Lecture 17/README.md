# EE201 — Lecture 17: Capacitors

Lecture notes and slides for the capacitor lecture of EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_17.tex` | Handout / lecture notes (article, 14 pages), in five parts: (1) step, ramp and impulse, sketches and derivatives, multiplication by an impulse; (2) the LTI capacitor, stored energy, parallel and series capacitors, current division; (3) first-order RC circuits: zero-input response, time constant, zero-state response, complete response v_C(∞) + [v_C(0⁺) − v_C(∞)]e^{−t/τ}; (4) from 0⁻ to 0⁺: continuity of v_C, step and impulse sources, initial-condition models; (5) ideal circuits with forced jumps: voltage division with a switch, the two-capacitor energy loss. Ten worked examples. |
| `EE201_Lecture_17_slides.tex` | Beamer deck (36 slides, 101 PDF pages), same five parts, 5-station roadmap. |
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

Covers the capacitor material of Prof. Emre Tuna's recorded lectures 31–33 and the RC part of
lecture 36, with the examples reworked using simple numbers. Order: element first, then RC
circuits (the reason v_C(0⁺) matters), then 0⁻ → 0⁺, and the idealised impulse cases at the end.
The RL counterpart is Lecture 18; mixed examples are in Lecture 19.
