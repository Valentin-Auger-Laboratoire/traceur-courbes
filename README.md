# Curve plotter

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/traceur-courbes/

## What the tool does
Browser-based curve plotter in plain HTML / CSS / JavaScript: no library, no server and no `eval`. Formulas are read by a hand-written parser.

**What you can plot**
- Functions: `y = x^2 - 2`, or a named function `f(x) = sin(x)/x`, reusable in other lines (`g(x) = f(x - 1)`).
- Derivatives of a named function inside a formula: `f'(x)`, `f''(x)`.
- Parametric curves `(cos(3t), sin(2t))` and polar curves `r = 1 + cos(θ)`, with an adjustable range for `t` or `θ`.
- Points `A = (1, 2)` and vertical lines `x = 3`.
- Sums: `sum(k, 1, n, sin(k x)/k)`.
- A line without `x` is a plain calculation: `2 + 3·4` shows `= 14`.

**Natural formula input**
- Implicit products: `2x`, `3(x + 1)`, `(x + 1)(x - 1)`, `2pi`.
- The signs `·`, `×`, `−`, `²` are accepted.
- Functions: `sin cos tan asin acos atan sinh cosh tanh exp ln log sqrt cbrt abs floor ceil round sign min max mod`.

**Sliders**
- An unknown name becomes a slider (`a·sin(b·x)` creates `a` and `b`). A line `a = 2` sets it.
- Adjustable bounds and step, "Animate" button.

**Analysis of the selected curve** (over the visible range)
- **Exact derivative**, computed by symbolic differentiation then simplified for display (`sqrt(x^2 + 1)` gives `x/sqrt(x^2 + 1)`).
- Zeros, extrema (max / min), inflection points, intersections with the other functions.
- Tangent at x₀, with its equation.
- Integral from a to b, shaded area, and geometric area ∫|f| when the curve changes sign.
- Table of values of f and f′.

**Graph**
- Pan with the mouse or a finger, zoom with the wheel or a pinch.
- Equal or free axes, ticks in fractions of π.
- Coordinates on hover, snapping to special points.
- **PNG** and **SVG** (vector) export.
- Share link: the whole figure is stored in the page address.

**Ready-made examples**
- Capacitor charging (RC), with the tangent at the origin that gives τ.
- Fourier series of a square wave.
- Resonance of a second-order system.
- Piston position of a slider-crank mechanism.
- Parametric and polar curves.
- Normal distribution, with the area within ±1σ.

## How it works
| Step | Method |
|---|---|
| Parsing | tokenising then recursive descent (precedence: sum < product < sign < power, right-associative); syntax tree |
| Evaluation | the tree is compiled into nested JavaScript functions (no `eval`) |
| Derivative | symbolic differentiation rules (product, quotient, power, chain rule, user functions), then simplification; finite differences only for `min`, `max` and `mod` |
| Zeros | sign changes refined by bisection, plus double zeros (a minimum of \|f\| that touches 0); poles (1/x, tan x) are discarded |
| Extrema, inflections | zeros of f′ and f″ with a sign change |
| Integral | adaptive Simpson method |
| Plotting | one sample per fraction of a pixel, breaks at discontinuities and asymptotes |

## Files
| File | Role |
|---|---|
| `traceur.js` | Engine: parsing, differentiation, simplification, numerical analysis (no browser dependency, testable with Node) |
| `index.html` | Interface, French / English |
| `tests/test.js` | Engine tests |

## Running the tests
```bash
node tests/test.js
```
About 8,900 checks:
- known calculations and error messages;
- **symbolic derivatives of 20 formulas compared with finite differences** at random points (f′ and f″);
- the displayed text of each derivative reads back to the same value;
- zeros (√2, a double zero, tan without its poles, 1/x with no zero);
- extrema, inflections, intersections, resonance frequency √(1 − 1/2Q²);
- exact integrals (sin, x², exp, normal distribution within ±1σ);
- Fourier series.

## Limitations
- No implicit curves (`x^2 + y^2 = 1`) or inequalities. For a circle, use a parametric curve.
- No symbolic computation beyond the derivative: no exact antiderivative, no exact equation solving. Zeros and integrals are numerical values.
- Special points are searched in the visible range only. Two very close zeros (less than one sample apart) may be merged.
- Decimal numbers use a point (`2.5`), because the comma separates arguments.

## Running locally
Open `index.html` in a browser. Nothing is sent over the Internet.

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
