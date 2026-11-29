# How Accurate Are Tennis Predictions? Results From 22,000 Matches

Published 2026-08-03, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/how-accurate-are-tennis-predictions>

## Finding

On 22,048 matches from the 2026 season, the betting market's favorite won 71.5% of the time, and its probabilities are honest at the low end while slightly underrating heavy favorites: a 90-95% favorite actually wins 96.4%. Our own model picks winners less accurately than the closing market, which is normal.

## Accuracy depends on the matches

| Only bet when the favorite is... | n | "Accuracy" |
| --- | --- | --- |
| Priced under 1.30 | 8,549 | 85.3% |
| Priced 1.30 to 1.60 | 8,822 | 66.7% |
| Priced 1.60 to 2.00 | 4,677 | 55.2% |

Data: [`table_1.csv`](table_1.csv)

## How accurate is the market?

| Market says | Matches | Actually won |
| --- | --- | --- |
| 50-55% | 2,335 | 53.2% |
| 55-60% | 3,498 | 58.7% |
| 60-65% | 3,435 | 63.3% |
| 65-70% | 2,601 | 69.1% |
| 70-75% | 2,557 | 73.2% |
| 75-80% | 2,918 | 80.8% |
| 80-85% | 1,598 | 84.9% |
| 85-90% | 2,056 | 91.9% |
| 90-95% | 950 | 96.4% |

Data: [`table_2.csv`](table_2.csv)

## Our model does not out-predict the close

| Predictor | Winner-pick accuracy | Brier score |
| --- | --- | --- |
| Devigged closing market | 67.6% | 0.204 |
| Our model blend | 62.8% | 0.225 |

Data: [`table_3.csv`](table_3.csv)

## Questions

**What accuracy percentage is good for tennis predictions?**

Depends entirely on the matches. Picking heavy favorites gives 85%+ with zero skill and negative profit. On genuinely uncertain matches (both players priced 40-60%), the market itself manages about 53-63%, so anything sustainably above that range on those matches would be remarkable. Judge predictions against the odds, never against a bare percentage.

**Can AI predict tennis better than the bookmakers?**

Not at the closing line, on the evidence so far. Our own model picks winners at 62.8% where the devigged close manages 67.6% on the same matches. The realistic goal for a model is beating a subset of prices early, before the market corrects, which is measured by closing-line value, not accuracy.

**Is an 80% or 90% accuracy claim even possible?**

Easily, and that is the problem. Our data shows picking short favorites yields 85%+ accuracy with zero skill and negative profit, because a 1.15 price already implies 87% wins. High accuracy is cheap to produce honestly, so the number proves nothing by itself. Independent tipster reviewers warn bettors to ignore anyone promising 80-90% win rates and put realistic tennis strike rates at 40-60%, which matches what we measure for the market itself on competitive matches. If a claim comes without the odds and a full graded history attached, you cannot tell skill from a menu choice.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "How Accurate Are Tennis Predictions? Results From 22,000 Matches", 2026-10-09, https://deucewire.com/lab/how-accurate-are-tennis-predictions
