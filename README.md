# CandleKit — Pour a Candle That Actually Burns Well

A free, single-page candle-making bench for home makers. Tell it your jar,
and it weighs the wax and fragrance, sizes the wick, prices the batch,
counts down the cure and logs your burn tests.

**Live:** https://abhiramunni.github.io/candlekit/

## What it does

- **Recipe calculator** — jar size (ml of water it holds), diameter, batch
  size, fill level and fragrance load become exact gram weights for wax and
  fragrance oil, for soy, coconut-soy, paraffin and beeswax.
- **Temperatures** — melt, fragrance-add and pour temperatures per wax, plus
  the maximum fragrance load that wax can hold, with an over-load warning.
- **Wick sizing** — suggested wick from jar diameter, including when to use
  two wicks on wide jars.
- **Burn-time estimate** — from mixture weight and a diameter-scaled burn
  rate, shown before you pour.
- **Batch costing** — wax, fragrance, jar and wick prices become cost per
  candle, batch cost and a suggested selling price (2.5x materials).
- **Scent library** — eight blends with top / heart / base notes; tap one to
  load it into the recipe at a sensible fragrance load.
- **Cure shelf** — save each pour; the shelf counts down the cure days and
  flags the batch ready to light.
- **Burn-test log** — record melt pool, flame and scent throw; get a plain
  verdict and the one change to make next.
- **Troubleshooting** — tunnelling, sinkholes, frosting, weak scent, soot
  and sweating: cause and fix for each.
- **Safety checklist and guides** — bench safety ticks plus six short,
  plain-language guides.

Everything is stored only in your browser (`localStorage`, key
`candlekit_v1`). No account, no backend, nothing uploaded.

## The maths, hand-checked

Default recipe: 200 ml jar, 90% fill, soy wax, 8% fragrance load, 4 jars.

- Mixture per candle = 200 x 0.90 x 0.90 g/ml = **162 g**
- Fragrance load is a percentage of the wax weight, so
  wax = 162 / 1.08 = **150 g**, fragrance = **12 g** per candle
- Batch of 4: **600 g wax, 48 g fragrance**
- Burn rate at 70 mm diameter = 0.06 x 70 = 4.2 g/hour, so
  162 / 4.2 = **about 39 hours** of burn time
- Cost at Rs 450/kg wax, Rs 350/100 g fragrance, Rs 60 jar, Rs 12 wick+label:
  67.50 + 42 + 60 + 12 = **Rs 181.50 per candle**, suggested price Rs 454

## Run it locally

Open `index.html` in any modern browser. The two `.webp` photos sit beside
it; everything else is in the one file.

## Honest limits

Temperatures, wick sizes and burn times are sensible starting points, not
guarantees. Your wax and fragrance supplier's data sheet always wins, and
every new recipe deserves a burn test before it is gifted or sold. Never
leave a burning candle unattended.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `candlekit-hero.webp` | Hero photograph (AI-generated) |
| `candlekit-flatlay.webp` | Ingredients flat-lay (AI-generated) |
| `favicon.svg` | Flame favicon |
| `404.html` | Friendly not-found page |
| `FORMULAS.md` | Every formula, explained |
| `WICK-GUIDE.md` | Wick sizing by diameter |
| `SCENT-NOTES.md` | The eight blends in detail |
| `BURN-TESTING.md` | How to run an honest burn test |
| `SAFETY.md` | Bench safety notes |
| `PRICING.md` | Costing and pricing a batch |
| `CHANGELOG.md` | Release notes |
| `MANIFEST.txt` | File inventory |

## Licence

MIT — see `LICENSE`.

## Accessibility

- Full keyboard operation with a visible focus ring.
- Plain-language helpers beside every input; no jargon without a gloss.
- `prefers-reduced-motion` respected; the intro is always tap-to-skip.
- Print stylesheet strips navigation and controls for a clean recipe sheet.

