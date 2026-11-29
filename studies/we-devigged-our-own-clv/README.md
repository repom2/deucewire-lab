# Our CLV Against the Vig-Stripped Close Is Negative

Published 2026-07-30, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/we-devigged-our-own-clv>

## Finding

Our published closing-line value was measured against the raw closing price, with the bookmaker's roughly 6% margin still inside it. Measured against the vig-stripped Betfair exchange close, our bets have beaten the fair price only about 22-33% of the time, at an average CLV of roughly -1 to -2 percentage points. The market is currently beating us.

## The numbers

| Benchmark | Beat close | Avg CLV |
| --- | --- | --- |
| Raw close, vig included (old method) | ~40-56% | roughly flat |
| Devigged fair close | ~22-33% | -1 to -2 pp |

Data: [`table_1.csv`](table_1.csv)

## Questions

**Does DeuceWire actually beat the market?**

Not yet, on the honest metric. Against the devigged Betfair exchange close our closing-line value is currently negative (roughly 22-33% beat-close depending on the sample). We publish it anyway, and every pick from July 30 onward is graded against this same fair benchmark.

**What is devigged (no-vig) CLV?**

The bookmaker's margin removed from the closing odds, so your bet is compared to the true fair price instead of an inflated one. Convert both sides' closing odds to probabilities, they sum to more than 100%, and the excess is the vig. Scale both back to 100% and you have the fair line. Beating that line is the only version of CLV that predicts real profit.

**Why was the old 72% number so much higher?**

It compared our price to the raw closing odds with roughly 6% of margin still in them. A shortened price is an easy bar: you can 'beat the close' while still taking worse than the fair price. Devigging removed the illusion, and about one bet in five flipped from beat to miss.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "Our CLV Against the Vig-Stripped Close Is Negative", 2026-10-09, https://deucewire.com/lab/we-devigged-our-own-clv
