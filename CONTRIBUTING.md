# Contributing to CandleKit

CandleKit is a single self-contained page (`index.html`) plus two photos.
There is no build step.

- Keep it dependency-free: plain HTML, CSS and JavaScript only.
- Every number the app shows must be hand-checkable. If you change a
  formula, update `FORMULAS.md` and the worked example in `README.md`.
- Temperatures, wick sizes and cure times are starting points; cite a
  supplier data sheet when proposing a change to them.
- No emoji in the UI; use inline SVG icons.
- Test in a browser with localStorage cleared and with existing data.
