# Home Advantage in Tennis Is Real, and the Market Prices Half of It

Published 2026-08-14, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/home-advantage-tennis-52000-matches>

## Finding

Across 52,521 one-home matches, home players beat their ELO expectation by 2.0 percentage points on the ATP side and 1.0 on the WTA side. Against the closing price the effect mostly disappears: the devigged residual is +1.41pp pooled and clears zero on neither tour alone. We filed it as rating calibration, not edge.

## The headline

| cell | n | vs ELO, adjusted | 95% CI |
| --- | --- | --- | --- |
| ALL | 52,521 | +1.59pp | [+1.20, +1.98] |
| ATP | 33,387 | +1.97pp | [+1.47, +2.46] |
| WTA | 19,134 | +0.94pp | [+0.31, +1.58] |

Data: [`table_1.csv`](table_1.csv)

## The headline

| tier | n | vs ELO, adjusted | 95% CI |
| --- | --- | --- | --- |
| ATP main tour | 4,363 | +2.03pp | [+0.65, +3.40] |
| Challenger (M) | 14,158 | +1.77pp | [+1.00, +2.53] |
| ITF (M) | 14,866 | +2.14pp | [+1.41, +2.87] |
| WTA main tour | 3,411 | +0.38pp | [−1.12, +1.87] |
| WTA 125 | 1,656 | −0.97pp | [−3.15, +1.22] |
| ITF (W) | 14,067 | +1.31pp | [+0.56, +2.05] |

Data: [`table_2.csv`](table_2.csv)

## Against the market

| tour | n | vs our ELO | vs market |
| --- | --- | --- | --- |
| ATP | 3,072 | +2.71pp [+1.10, +4.32] | +1.04pp [−0.54, +2.62] |
| WTA | 1,717 | +2.57pp [+0.42, +4.71] | +2.07pp [−0.02, +4.16] |
| ALL | 4,789 | +2.66pp [+1.37, +3.95] | +1.41pp [+0.15, +2.67] |

Data: [`table_3.csv`](table_3.csv)

## Questions

**Is home advantage real in professional tennis?**

Yes, and it is measurable: home players beat their rating expectation by +2.0 percentage points on the ATP side (33,387 matches) and +1.0 on the WTA side (19,134 matches), significant on both tours. The effect is roughly flat across main tour, Challenger and ITF levels for men. But it only appears once lightly-rated home wildcards are excluded; measured naively, wildcard selection flips the sign.

**Is tennis home advantage caused by the crowd?**

The crowd is not the load-bearing part. In the COVID closed-crowd window (March 2020 to June 2021) ATP home advantage did not disappear: +5.0pp on 640 matches, wide interval, but no collapse. Independent German team-tennis research found the same. Travel, sleep, court familiarity and scheduling are the better candidates.

**Can you bet on home advantage in tennis?**

Mostly no. Against the devigged closing price, home players came in at +1.41pp pooled on 4,789 matches in 2026, which barely clears zero and clears it on neither tour separately. The market already prices about half the effect. We queued it as a rating calibration with an explicit no-edge annotation, and nothing in our framework stakes on it.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "Home Advantage in Tennis Is Real, and the Market Prices Half of It", 2026-10-09, https://deucewire.com/lab/home-advantage-tennis-52000-matches
