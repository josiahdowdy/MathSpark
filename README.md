# ⚡ MathSpark

**An interactive calculus study app, built to ace ASU MAT 266 (Calculus for Engineers II).**

**Live app: https://josiahdowdy.github.io/MathSpark/**

MathSpark is a single-file web app — no build step, no dependencies, no server. Open
`index.html` in any browser and start studying, or just use the live link above.
Progress is saved locally in the browser.

## What's inside

| Section | Contents |
|---|---|
| **Prereqs** | Exponents & logs, completing the square, rational expressions, functions & inverses |
| **Trig** | Unit circle, Pythagorean identities, double-angle & power reduction, inverse trig, trig equations |
| **Calc I** | Limits, L'Hôpital, derivative rules, FTC, u-substitution — the MAT 265 skills MAT 266 assumes |
| **Calc II** | The MAT 266 core: integration techniques, applications of integrals, differential equations, sequences & series, power/Taylor series, parametric & polar |
| **Practice** | 55 typed-answer problems with hints and step-by-step solutions — no multiple choice |
| **Formulas** | A searchable exam-style formula sheet |
| **Progress** | Mastery tracking by topic, saved in `localStorage` |

## Features

- **Brief explanations with "Go deeper" dropdowns** — every concept card opens into a full
  explanation plus a plain-English analogy (integration by parts as a trade negotiation,
  power series as a wifi router's range, shells as tree rings…).
- **Typed math answers** — a symbol pad (x², √, π, θ, ∞, arcsin…) plus typing shortcuts
  (`x^2`, `sqrt(`, `pi`, `theta`). The checker understands equivalent forms: `x²`,
  `8π`, `tan²θ`, `sin⁻¹(x)`, `ln|x+1|`, factorials like `x^3/3!`, decimals vs. exact
  fractions — and verifies symbolic answers by numeric sampling, so any algebraically
  equivalent form counts.
- **"+ C" enforcement** — indefinite integrals without the constant get called out,
  because graders do the same.
- **Interactive series-test wizard** — answer shape questions, get the right convergence
  test with a tip.
- **Figures where they teach** — area between curves, trapezoid overshoot, partial sums
  converging, Taylor polynomials hugging sin x, a polar rose with one petal shaded.
- **Light & dark themes**, responsive layout, keyboard-friendly (Enter to check).

## Answer input cheatsheet

| Type | Get |
|---|---|
| `x^2` or the x² key | x² |
| `sqrt(x^2+4)` or `√(` | √(x²+4) |
| `pi`, `theta`, `inf` | π, θ, ∞ |
| `arcsin(x/3)` or `sin^-1(x/3)` | arcsin(x/3) |
| `3ln\|x+1\|` | 3 ln\|x+1\| |
| `x - x^3/3! + x^5/5!` | factorial notation works |
| `2pi/15`, `0.419`, `14/3` | exact or decimal — both accepted |

## Tech

Plain HTML + CSS + vanilla JS in one file (~150 KB). Includes a tiny math-notation
renderer (fractions, radicals, integrals, sums, limits — no MathJax/KaTeX needed), a
recursive-descent expression evaluator for answer checking, and hand-drawn SVG figures.
Charts follow a colorblind-validated palette in both themes.

## Roadmap

- Calc III, differential equations, and linear algebra sections
- More problem volume per topic + timed exam mode
- Spaced-repetition review queue
