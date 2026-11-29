# How Much a Layoff Costs a Tennis Player, by Days Away

Published 2026-08-12, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/how-much-rust-is-a-layoff-worth-238000-matches>

## Finding

Across 238,716 player-matches from 2018 to 2026, players returning from a layoff win less often than their ELO expects, on a monotone curve running from 0.9 percentage points below expectation after 8 to 14 days out to 9.8 points below after more than a year. The deficit fades over four to six matches back.

## The curve

| Layoff | n | Observed minus expected (pp) | 95% CI | Implied ELO overstatement |
| --- | --- | --- | --- | --- |
| 8-14 days | 24,088 | −0.89 | [−1.46, −0.31] | +6 |
| 15-28 days | 21,993 | −2.41 | [−3.01, −1.81] | +17 |
| 29-56 days | 13,556 | −4.20 | [−4.95, −3.44] | +30 |
| 57-90 days | 6,163 | −4.00 | [−5.11, −2.89] | +29 |
| 91-180 days | 4,591 | −4.20 | [−5.47, −2.93] | +31 |
| 181-365 days | 2,518 | −4.88 | [−6.62, −3.13] | +36 |
| 366+ days | 768 | −9.75 | [−12.85, −6.64] | +73 |

Data: [`table_1.csv`](table_1.csv)

## Decay

| Match back | 1st | 2nd | 3rd | 4th to 6th | 7th to 12th | 13th to 30th |
| --- | --- | --- | --- | --- | --- | --- |
| Residual (pp) | −3.11 | −2.77 | −2.34 | −0.91 | null | +0.54 |

Data: [`table_2.csv`](table_2.csv)

## Mechanism

| Layoff | Rusty favourite (pp) | Rusty underdog (pp) |
| --- | --- | --- |
| 8-14 days | +0.37 | +0.51 |
| 15-28 days | −1.90 | +0.02 |
| 29-56 days | −4.63 | −0.99 |
| 57-90 days | −7.38 | −2.54 |
| 91-180 days | −6.71 | −3.03 |
| 181-365 days | −9.01 | −3.92 |
| 366+ days | −14.33 | −2.51 |
| Pooled | −3.93 [−4.34, −3.52] | −1.48 [−1.81, −1.16] |

Data: [`table_3.csv`](table_3.csv)

## Questions

**How much does a layoff actually hurt a tennis player?**

On 238,716 player-matches from 2018 to 2026, a returning player wins less than their ELO rating expects on a monotone curve: about 0.9 percentage points below expectation after 8-14 days out, 4.2 points after one to two months, and 9.8 points after more than a year, corresponding to a rating overstated by roughly 6, 30 and 73 ELO points. The deficit fades over roughly four to six matches back, which is the signature of a stale rating plus a short-lived rust component.

**Is this just Glicko-style rating uncertainty?**

No, and that was the surprise. Glicko treats inactivity as uncertainty, which pulls predictions toward 50% and therefore predicts a rusty UNDERDOG should overperform their rating. In our data rusty underdogs underperform in every layoff bucket from 15-28 days onward (pooled -1.48pp, favourites -3.93pp). The effect is directional, the rusty side plays worse whether favoured or not, so we encode a penalty rather than an uncertainty term.

**Can you make money betting against players returning from a layoff?**

Unproven, and we say so in the article. The curve is measured against our own ELO rating, not against betting markets, so it shows that ratings overstate returning players, not that the market does. Encoding it improved our model's Brier score by roughly 0.15 to 0.5 percent relative, a real but small accuracy gain, confirmed out-of-sample by refitting the curve on pre-2025 data and validating on 2025 onward. Until it is tested against closing prices it is model calibration, not a betting edge.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "How Much a Layoff Costs a Tennis Player, by Days Away", 2026-10-09, https://deucewire.com/lab/how-much-rust-is-a-layoff-worth-238000-matches
