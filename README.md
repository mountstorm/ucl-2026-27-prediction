# UCL 2026-27 Predictor

**Live: [ucl-2026-27-odds.vercel.app](https://ucl-2026-27-odds.vercel.app)**

A Monte Carlo model of the 2026-27 Champions League. It locks in every real result so far, then plays out the rest of the season 50,000 times: the league phase, the play-offs, the bracket, and the final in Madrid on 5 June 2027. Plain Python 3.9+, no dependencies.

<!-- prediction:start -->
## Current prediction (after matchday 6, 99 of 144 league games played)

| # | Club | Pts | Rating (pre → now) | Top 8 | Last 16 | QF | SF | Final | **Win** |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **Paris Saint-Germain** | 14 | 2005 → 2037 | 97.4% | 99.6% | 79.8% | 56.0% | 36.2% | **21.3%** |
| 2 | Arsenal | 11 | 1990 → 2004 | 87.2% | 97.4% | 73.3% | 45.9% | 27.1% | **15.0%** |
| 3 | Barcelona | 15 | 1960 → 1990 | 98.7% | 99.7% | 73.8% | 46.7% | 26.0% | **13.6%** |
| 4 | Real Madrid | 15 | 1950 → 1985 | 99.9% | 100.0% | 73.6% | 47.0% | 26.0% | **13.4%** |
| 5 | Liverpool | 12 | 1935 → 1954 | 92.5% | 98.1% | 67.2% | 37.2% | 18.5% | **8.7%** |
| 6 | Manchester City | 10 | 1945 → 1941 | 39.1% | 84.4% | 50.6% | 25.6% | 13.0% | **6.3%** |
| 7 | Bayern Munich | 8 | 1975 → 1948 | 5.6% | 69.5% | 36.6% | 20.3% | 10.7% | **5.4%** |
| 8 | Inter Milan | 9 | 1895 → 1901 | 40.7% | 80.4% | 43.2% | 19.0% | 8.4% | **3.8%** |
| 9 | Atlético Madrid | 7 | 1880 → 1875 | 13.6% | 62.1% | 27.8% | 12.0% | 5.0% | **2.4%** |
| 10 | Como | 12 | 1805 → 1849 | 57.8% | 83.0% | 39.7% | 14.4% | 5.2% | **1.9%** |

Favourite: **Paris Saint-Germain** (21.3%, 16.6% before matchday 1). Most likely final: Arsenal v Paris Saint-Germain (6.5%). Results from ESPN, fetched 2026-12-09T06:52Z.
<!-- prediction:end -->

## Run it

```bash
python update_results.py                                                    # pull finished games from ESPN -> data/results.csv
python predict.py --fixtures data/fixtures.csv --results data/results.csv   # live prediction -> output/
python build_site.py                                                        # same run + matchday history -> site/data.js and the table above
python -m unittest discover -s tests                                        # tests
```

`python predict.py` with no flags ignores the real season and simulates a generated draw from scratch.

## Live results

Results come from ESPN's public scoreboard feed. `update_results.py` keeps only finished games and matches each one to the real draw in `data/fixtures.csv`. It then checks the table it builds against ESPN's own standings and writes nothing if they disagree.

A GitHub Action (`.github/workflows/update.yml`) does this automatically, about 30 minutes after the last kickoff on match nights and every morning as a catch-up. When there are new results it reruns the model, rebuilds the site and this README table, runs the tests, and commits. Vercel redeploys on every push. You can also start it by hand from the Actions tab.

## How the model works

- **Ratings.** Each club has a strength rating (`data/teams.csv`). These are my own estimates for autumn 2026, from recent European results, league form and squad quality.
- **Goals.** The rating gap plus home advantage (60 points) sets each side's expected goals: `λ = 1.40 · exp(±0.18 · d)`, where `d` is the gap in hundreds of points. Scores come from a Poisson model with the **Dixon-Coles** low-score fix (ρ = −0.12), which produces realistic numbers of 0-0 and 1-1 draws.
- **Ratings learn.** After every match, ratings move Elo-style: `Δ = K · G · (W − E)`, with K = 20 and G a goal-margin multiplier. E comes from the same goal model. The real results are replayed first, so every simulation starts from today's form, and form keeps changing inside each simulated season.
- **Uncertainty.** Each simulated season also shifts every rating by a random amount (SD 45) to stand for the things the ratings miss.
- **Format.** League-phase tie-breakers. 9th-24th play two-legged play-offs, and the bracket is fixed with the higher seed at home in the second leg. Level ties go to extra time, then near coin-flip penalties. The final is at the Metropolitano, with a small venue edge for Atlético and Real Madrid.

| Flag | Default | |
|---|---|---|
| `--sims` | 50000 | simulated seasons |
| `--elo-k` | 20 | Elo K-factor (0 = static ratings) |
| `--rho` | −0.12 | Dixon-Coles correction (0 = plain Poisson) |
| `--noise` | 45 | SD of the season-level rating shock |
| `--winter-noise` | 0 | extra shock before the knockouts |
| `--home-advantage` | 60 | in rating points |

## Layout

```
update_results.py        fetch finished results from ESPN, cross-checked with ESPN standings
predict.py               CLI: run the model, write output/
build_site.py            run the model + matchday-by-matchday history, write site/data.js
ucl_predictor/           model.py (goals, Dixon-Coles, Elo) · simulate.py (season) · draw.py · report.py
data/                    teams.csv · fixtures.csv (real draw, matchday order) · results.csv · source.json
site/                    the website: static HTML/CSS/JS, no build step
tests/                   draw rules, stage totals, fixed results, sampler accuracy, Elo updates
```

## Notes

- Results: [ESPN](https://www.espn.com/soccer/standings/_/league/uefa.champions). The fixture list comes from the [2026-27 league phase page on Wikipedia](https://en.wikipedia.org/wiki/2026%E2%80%9327_UEFA_Champions_League_league_phase), checked against [UEFA](https://www.uefa.com/uefachampionsleague/news/02a8-2174c9e9019d-f909a77bd77a-1000--2026-27-champions-league-all-the-league-phase-fixtures-a/).
- The ratings are subjective, and the model has not yet been backtested on past seasons. The in-season Elo updates and the season-level shock overlap a little, so the odds are probably slightly too spread out.
- The site uses club colors for identification only, with no crests or trademarks.
- These are probabilities, not betting advice.
