# EE201 — Lecture 17: Capacitors

Lecture notes and slides for the capacitor lecture of EE201 (Section 2, Fall 2026/27).

| File | What it is |
|---|---|
| `EE201_Lecture_17.tex` | Handout / lecture notes (article, 12 pages): step, ramp and impulse, sketches and derivatives, multiplication by an impulse; the LTI capacitor, memory, stored energy; parallel and series capacitors, current division; from 0⁻ to 0⁺ (continuity of v_C, step and impulse current and voltage sources, values at 0⁺); initial-condition models; ideal circuits with forced jumps (voltage division with a switch, the two-capacitor energy loss). Eight worked examples. |
| `EE201_Lecture_17_slides.tex` | Beamer deck (28 slides, 75 PDF pages), 4-station roadmap; the 0⁺ test for switches (when v_C can jump) with a flowchart; series/parallel derived for two capacitors first, then n. |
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

Covers the capacitor material of Prof. Emre Tuna's recorded lectures 31–33. Time-domain analysis of RC circuits is in Lecture 19, after the inductor.
