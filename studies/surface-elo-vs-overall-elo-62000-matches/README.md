# Surface ELO vs Overall ELO: The Pooled Rating Predicts Better

Published 2026-08-11, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/surface-elo-vs-overall-elo-62000-matches>

## Finding

On 62,744 ATP and WTA matches, the overall (all-surface) ELO rating predicts better than the surface-specific rating on both tours, and a weight sweep finds the optimal mix at 0.7 overall plus 0.3 surface, almost exactly the split FiveThirtyEight published years ago. Our bot now uses that measured blend.

## Surface vs overall

| Tour | Matches | Surface ELO | Overall ELO | Better |
| --- | --- | --- | --- | --- |
| ATP | 36,958 | 0.2129 | 0.2095 | overall |
| WTA | 25,786 | 0.2091 | 0.2055 | overall |

Data: [`table_1.csv`](table_1.csv)

## The blend

| Tour | w=0.0 (surface) | w=0.3 | w=0.5 | w=0.7 | w=1.0 (overall) |
| --- | --- | --- | --- | --- | --- |
| ATP | 0.2114 | 0.2087 | 0.2076 | 0.2072 | 0.2079 |
| WTA | 0.2080 | 0.2049 | 0.2037 | 0.2034 | 0.2043 |

Data: [`table_2.csv`](table_2.csv)

## Level transitions

| Tour | Bucket | n | Expected | Actual | Gap |
| --- | --- | --- | --- | --- | --- |
| ATP | stepping up | 7,936 | 42.1% | 42.1% | +0.0pp |
| ATP | stepping down | 4,066 | 64.2% | 64.3% | +0.2pp |
| WTA | stepping up | 4,733 | 42.9% | 42.1% | −0.9pp |
| WTA | stepping down | 3,264 | 60.7% | 62.1% | +1.4pp |

Data: [`table_3.csv`](table_3.csv)

## Questions

**Is surface-specific ELO better than overall ELO in tennis?**

No. On 62,744 ATP and WTA matches since 2025, the overall (all-surface) ELO rating predicted match winners better than the surface-specific rating on both tours (Brier 0.2095 vs 0.2129 on ATP, 0.2055 vs 0.2091 on WTA). Surface splits divide a finite match history into smaller, noisier samples, and below a few hundred matches per surface the added noise outweighs the surface signal.

**What is the best blend of overall and surface ELO for tennis prediction?**

About 0.7 overall + 0.3 surface. Sweeping the blend weight from 0 to 1 on 72,112 matches, w=0.7 minimized the Brier score on both the ATP and WTA sides, beating pure overall and pure surface ratings. This independently replicates the 0.71/0.29 split FiveThirtyEight published for its tennis forecasts.

**Do players stepping up from ITF or Challenger level underperform their ELO rating?**

Barely. On the ATP side there is no effect at all (players stepping up win exactly as often as their rating predicts). On the WTA side there is a small real tilt of about one percentage point below expectation for step-up players and about 1.4 points above for players stepping down. That is worth a note in analysis, not separate rating systems per level.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "Surface ELO vs Overall ELO: The Pooled Rating Predicts Better", 2026-10-09, https://deucewire.com/lab/surface-elo-vs-overall-elo-62000-matches
