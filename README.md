# DeuceWire Lab: tennis betting research data

Result tables behind the research published at <https://deucewire.com/lab>. Each study tests one common belief about tennis (fatigue, surface ratings, head-to-head records, market accuracy) on ATP, WTA, Challenger and ITF matches, and reports what the data shows, including where our own model was wrong.

DeuceWire publishes daily tennis picks before the match and grades every one in public: <https://deucewire.com/picks> (today's bet sheet) and <https://deucewire.com/bot> (full record).

## Pick record

[`picks/picks.csv`](picks/) holds every bet the model has placed under its current rules, losses included, and is refreshed from the site once a day.

## Live data in an AI assistant

DeuceWire also runs a free remote MCP server at `https://deucewire.com/mcp` (today's ATP and WTA matches, Pinnacle and Betfair prices, ELO, player profiles, head-to-head, Grand Slam entry lines). In Claude Code:

```
claude mcp add --transport http deucewire https://deucewire.com/mcp
```

Setup for Codex, Cursor and Claude.ai, and the same data as a JSON API: <https://deucewire.com/developers>

## Studies

| Study | Finding | Tables | Last re-run |
| --- | --- | --- | --- |
| [Indoor Hard Is Its Own Surface: Elo Misses It, the Market Does Not](studies/indoor-hard-court-elo-blind-spot-10800-matches/) | Elo treats indoor and outdoor hard as one surface. On 10,792 matches the venue gap is worth 2 to 4pp beyond Elo, and the market prices most of it. | 3 | 2026-12-17 |
| [Home Advantage in Tennis Is Real, and the Market Prices Half of It](studies/home-advantage-tennis-52000-matches/) | Home players beat their rating by +2.0pp (ATP) and +1.0pp (WTA) on 52,521 matches. The market already prices about half of it. No edge claimed. | 3 | 2026-10-09 |
| [One in 28 Tennis Matches Ends in a Retirement](studies/tennis-retirement-rates-304000-matches/) | One in 28 matches ends in retirement. Base rates by tier, age and surface, and a 2.24x prior-retirement hazard, after two fixes to our detector. | 2 | 2026-10-09 |
| [The Post-Title Dip in Tennis Is Rating Overshoot, Not a Letdown](studies/post-title-letdown-myth-64000-transitions/) | Players really do underperform after winning a title, by 3.5pp on 64,669 transitions. The cause is ELO overshoot, not emotion: runners-up dip the same. | 4 | 2026-10-09 |
| [How Much a Layoff Costs a Tennis Player, by Days Away](studies/how-much-rust-is-a-layoff-worth-238000-matches/) | Layoff rust measured on 238,716 player-matches: returning players underperform ELO by 0.9pp after 8-14 days off, 9.8pp past a year, fading over 4-6 matches. | 3 | 2026-10-09 |
| [Tennis Fatigue Is a Gradient in Games Played, Not a Marathon Cliff](studies/no-marathon-cliff-tennis-fatigue-gradient-218000-matches/) | No marathon cliff: 218,890 player-matches show tennis fatigue is a smooth games gradient, an easy win is a +3.4pp bonus, and we correct our own -4.5pp rule. | 3 | 2026-10-09 |
| [Surface ELO vs Overall ELO: The Pooled Rating Predicts Better](studies/surface-elo-vs-overall-elo-62000-matches/) | Surface-split tennis ELO loses to the pooled rating on 62,744 matches, both tours. The best mix is 0.7 overall plus 0.3 surface. | 3 | 2026-10-09 |
| [First-Serve Percentage Barely Predicts Who Wins a Tennis Match](studies/first-serve-percentage-overrated-13500-matches/) | Landing more first serves wins the match 55.9% of the time. Winning more first-serve points wins it 84.9%. 14,082 ATP and WTA matches. | 4 | 2026-10-09 |
| [How Accurate Are Tennis Predictions? Results From 22,000 Matches](studies/how-accurate-are-tennis-predictions/) | The market's favorite wins 71.5% and its odds are near-perfectly calibrated. Our model doesn't beat the close. Why 80% accuracy claims prove nothing. | 3 | 2026-10-09 |
| [Our CLV Against the Vig-Stripped Close Is Negative](studies/we-devigged-our-own-clv/) | Our 'beat the close 72%' stat included the bookmaker vig. Against the vig-stripped exchange close, our closing-line value is negative. | 1 | 2026-10-09 |
| [Lefties, Slice and Weak Backhands: Style Is Already in the Price](studies/does-the-market-misprice-playing-styles/) | Lefties win 46.3% vs 46.8% implied. Across 802 players we found fewer mispriced outliers than chance predicts. Style is not a betting edge. | 2 | 2026-10-09 |
| [Fatigue in Tennis: Rest Barely Matters, a Three-Set Win Does](studies/does-fatigue-matter-in-tennis-209000-matches/) | On 209,000 matches the rested player wins just 52.9%; a three-set win the day before costs about 4.5 points. Refined by our later gradient study. | 3 | 2026-10-09 |
| [Favorite-Longshot Bias in Tennis, Measured on 21,917 Matches](studies/favorite-longshot-bias-tennis-22000-matches/) | Across 21,917 matches, flat-backing heavy favourites lost 3.2% and longshots lost 34.8%. The bookmaker margin is loaded onto underdogs. | 1 | 2026-10-09 |
| [Our Model's Passes, Graded: Flat-Betting Them Lost 13.6%](studies/why-our-bot-passes-most-matches-clv/) | We graded 72 matches our model declined: flat-betting them would have lost 13.6%. A CLV claim in the first version did not survive devigging. | 0 | 2026-10-09 |
| [Head-to-Head Records in Tennis Are Already in the Price](studies/do-head-to-head-records-matter-tennis/) | The H2H leader wins 59% of rematches, but against the betting odds the angle adds nothing: 36.0% actual vs 36.7% implied. | 2 | 2026-10-09 |

## What is in each folder

- `README.md`: the headline finding, every result table, and common questions.
- `table_N.csv`: the same tables as CSV, in the order they appear in the study.

The tables are aggregated results. Match-level rows are not included. Method, references and limitations are in the full study linked from each folder.

## Licence

Figures and tables: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them freely with a link to the study you took them from.

## Corrections

If a number looks wrong, open an issue. Corrections are noted in the study itself with the date.
