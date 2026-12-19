# CandleKit formulas

All weights are grams. Nothing here is magic; every number can be checked
on a kitchen scale and a pocket calculator.

## Mixture per candle

    mixture = jarMl x (fillPct / 100) x density

- `jarMl` — millilitres of water the jar holds to the fill line.
- `density` — melted wax weighs about 0.90 g/ml for soy, coconut-soy and
  paraffin; beeswax is denser at about 0.96 g/ml.

Example: 200 ml x 90% x 0.90 = **162 g** of mixture.

## Splitting wax and fragrance

Fragrance load is a percentage of the **wax** weight:

    wax       = mixture / (1 + loadPct / 100)
    fragrance = mixture - wax

Example at 8% load: wax = 162 / 1.08 = **150 g**, fragrance = **12 g**.
Batch weights are the per-candle weights times the number of jars.

## Burn time estimate

    burnRate (g/hour) = 0.06 x jar diameter (mm)
    burnHours         = mixture / burnRate

Example: 70 mm jar -> 4.2 g/hour -> 162 / 4.2 = **about 39 hours**.
This is an estimate; wick choice and fragrance move it either way, which
is why the burn-test log exists.

## Cost

    costPerCandle = waxKg x waxPricePerKg
                  + fragrancePer100g units x fragrancePrice
                  + jarPrice + wickAndLabelPrice
    suggestedPrice = costPerCandle x 2.5

Example: 0.150 x 450 + 0.12 x 350 + 60 + 12 = **Rs 181.50**,
suggested price **Rs 454** (rounded).

## Cure countdown

    readyDate = pourDate + cureDays

Soy 14 days, coconut-soy 10, beeswax 7, paraffin 3.
